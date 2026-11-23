# VFIO 直通特性：GICv4.0/4.1 与 vSVA/vSMMU 解析

-v0.1 2026.11.19 Jinqian init（源自给测试同学的特性讲解材料，按教学式整理）

## 简介

本文梳理 VM 设备直通（VFIO）场景下的四个特性：**GICv4.0、GICv4.1、vSMMU、vSVA**。

一条主线贯穿全文：直通设备有两条路径——**中断路径**（设备通知 CPU）和 **DMA 路径**（设备读写内存）。四个特性分别优化这两条路径：

- GICv4.0/4.1 优化中断路径：把"软件模拟注入"变成"硬件直投"
- vSMMU/vSVA 优化 DMA 路径：把页表管理权从 hypervisor 下放给 guest，支持 guest 内共享虚拟地址

成文时（2026-11）基于 **OLK-6.6**（`/home/code/kernel`）逐条核实了代码位置，并对照**主线 v7.4-rc1**（`/home/code/atomgit/linux`）的现状。文中标注了三种信息类型：【代码事实】（读源码得出的结论）、【技术原理】（架构知识）、【个人推断】（推测，未验证）。

相关笔记：

- [GICv4.0和GICv4.1的中断路由区别.md](../中断与GIC/GICv4.0和GICv4.1的中断路由区别.md) — vLPI/vSGI 路由细节与内存结构架构图
- [directLPI.md](../中断与GIC/directLPI.md)、[gic-v3-v4-vsgi-note.md](../中断与GIC/gic-v3-v4-vsgi-note.md) — GICv4 相关专题
- [x86_vs_arm64_lpi_vlpi_comparison.md](../中断与GIC/x86_vs_arm64_lpi_vlpi_comparison.md) — x86/arm64 LPI 直通对比
- [irq_bypass_analysis.md](irq_bypass_analysis.md) — irq bypass 机制详解
- [smmu-suspend-resume-analysis.md](../休眠唤醒/smmu-suspend-resume-analysis.md) — SMMU 挂起恢复

---

## 第〇章 总览：一张图看懂四个特性

一个直通设备（网卡/加速卡）进入 VM 后，它的两个动作分别走两条路径：

```
                直通设备（VFIO 交给 VM）
                    /              \
            中断路径                DMA 路径
          （设备 → CPU）          （设备 → 内存）
                  |                    |
             ITS / GIC             SMMUv3（IOMMU）
                  |                    |
       GICv4.0/4.1：硬件直投        vSMMU/vSVA：嵌套翻译
       中断不再经过 hypervisor      stage-1 下放给 guest
```

四个特性一句话卖点：

| 特性 | 一句话 |
|---|---|
| GICv4.0 | 直通设备的 LPI 由硬件**直投**给 vCPU，中断不再经过 hypervisor |
| GICv4.1 | 在 4.0 基础上，guest 内部的 IPI（vSGI）**也直投**，doorbell 机制改进 |
| vSMMU | guest 看到一台虚拟 SMMUv3，**stage-1 页表下放给 guest**，物理 SMMU 做硬件嵌套翻译 |
| vSVA | 在 vSMMU 之上，设备用 **guest 进程的虚拟地址**直接 DMA |

阅读地图：第一章补齐全部前置知识（没有这些概念后文无法展开）；第二、三章讲中断路径（GICv4.0/4.1）；第四、五章讲 DMA 路径（vSMMU/vSVA）；第六章是面向测试的边界汇总。

---

## 第一章 背景与前置知识

### 1.1 VM 使用直通设备要付两笔"过路费"

**设备直通（VFIO）**：把物理设备直接交给 guest，guest 用自己的原生驱动操作它，绕开软件模拟，这是性能最优的用法。

但设备不是 CPU，它发出的两个动作都需要"翻译"：

1. **中断**：设备要通知 CPU"我干完了"。默认路径上，每次中断 guest 都要退出、再进入各一次（世界切换，见 1.3），高 IOPS 场景（每秒百万次中断）开销巨大。
2. **DMA 访存**：设备读写内存的地址必须经过 IOMMU 翻译和保护，防止设备乱访问。传统上这套页表完全由 hypervisor 管理，guest 插不上手——guest 内想做 SVA（设备直接用进程虚拟地址）就没门。

GICv4.0/4.1 解决第一笔，vSMMU/vSVA 解决第二笔。

### 1.2 中断路径的基础：GIC、LPI 与 ITS

**GIC（Generic Interrupt Controller）**是 ARM 的中断控制器。可以类比为一座大楼的**总机接线员**：所有设备要"喊"CPU，都得通过它。

中断分四类：

| 类型 | 含义 | 与本文特性的关系 |
|---|---|---|
| SPI | 共享外设中断，编号少的老式线中断 | 仍走软件注入 |
| PPI | 私有外设中断（如每个 CPU 自己的定时器） | 仍走软件注入 |
| SGI | 核间中断（IPI），CPU 之间互相喊话 | **GICv4.1 的 vSGI 直投**（第三章） |
| LPI | 消息型中断，设备 MSI 翻译而来，编号从 8192 起、数量大 | **GICv4.0 直投的主角**（第二章），直通设备的中断都是 LPI |

**LPI（Locality-specific Peripheral Interrupt）**的特点值得单独理解：它是**基于消息的**。设备发中断不是拉电平，而是往一个特殊地址（ITS 的寄存器窗口）**写一笔数据**，这笔"消息"被翻译成中断。因为不占硬件线，LPI 可以做到每设备上千个，天然适合直通设备的 MSI/MSI-X。

**ITS（Interrupt Translation Service）**是 GIC 里负责 LPI 的组件。它维护若干内存中的表，把消息里的设备号（DeviceID）+ 事件号（EventID）翻译成 LPI 号，再路由给目标 CPU。直通设备的所有 LPI 都归 ITS 管。

### 1.3 默认的中断投递：vGIC 软件注入与"世界切换"

ARM 虚拟化中，guest 运行在 EL1，hypervisor（KVM）运行在 EL2，两者之间切换一次叫一次**世界切换**。它不像函数调用那样便宜——类比操作系统的线程上下文切换，要保存/恢复一整套 CPU 状态。高 IOPS 场景下，中断路径上的每次世界切换都是真金白银的开销。

**vGIC** 是 guest 眼中的虚拟中断控制器，由 KVM 维护。默认的注入路径是纯软件的：

```
设备发 LPI → ITS 路由到物理 CPU → host 中断 → KVM 抢占 CPU
→ 修改 vGIC 的虚拟寄存器状态（标记 pending）→ 唤醒 vCPU → guest 进入 → guest 读虚拟 GIC 寄存器
```

每来一次中断，guest 要退出一次、再进入一次，**共 2 次世界切换**。中断多时，host 上还伴随 vCPU 唤醒、排队等调度开销。

### 1.4 DMA 路径的基础：SMMU 与两阶段翻译

**SMMU（System Memory Management Unit）**是 ARM 的 IOMMU，管设备 DMA 的地址翻译和安全隔离。可以类比为**给设备用的 MMU**——CPU 访存有 MMU 翻译地址，设备 DMA 访存则由 SMMU 翻译。

为什么不能让设备直接拿物理地址 DMA？一是安全：guest 里的设备只能访问自己的内存，SMMU 就是隔离的闸门；二是灵活：地址可以翻译、可以限制。

SMMUv3 用两级配置结构描述翻译：**STE**（Stream Table Entry，按设备流配置，决定走什么翻译）和 **CD**（Context Descriptor，描述一级页表）。它支持**两阶段翻译**：

- **stage-1**：guest 的页表（GVA → IPA），归 guest 管
- **stage-2**：hypervisor 的页表（IPA → PA），归 hypervisor 管

这个两级结构和 KVM 内存虚拟化完全同构——KVM 也是"guest 页表 + hypervisor stage-2 页表"两级。把 SMMU 想成"设备侧的 KVM MMU"就能对上号：

| | CPU 访存 | 设备 DMA |
|---|---|---|
| 一级翻译 | guest 页表（GVA→IPA） | SMMU stage-1（GVA→IPA） |
| 二级翻译 | KVM stage-2 页表（IPA→PA） | SMMU stage-2（IPA→PA） |
| 谁管一级 | guest | guest（vSMMU 场景）或 hypervisor |
| 谁管二级 | hypervisor | hypervisor |

### 1.5 SVA、ATS、PRI 与 PASID

**SVA（Shared Virtual Addressing，共享虚拟地址）**：让设备**直接用进程的虚拟地址（GVA）做 DMA**。传统方式下，DMA 需要预先"pin"住物理内存并建立固定映射；SVA 则让设备像 CPU 一样按进程地址空间访问，进程自己的页表就是设备的页表。

三个配套硬件协议：

- **ATS（Address Translation Service）**：设备侧的地址翻译缓存（类似 TLB）。设备把翻译结果缓存在自己身上，不翻译的不必每次都问 SMMU。
- **PRI（Page Request Interface）**：设备遇到缺页时，不是干瞪眼，而是发一个"缺页请求"给软件处理（类比 CPU 缺页走缺页异常）。
- **PASID（Process Address Space ID）**：一个设备同时服务多个进程时需要区分地址空间，PASID 就是设备侧地址空间的"进程号"。

### 1.6 小结

**小结**：中断路径上，默认的 vGIC 软件注入每中断 2 次世界切换；DMA 路径上，传统直通只有 hypervisor 的 stage-2，guest 无法自主管理翻译。GICv4 把中断路径改造成硬件直投，vSMMU/vSVA 把 DMA 路径改造成嵌套翻译。

---

## 第二章 GICv4.0：vLPI 硬件直投

### 2.1 要解决的问题

如 1.3 所述，默认路径下每个直通设备的 LPI 都要 KVM 经手：退出 guest、模拟写 vGIC、再进 guest。GICv4.0 的目标一句话：**让硬件直接把中断送到 guest，全程不惊动 hypervisor**。

### 2.2 核心思想：让硬件知道 vCPU 在哪

直投的前提是硬件能回答一个问题："**这个 vCPU 现在跑在哪个物理 CPU 上？**"——否则中断不知道该往哪送。

GICv4 为此引入 **vPE（virtual Processing Element）**概念：硬件为每个 vCPU 维护一条记录，内容就是这个 vCPU 当前的物理位置信息。类比：总机（ITS）手上有一本"虚拟工位 → 物理工位"的对照表，喊人（投递中断）时直接查表，不再经管理员（hypervisor）转达。

具体落在硬件上：ITS 里有 **vPE 表**（每个 vCPU 一条，含该 vCPU 的 pending 状态表地址 VPT 等信息）；每个物理 CPU 的 redistributor（GICR）通过 `GICR_VPENDBASER` 寄存器记录"当前哪个 vPE 驻留在我这里"。路由细节与内存结构图见 [GICv4.0和GICv4.1的中断路由区别.md](../中断与GIC/GICv4.0和GICv4.1的中断路由区别.md)，本文只保留理解所需的最小骨架。

### 2.3 直投的"四件套"

理解直投，抓住四个机制即可：

**① vPE 表与驻留/非驻留**。vCPU 被调度上物理 CPU 时，KVM 通知 ITS"这个 vPE 驻留了"；被抢占、迁核时通知"非驻留"。驻留期间 ITS 才能直投；非驻留期间来的中断先进 pending 表，走唤醒路径（见 ②）。【代码事实】OLK-6.6 中驻留动作调用 `its_make_vpe_resident()`，见 `arch/arm64/kvm/vgic/vgic-v4.c:436`。

**② doorbell 握手**。直投不是一上来就能做的：guest 得先"开门"。流程是：ITS 先给 guest 发一个 **doorbell 中断**（一个专门的 LPI），guest 处理 doorbell 时读取自己的 pending 状态表（即处理掉"直投开始前"积压的中断），之后 ITS 才开始直投。doorbell 是进入直投的**前置握手**——guest 没开门之前不会直投。【代码事实】doorbell 的 host 侧处理在 `vgic_v4_doorbell_handler()`，`arch/arm64/kvm/vgic/vgic-v4.c:84-106`；doorbell 中断通过 `request_irq()` 挂在 vCPU 上，`:288`。

**③ irq bypass**。直通设备的中断（host 侧物理 irq）要和 guest 的 vLPI 对接起来，把 KVM 的软件注入路径从中间摘掉。VFIO 在设备中断配置完成后回调 KVM，把"物理中断 → vLPI"的映射交给 GICv4 驱动。【代码事实】入口是 `kvm_vgic_v4_set_forwarding()`，`arch/arm64/kvm/vgic/vgic-v4.c:477`，由 VFIO 侧回调触发（见该文件头部注释 `:23-27`）。机制详解见 [irq_bypass_analysis.md](irq_bypass_analysis.md)。

**④ 直投窗口 = 驻留期间**。直投只在 vPE 驻留时生效。vCPU 被抢占的瞬间，直投暂停：此时来的中断写 pending 表 + 触发 doorbell，让 hypervisor 把 vCPU 调度回来，恢复驻留后重新直投。

### 2.4 完整时序对比

**无直投（默认）**，每个中断：

```
设备 → ITS → 路由到物理 CPU → host 中断 → KVM 抢占 CPU
→ 模拟写 vGIC（标 pending）→ 唤醒 vCPU → guest 进入 → guest 读虚拟 GIC → 处理
            ↑ 2 次世界切换 ↑
```

**GICv4.0 直投**：

```
设备 → ITS 查 vPE 表（vCPU 在哪个物理 CPU）→ 直接把 vLPI 写进该 CPU 的 GICR → guest 直接处理
            ↑ 0 次世界切换 ↑
```

收益：中断延迟下降、高 IOPS 吞吐提升、host 侧 CPU 开销（注入、唤醒、排队）下降。

**边界**：只有 **LPI**（直通设备的 MSI 型中断）能直投；SPI/PPI、模拟设备（如 virtio）的中断仍走软件注入。

### 2.5 源码体现（OLK-6.6）

`arch/arm64/kvm/vgic/vgic-v4.c` 头部注释（`:15-80`）是整个机制最浓缩的官方解读，值得通读。要点摘录（【代码事实】）：

- 该层是 ITS 驱动、VFIO、虚拟 ITS 三方的桥梁（`:18-21`）；
- VLPI 配置由 VFIO 回调触发，成功后 guest 的 LPI"升级"为 VLPI，开始硬件直投（`:36-38`）；
- guest 对 ITS 表的各种命令（INT/CLEAR/DISCARD/MOVI/MOVALL）都有钩子同步到硬件（`:44-56`）；
- 每次 vCPU 调度上/下 CPU 都要通知 redistributor 与 ITS，即驻留/非驻留（`:65-73`）；
- doorbell 在 vCPU 被阻塞时启用、解除阻塞时禁用（`:75-79`）。

【代码事实】GICv4.1 相关代码也在此文件，判定开关是 `kvm_vgic_global_state.has_gicv4_1`（如 `:89`、`:349`、`:445`），第三章展开。

### 2.6 小结

**小结**：GICv4.0 用 vPE 表让硬件掌握 vCPU 位置，配合 doorbell 握手与 irq bypass，把直通设备 LPI 的投递变成 0 次世界切换的硬件直投。

---

## 第三章 GICv4.1：vSGI 与 doorbell 改进

### 3.1 4.0 没解决的问题：guest 内部 IPI

GICv4.0 只解决了"设备 → vCPU"这条路径。guest **内部**的核间中断（IPI，即 SGI）仍要陷入 hypervisor 软件注入：guest 一个 vCPU 给另一个 vCPU 发 IPI → 写虚拟 GIC 寄存器 → 陷入 → KVM 模拟注入目标 vCPU。多核应用、锁竞争、跨核唤醒频繁的场景，这笔开销和 LPI 一样疼。

### 3.2 vSGI 直投

GICv4.1 把 SGI 也纳入直投：guest 发 IPI 时，硬件直接把 vSGI 送到目标 vPE 所在的物理 CPU，同样 0 次世界切换。【代码事实】ITS 驱动有专门的 `GITS_CMD_VSGI` 命令编码（`drivers/irqchip/irq-gic-v3-its.c:1434-1437`）；KVM 侧在 vCPU 使能时把 guest 的 SGI 配置同步到硬件，`vgic_v4_enable_vsgis()`（`arch/arm64/kvm/vgic/vgic-v4.c:116`，调用点 `:200`；SGI 的 enabled/group/priority/nmi 属性同步见 `:108-114`）。

### 3.3 default doorbell 与本分支实现现状

GICv4.1 规范还引入了 **default doorbell**：一个 VM 级别的共享门铃，不用每个 vCPU 单独占一个 LPI。【代码事实】OLK-6.6 的 ITS 驱动已支持相关命令编码——`its_encode_vmapp_default_db()`（`drivers/irqchip/irq-gic-v3-its.c:932`，VMAPP 使用点 `:1284`）与 `its_encode_vmovp_default_db()`（`:938`，VMOVP 使用点 `:1353`）。

但【代码事实】本分支的门铃分配仍是**每 vPE 一个 LPI**：`its_vpe_irq_domain_alloc()`（`drivers/irqchip/irq-gic-v3-its.c:5178`）为每个 vPE 从 VM 级 LPI 池里分配门铃。也就是说：编码字段支持了，共享门铃的分配优化未做。这是理解本分支 GICv4.1 支持程度的一个细节。

### 3.4 4.0 与 4.1 对比

| | GICv4.0 | GICv4.1 |
|---|---|---|
| 设备中断（LPI）直投 | ✓ | ✓ |
| guest 内部 IPI（vSGI）直投 | ✗（软件注入） | ✓ |
| doorbell | 每 vPE 一个门铃 LPI | 支持 default doorbell 字段；本分支仍每 vPE 一个门铃 |
| 一句话 | 设备中断直投 | 设备中断 + IPI 都直投 |

路由与内存结构差异的细节见 [GICv4.0和GICv4.1的中断路由区别.md](../中断与GIC/GICv4.0和GICv4.1的中断路由区别.md)。

### 3.5 小结

**小结**：GICv4.1 = 4.0 的 LPI 直投 + vSGI（IPI）直投 + doorbell 编码改进。多核场景收益从"设备中断"扩展到"核间中断"。

---

## 第四章 vSMMU：SMMUv3 嵌套翻译

### 4.1 传统直通的 DMA 翻译

传统直通下：guest 驱动编程的 DMA 地址是 IPA（中间物理地址），物理 SMMU 只用 hypervisor 建的 stage-2 页表翻译。guest 看不到真实 SMMU（要么没有，要么 QEMU 软件模拟一个），每次 DMA 映射、失效都要 hypervisor 参与。guest 内的 SVA 更是无从谈起——设备的"虚拟地址"根本不是 guest 进程的 GVA。

### 4.2 嵌套翻译的核心思想

vSMMU 的思路直接对应 1.4 的类比表：把**一级翻译（stage-1）下放给 guest，二级翻译（stage-2）留在 hypervisor**，物理 SMMU 硬件把两级合起来做嵌套翻译。

这样做的安全性兜底在于：guest 的 stage-1 页表随便怎么写，最终都要再过 hypervisor 的 stage-2——guest 的配置错误**只影响 guest 自己**，碰不到 host 和其他 VM。

### 4.3 guest 眼中的 vSMMU

guest 看到一台**虚拟 SMMUv3**：guest 内核照常加载 SMMUv3 驱动、建 stage-1 页表（CD 表）。对 guest 的 TLB 失效命令（stage-1 的 invalidation），会陷入 hypervisor，由 hypervisor 转发给真实 SMMU 执行。

收益：guest 内 DMA 映射自主管理、减少 hypervisor 干预、支持更大规模的动态映射；同时是 vSVA 的地基（第五章）。

### 4.4 OLK-6.6 的实现形态：iommufd vIOMMU 模型

OLK-6.6 的嵌套翻译走的是 **iommufd vIOMMU** 架构（比主线 6.6 更新的模型，OLK 已 backport）。概念骨架：

- **iommufd**：用户态统一管理 IOMMU 域的新接口（取代 VFIO container 的旧方式）。
- **vIOMMU**：把物理 SMMU 在 iommufd 里抽象成一个对象，QEMU 为每个 VM 分配一个，作为该 VM 所有嵌套域的"父容器"。

源码落点（全部【代码事实】，OLK-6.6）：

| 环节 | 位置 |
|---|---|
| 用户态接口：`IOMMU_VIOMMU_ALLOC` | `include/uapi/linux/iommufd.h:1015` |
| vIOMMU 类型：`IOMMU_VIOMMU_TYPE_ARM_SMMUV3` | `include/uapi/linux/iommufd.h:982` |
| 嵌套 hwpt 数据：`IOMMU_HWPT_DATA_ARM_SMMUV3`（guest 的 CD 表） | `include/uapi/linux/iommufd.h:448` |
| 嵌套能力探测位：`ARM_SMMU_FEAT_NESTING` | `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h:828`；置位条件（S1+S2 能力同时具备）`arm-smmu-v3.c:5501`，不满足时清除 `:5169`/`:5176` |
| vIOMMU 对象：`struct arm_vsmmu` | `arm-smmu-v3.h:1119`；分配入口 `arm_vsmmu_alloc()` `:1128`，注册到 iommu_ops `.viommu_alloc` `arm-smmu-v3.c:4245` |
| 嵌套域：`struct arm_smmu_nested_domain` | `arm-smmu-v3.h:960`（`:962` 持有所属 vsmmu 指针） |
| 嵌套域分配：`arm_vsmmu_alloc_domain_nested()` | `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c:187`（注册点 `:353`） |
| 设备绑定嵌套域：`arm_smmu_attach_dev_nested()` | `arm-smmu-v3-iommufd.c:97`（ops 注册 `:147`）；STE 组装 `arm_smmu_make_nested_domain_ste()` `:65` |

【代码事实】OLK-6.6 的 `drivers/iommu/arm/arm-smmu-v3/Makefile` 还有两个 OLK 特有对象：`arm-s-smmu-v3.o`（`CONFIG_HISI_VIRTCCA_CODA`）与 `arm-r-smmu-v3.o`（`CONFIG_HISI_CCADA_HOST`），是 Hisilicon CCA 场景的扩展。

### 4.5 主线对照

【代码事实】主线 v7.4-rc1 的 `drivers/iommu/arm/arm-smmu-v3/` 目录同样包含 `arm-smmu-v3-iommufd.c`、`arm-smmu-v3-sva.c`——vIOMMU 架构主线已合入，OLK-6.6 属于 backport。【个人推断】主线合入该架构的版本约在 6.8 附近，未逐一核实 commit。

### 4.6 小结

**小结**：vSMMU 把 SMMU 的一级翻译下放 guest，硬件做 stage-1+stage-2 嵌套翻译，隔离由 stage-2 兜底。OLK-6.6 通过 iommufd vIOMMU 模型实现，驱动侧链路完整。

---

## 第五章 vSVA：guest 内共享虚拟地址

### 5.1 从 host SVA 到 guest SVA

host 侧 SVA 早已成熟：host 进程把自己的地址空间交给设备（通过 mm 绑定 + PASID），设备用进程 GVA 直接 DMA。【代码事实】OLK-6.6 中该能力由 `arm-smmu-v3-sva.c` 提供（`CONFIG_ARM_SMMU_V3_SVA`），如 `arm_smmu_make_sva_cd()`（`:53`）与 `arm_smmu_sva_domain_alloc()`（`:391`，注册为 `.domain_alloc_sva`，`arm-smmu-v3.c:4231`）。

**guest 内 SVA** 则要复杂得多：guest 进程的 GVA 空间要作为 stage-1 给设备用，前提是 stage-1 归 guest 管（vSMMU，第四章）+ KVM 提供 vSVA 接口把 guest 的 stage-1 与设备对接。

### 5.2 缺页处理流程

SVA 场景下设备随时可能缺页，处理链路是：

```
设备访问缺页 → 设备发 PRI 请求 → SMMU 暂停（stall）该设备的后续请求
→ 上报软件（host/guest 内核）→ 缺页处理（建映射/换入）
→ 恢复设备请求（设备重发/ATS 刷新）
```

【技术原理】PRI 是这条链路的关键：没有 PRI 的设备缺页时只能"硬停"，无法按需恢复。

### 5.3 完整链路组件清单

guest 内 SVA 端到端跑通需要的每一环：

| 层 | 组件 | OLK-6.6 状态 |
|---|---|---|
| 设备硬件 | ATS + PRI + PASID | 取决于设备 |
| SMMU 驱动 | SVA domain、IOPF 队列 | ✓ 有（`arm-smmu-v3-sva.c`；`.user_pasid_table = 1`，`arm-smmu-v3.c:4246`） |
| iommufd | vIOMMU + 嵌套域 | ✓ 有（第四章） |
| KVM | vSVA 接口（把 guest stage-1 下发给 SMMU、转发失效） | ✗ **无**（见 5.4） |
| QEMU | 配置 vIOMMU/嵌套域、呈现 vSMMU 给 guest | 待确认 |
| guest 内核 | SMMUv3 驱动 + SVA + PRI 处理 | 取决于 guest 版本 |

### 5.4 OLK-6.6 与主线现状核实

【代码事实】逐条核实结果：

- OLK-6.6：`include/uapi/linux/kvm.h` 全文 **0 处** `KVM_CAP_ARM_SMMU_V3`；`arch/arm64/kvm/Makefile:21` 的编译对象只有 `vgic/vgic-v3.o vgic/vgic-v4.o`，**无 vsva/smmu 相关对象**。
- 主线 v7.4-rc1（`/home/code/atomgit/linux`）：`include/uapi/linux/kvm.h` 同样 **0 处** `KVM_CAP_ARM_SMMU_V3`（只有 PPC 的 SMMU 能力号）；`arch/arm64/kvm/` 下无 vsva/smmu 文件。

**结论**：KVM 侧 vSVA 接口（主线社区常说的 KVM vSVA 系列）**在 OLK-6.6 和主线 v7.4-rc1 均未合入**。因此 guest 内 SVA 的完整链路当前不可用——host 侧底座（SVA domain、IOPF、vIOMMU 嵌套）齐备，缺的是 KVM 这一环。【个人推断】社区 KVM vSVA 补丁系列仍在演进中，合入后还需配套 QEMU 支持才能端到端。

> 修订记录：本笔记早期版本（会话内初稿）曾写"主线 6.5 合入 KVM vSVA"，经核对主线 v7.4-rc1 树内证据后更正为上述结论。

### 5.5 小结

**小结**：guest 内 SVA = host SVA 能力 + vSMMU 嵌套 + KVM vSVA 接口。OLK-6.6 缺第三环，测试范围上 vSMMU（嵌套）可测、vSVA 端到端暂不可测。

---

## 第六章 限制与约束（测试视角）

### 6.1 平台与配置要求

| 特性 | 硬件要求 | guest 要求 |
|---|---|---|
| GICv4.0/4.1 | GIC 支持 vLPI/vPE（ITS 探测 `is_v4_1()`，`irq-gic-v3-its.c:280`） | guest 内核支持 GICv4（doorbell 处理） |
| vSMMU | SMMUv3 支持两阶段翻译（`FEAT_NESTING` 探测） | guest 内核 SMMUv3 驱动 |
| vSVA | 上述全部 + 设备 ATS/PRI/PASID | guest 内核 SVA/PRI 支持（且 KVM 侧未合入，暂不可测） |

### 6.2 场景边界

**GICv4.0/4.1**：

- 只有 LPI 能直投；SPI/PPI、virtio 模拟设备中断不享受；
- 直投依赖 **vCPU 驻留物理 CPU**——被抢占、迁核瞬间直投暂停，中断走 doorbell 唤醒路径。**vCPU 超分、满载抢占场景下直投收益会打折扣**，测试时要注意配比；
- guest 未配置 doorbell 时不会进入直投（前置握手）；
- **热迁移**有专门流程：暂停直投 → 保存/恢复 vPE 状态 → 迁后重新开门，迁移瞬间中断路径回到软件注入；
- vSGI 直投需要 guest 按 4.1 能力协商启用。

**vSMMU/vSVA**：

- 无 ATS/PRI 的设备在 SVA 场景退化（无 PRI 则无法按需缺页）或不可用；
- PASID 数量有硬件上限；
- 设备缺页频繁（缺页风暴）时，stall → 上报 → 处理的流程开销大，性能显著下降；
- 安全性承诺：guest 侧 stage-1 配置错误只影响 guest 自己，stage-2 兜底隔离。

### 6.3 最重要的一条：不满足条件时是"静默降级"

这四个特性全部是**尽力而为**的设计：硬件不支持、guest 不支持、条件不满足时，**不会报错、不会失败、功能完全正常**——只是自动走回旧路径，性能没有提升。

对测试的意义：**测试前必须确认特性确实处于生效状态**，否则测到的是旧路径，会得出"特性没效果"的错误结论。如果性能数据和预期差很多，第一件事是回来核对特性是否生效，而不是报 bug。

### 6.4 OLK-6.6 支持状态汇总

| 特性 | OLK-6.6 状态 | 依据 |
|---|---|---|
| GICv4.0 vLPI 直投 | ✓ 合入 | `arch/arm64/kvm/Makefile:21` + `vgic-v4.c` 完整链路（`kvm_vgic_v4_set_forwarding` `:477`） |
| GICv4.1 vSGI | ✓ 合入 | `vgic_v4_enable_vsgis`（`vgic-v4.c:116`）；ITS 侧 `GITS_CMD_VSGI`（`irq-gic-v3-its.c:1437`） |
| GICv4.1 default doorbell 字段 | ✓ 编码支持；共享门铃分配未做 | `its_encode_vmapp_default_db`（`irq-gic-v3-its.c:932`）；每 vPE 门铃（`:5178`） |
| vSMMU 嵌套翻译（iommufd vIOMMU） | ✓ 合入（backport） | 第四章 4.4 表格 |
| host 侧 SVA | ✓ 合入 | `arm-smmu-v3-sva.c` |
| guest 内 vSVA（KVM vSVA） | ✗ 未合入（主线 v7.4-rc1 同样未合入） | `kvm.h` 无 `KVM_CAP_ARM_SMMU_V3`；`arch/arm64/kvm/Makefile` 无 vsva 对象 |

---

## 附录：本文引用的关键代码位置索引

| 位置 | 内容 |
|---|---|
| `arch/arm64/kvm/Makefile:21` | KVM 编译对象（vgic-v3/vgic-v4，无 vsva） |
| `arch/arm64/kvm/vgic/vgic-v4.c:15-80` | GICv4 机制官方注释（桥接 VFIO/ITS/vITS） |
| `arch/arm64/kvm/vgic/vgic-v4.c:84` | `vgic_v4_doorbell_handler()` |
| `arch/arm64/kvm/vgic/vgic-v4.c:116` | `vgic_v4_enable_vsgis()` |
| `arch/arm64/kvm/vgic/vgic-v4.c:436` | `its_make_vpe_resident()`（驻留） |
| `arch/arm64/kvm/vgic/vgic-v4.c:477` | `kvm_vgic_v4_set_forwarding()`（VFIO 回调入口） |
| `drivers/irqchip/irq-gic-v3-its.c:280` | `is_v4_1()` 判定 |
| `drivers/irqchip/irq-gic-v3-its.c:932,938,1284,1353` | default doorbell 编码与使用 |
| `drivers/irqchip/irq-gic-v3-its.c:1437` | `GITS_CMD_VSGI` |
| `drivers/irqchip/irq-gic-v3-its.c:5178` | `its_vpe_irq_domain_alloc()`（每 vPE 门铃） |
| `include/linux/irqchip/arm-gic-v4.h:45` | `struct its_vpe` |
| `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h:828,960,1119` | `FEAT_NESTING` / `arm_smmu_nested_domain` / `arm_vsmmu` |
| `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c:65,97,187` | 嵌套 STE 组装 / 设备绑定 / 嵌套域分配 |
| `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c:4245-4246,5501` | `.viommu_alloc` / `.user_pasid_table` / `FEAT_NESTING` 置位 |
| `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-sva.c:53,391` | SVA CD 构造 / SVA 域分配 |
| `include/uapi/linux/iommufd.h:448,982,1015` | `IOMMU_HWPT_DATA_ARM_SMMUV3` / `IOMMU_VIOMMU_TYPE_ARM_SMMUV3` / `IOMMU_VIOMMU_ALLOC` |

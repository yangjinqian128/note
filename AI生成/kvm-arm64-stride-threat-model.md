# KVM/arm64 虚拟化架构低层次 STRIDE 威胁建模报告（VHE 模式）

> **分析目标**：openEuler OLK-6.6（HEAD `5a6921970e86`）KVM/arm64 虚拟化架构——vCPU 运行循环与陷出处理、内存虚拟化、中断虚拟化、设备虚拟化与 DMA 四大子系统。
> **执行模式基准**：**VHE**——host 内核运行于 EL2，guest 运行于 EL1/EL0；`kvm_call_hyp()` 是 EL2 内的直接函数调用（非 HVC）；TLBI 走 `hyp/vhe/tlb.c` 路径。nVHE/PVM 属变体，仅标注差异不展开。
> **分析方法**：绘制数据流图（含信任边界划分）→ STRIDE 威胁分析（按图内组件逐一分析）→ 风险评估 → 消减措施。全部结论基于本树源码取证（file:line）。
> **标注约定**：**【F】** 源码事实；**【A】** 假设/推断；**【V】** OLK 厂商扩展（PVM、virtCCA/CCA、vTLBID、DVMBM、IPIV、HDBSS——多数在本树 `.config` 中关闭，但代码常驻）。
> **术语约定**：图中元素名为全文统一引用的名称，与上游/官方术语的对应关系及各元素职责见 §2.3。"KVM/arm64 运行循环与陷出处理"对应上游 vCPU run loop + exit handling；"公共层"对应 generic KVM（笔记自定义中文名）；hyp、vhost、VFIO、vGIC 等为官方术语。

---

## 1. 系统概述（架构背景）

### 1.1 执行模式与总体结构

VHE（Virtualization Host Extensions）下：**host 内核运行于 EL2**，EL2 内同时承载 KVM 的 hyp 代码（`vhe/switch.c`、`vhe/tlb.c`、`hyp/pgtable.c`、`hyp/vgic-v3-sr.c`）；guest 运行于 EL1/EL0。guest 的每次异常/中断先陷出到 EL2，EL2 的 `fixup_guest_exit()` 能处理则直接重入 guest，否则返回 KVM 代码的 `handle_exit()` 处理。隔离由 **Stage-2 页表 + VMID** 提供：guest 可见地址（IPA）经 Stage-2 翻译到 host 物理地址，VMID 保证跨 VM 的 TLB 条目互不可见。

四个虚拟化子系统的职责分工：

**vCPU 运行循环与陷出处理**【F】`kvm_vcpu_ioctl`(kvm_main.c:4654) → `kvm_arch_vcpu_ioctl_run`(arm.c:1743)：关抢占/中断 → `smp_store_mb(mode, IN_GUEST_MODE)`(arm.c:1826) → `kvm_call_hyp_ret(__kvm_vcpu_run)`（VHE 下直接调用 `__kvm_vcpu_run_vhe`，vhe/switch.c:444）→ 装 VTTBR/Stage-2/trap → eret 进 guest → 陷出后 EL2 内 `fixup_guest_exit` 先处理 → 未处理则 `handle_exit`(handle_exit.c:464) 按 ESR_ELx_EC 查 `arm_exit_handlers[]`(handle_exit.c:348-377)。**请求机制**：`vcpu->requests` 无锁位图 + `smp_wmb`/`test+clear+smp_mb__after_atomic`；`vcpu->mode` 三态 OUTSIDE/IN/EXITING 是 WAIT 类请求的同步判据（kvm_host.h:568-577 的 cmpxchg IN→EXITING 有副作用）。**关键事实**：arm64 不用 `KVM_REQ_TLB_FLUSH`——`kvm_flush_remote_tlbs` 走 arch 钩子直接调 `__kvm_tlb_flush_vmid` 发 `vmalls12e1is` 广播（mmu.c:174-178, vhe/tlb.c:204-226），check_vcpu_requests 无 TLB 消费项【F】。

**内存虚拟化**【F】memslot 校验（对齐/access_ok/重叠/IPA 上界，kvm_main.c:2162-2201 + mmu.c:2526-2547）→ S2 缺页 `kvm_handle_guest_abort`(mmu.c:2056)：FSC 白名单 + IPA 边界 → SRCU 下查 memslot → `user_mem_abort`(mmu.c:1643)：VMA 查询 + **mmu_lock 之外 GUP** + mmu_seq 检查点 + 读锁下 `stage2_map`。**核心安全契约**：S2 PTE 不持页引用；宿主回收/迁移/THP split 靠 mmu_notifier 先清 S2+TLBI，fault 侧用 `mmu_invalidate_seq` 检测过期 GUP 结果（kvm_main.c:818-892, mmu.c:1790-1853）【F】。页表走 BBM 协议（`KVM_INVALID_PTE_LOCKED` + cmpxchg shared walker + RCU 延迟释放子表）。

**中断虚拟化**【F】vGICv3 软件状态机全在 host 内核（vgic.c/vgic-mmio\*/vgic-its.c），EL2 的 hyp 代码只管 LR/APR/VMCR 世界切换与 CPU 接口 trap（hyp/vgic-v3-sr.c）；maintenance IRQ 只是退出触发器，状态在退出时 fold。注入两通道：①`kvm_vgic_inject_irq`(vgic.c:458，owner/电平沿校验)→ AP list → `KVM_REQ_IRQ_PENDING`+kick → 进 guest 前装 LR；②GICv4 直投（VFIO irq_bypass producer + KVM irqfd consumer → `kvm_vgic_v4_set_forwarding` → `its_map_vlpi`，默认关闭）。**最大 guest 可控面不是 MMIO，而是 guest RAM 里的 ITS/LPI 表**：KVM 经 memslot HVA 读写，部分路径只查可见性不查只读属性【F】vgic-its.c:1107-1191。

**设备与 DMA**【F】MMIO：S2 缺页 → `io_mem_abort`(mmio.c:169) → `kvm_io_bus_write/read`（内核内 vGIC/ITS 设备优先）→ 未命中 `KVM_EXIT_MMIO` 回 QEMU → 下次 KVM_RUN 时 `kvm_handle_mmio_return`（**KVM 信任 QEMU 填回的数据**，len 取 ESR）。vhost：`vhost_task` 内核线程 `CLONE_VM` 共享 QEMU mm，用**自己的** iotlb/umem 做 GPA→HVA，与 KVM 仅经 eventfd 耦合。VFIO 直通：arm64 上 `kvm_arch_start_assignment` 是 **no-op**【F】（`__KVM_HAVE_ARCH_ASSIGNED_DEVICE` 仅 x86 有）；设备 DMA 翻译完全在 SMMU 域（VFIO type1 pin FOLL_LONGTERM，先 unmap IOMMU 后 unpin）；**KVM S2 与 SMMU TLB 是独立失效域，内核内无通知链路**【F】。

### 1.2 威胁参与者

1. **guest 内攻击者**（租户，任意 guest 内核权限）：主要威胁源，攻击面为陷出接口、guest RAM 中的表、vring；
2. **被攻破的 QEMU 进程**：拥有 memslot/ioeventfd/routing 配置权与 VFIO fd，可放大为任意 VM 控制；
3. **恶意 host 进程**（fd 传递/共享 mm 场景）：经 irqfd eventfd、VFIO fd 伪造注入或设备绑定；
4. **恶意设备**（DMA/MSI 源，不受信任的硬件所有者）：受 SMMU 与 GICv4 绑定约束；
5. **并发时序**（非恶意）：协议缺陷等价于攻击者。

---

## 2. 数据流图与信任边界划分

### 2.1 DFD 符号约定

| DFD 元素 | 图形 | Mermaid 形状 |
|---|---|---|
| 外部实体（External Entity） | 矩形 | `[文本]` |
| 处理过程（Process） | 圆角矩形 | `(文本)` |
| 数据存储（Data Store） | 圆柱（Mermaid 无 Gane-Sarson 开口矩形，以圆柱替代） | `[(文本)]` |
| 数据流（Data Flow） | 带标签箭头 | `-->|标签|` |
| 信任边界（Trust Boundary） | 虚线框分组（Mermaid 以实线 subgraph 替代，图例说明） | `subgraph` |

> **命名约定**：图中每个元素的名字是后文威胁分析引用的唯一标识——威胁表"落点"列与图中节点/箭头标签一一对应。

### 2.2 DFD（VHE 模式：host 在 EL2）

```mermaid
flowchart TD
    %% ===== 外部实体（矩形）=====
    Guest[Guest OS / vCPU<br/>EL1+EL0]
    QEMU[QEMU 进程<br/>host EL0]
    Dev[物理设备<br/>PCIe/DMA/MSI]

    %% ===== 处理过程（圆角矩形）=====
    KVM(KVM 公共层<br/>ioctl/memslot/io bus/irqfd/ioeventfd/mmu_notifier)
    KVMARM(KVM/arm64 运行循环与陷出处理<br/>run loop/陷出分派/hypercall/PSCI/sysreg/S2 缺页)
    VGICPROC(vGIC/ITS 模拟<br/>vgic.c/vgic-its.c/vgic-mmio)
    HYP(EL2 hyp 代码<br/>世界切换/TLBI/LR 切换（临界区）)
    PVM(PVM 软件模拟【V】<br/>shadow S1/指令解码)
    VHOST(vhost 内核线程<br/>共享 QEMU mm)
    KVMBRIDGE(KVM-VFIO 桥接<br/>virt/kvm/vfio.c)
    VFIO(VFIO/IOMMU/SMMU 驱动)
    MM(Host MM<br/>回收/迁移/THP split)
    GICHW(GIC/ITS/定时器<br/>硬件)

    %% ===== 数据存储（圆柱）=====
    SLOTS[(memslots<br/>GPA↔HVA)]
    S2[(Stage-2 页表<br/>VMID/VTTBR)]
    TLB[(硬件 TLB)]
    VCPU[(vcpu 状态<br/>mode/requests/arch/FP 归属)]
    VGICST[(vgic 中断状态<br/>vgic_irq/AP list/LPI 列表/GICv4 vPE)]
    ITSTBL[(ITS/LPI 表<br/>guest RAM 内)]
    RAM[(Guest RAM<br/>QEMU 地址空间)]
    IOBUS[(kvm_io_bus 路由<br/>ioeventfd/coalesced ring)]
    VHOSTIOTLB[(vhost iotlb/umem)]
    SMMUPGT[(SMMU 页表<br/>STE/CD + VFIO pinned 页)]

    %% ===== 信任边界（subgraph）=====
    subgraph DOM_GUEST[Guest 域（不可信，EL1/EL0）]
        Guest
    end

    subgraph DOM_USER[Host EL0 用户态（VMM，可信但可能被攻破）]
        QEMU
    end

    subgraph DOM_KERN[Host EL2 内核（KVM，可信）]
        KVM
        KVMARM
        VGICPROC
        HYP
        PVM
        VHOST
        KVMBRIDGE
        VFIO
        MM
        SLOTS
        S2
        VCPU
        VGICST
        IOBUS
        VHOSTIOTLB
        SMMUPGT
    end

    subgraph DOM_GUESTRAM[交叉地带：Guest RAM（内容 guest 控制；物理在 QEMU mm；KVM 经 memslot HVA 访问——TB5）]
        RAM
        ITSTBL
    end

    subgraph DOM_HW[硬件域（受控硬件 + 不可信设备）]
        TLB
        GICHW
        Dev
    end

    %% ===== 数据流（命名，与后文一一对应）=====
    Guest -->|"陷出流：S2 缺页/MMIO/HVC/SMC/WFx"| HYP
    Guest -.->|"PVM 陷出流（无 S2，shadow S1）【V】"| PVM
    Guest -.->|"直接读写（内容所有权）"| RAM
    Guest -.->|"直接写（BASER/CBASER/PENDBASER 指向的表内容）"| ITSTBL
    HYP -->|"未处理退出（ESR/FAR）"| KVMARM
    KVMARM -->|"退出回报流：KVM_EXIT_MMIO/NISV/HYPERCALL/SYSTEM_EVENT"| QEMU
    QEMU -->|"配置流：KVM_RUN/memslot/ioeventfd/irqfd/coalesced 注册"| KVM
    KVM -->|"请求/kick 流：请求位/IPI"| KVMARM
    KVMARM -->|"EL2 调用流：TLBI/vcpu run（VHE 直接调用）"| HYP
    MM -->|"mmu_notifier 流：unmap gfn/TLBI/change_pte"| KVM
    KVMARM -->|"中断注入流：queue_irq/AP list 更新"| VGICPROC
    VGICPROC -->|"LR 装载/VMCR（进 guest 前）"| HYP
    HYP -->|"host IRQ/doorbell/maintenance IRQ"| KVMARM
    KVMARM -->|"ITS 命令流：CWRITER 触发命令解析"| VGICPROC
    VGICPROC <-->|"ITS 表流：DTE/CTE/ITT/命令队列/pending 表读写"| ITSTBL
    Dev -->|"DMA 流：IOVA 事务"| VFIO
    VFIO -->|"翻译后访存"| RAM
    Dev -->|"MSI 流：LPI 门铃"| GICHW
    GICHW -->|"直投/注入（irqfd/门铃回铃）"| VGICPROC
    QEMU -->|"VFIO 映射流：IOVA map/pin"| VFIO
    QEMU -->|"vhost 配置流：SET_MEM_TABLE/IOTLB 消息"| VHOST
    VHOST -->|"vring 数据流：uaccess 读写"| RAM
    VHOST -->|"翻译查询：GPA→HVA"| VHOSTIOTLB
    KVMARM -.->|"eventfd 信号流：ioeventfd 命中/kick"| VHOST
    VHOST -.->|"call eventfd"| QEMU
    KVMARM -.->|"ioeventfd 触发流：命中 → eventfd → VMM 动作"| QEMU
    QEMU -->|"MMIO 回填流：mmio.data 随 KVM_RUN 回填"| KVMARM
    KVMARM -->|"S2 缺页映射/权限更新（walker BBM 写 PTE）"| S2
    HYP -->|"VTTBR/VTCR 装载（世界切换）"| S2
    S2 -.->|"硬件 Stage-2 walker 只读（翻译）"| TLB
    HYP -->|"TLB 维护（失效）"| TLB
    KVMARM --> SLOTS
    KVMARM --> VCPU
    VGICPROC --> VGICST
    KVMARM --> IOBUS
    VFIO --> SMMUPGT
    KVM -->|"VFIO fd 挂载（FILE_ADD）"| KVMBRIDGE
    KVMBRIDGE --> VFIO
```

> 注：硬件 GIC/ITS、SMMU、MMU 的处理语义已并入 `GICHW`/`VFIO`/`TLB` 元素；LR 装载经 `HYP`（EL2 硬件寄存器）作用于硬件 vGIC。VHE 下所有流程发生在 EL2 内或 EL2↔硬件之间，不存在 EL1↔EL2 边界。

### 2.3 图中各元素的职责说明与术语对照

**处理过程**：

| 图中元素 | 对应代码 | 职责 | 上游/官方叫法 |
|---|---|---|---|
| KVM 公共层 | `virt/kvm/`（kvm_main.c、eventfd.c、irqchip.c、coalesced_mmio.c、dirty_ring.c） | 架构无关的 KVM 核心：ioctl 入口与参数校验、memslot 生命周期、kvm_io_bus 路由、irqfd/ioeventfd、GSI 中断路由、mmu_notifier 回调注册、dirty log | "generic KVM"（通用 KVM 层）——"公共层"是本笔记的中文意译 |
| KVM/arm64 运行循环与陷出处理 | `arch/arm64/kvm/` 中除 `hyp/`、`vgic/`、`pvm/` 外的代码：arm.c 主循环、handle_exit.c、sys_regs.c、psci.c、hypercalls.c、mmio.c、mmu.c 缺页路径 | vCPU 运行主循环（`kvm_arch_vcpu_ioctl_run`，arm.c:1288）+ 陷出分派（`handle_exit` + `arm_exit_handlers[]`，handle_exit.c:259/372）+ 分派表各 handler 的实现（sysreg/S2 缺页/MMIO/PSCI/SMCCC/WFx 等）+ **S2 页表 walker 调用**（`kvm_pgtable_stage2_map/unmap`，BBM 协议写 PTE；walk 中的 TLBI 经 kvm_call_hyp 进 EL2 临界区） | 上游无统称，常称 "vCPU run loop"（主循环）+ "exit handling / trap dispatch"（陷出处理），本笔记合称"运行循环与陷出处理" |
| vGIC/ITS 模拟 | `arch/arm64/kvm/vgic/`（vgic.c、vgic-v3.c、vgic-mmio*.c、vgic-its.c） | 软件实现 GICv3 中断状态机（pending/active/优先级/路由）与 ITS 表/命令语义（DTE/CTE/ITT/LPI 注入） | "vGIC"（virtual GIC），官方术语 |
| EL2 hyp 代码 | `arch/arm64/kvm/hyp/`（VHE 下：vhe/switch.c、vhe/tlb.c、hyp/entry.S、hyp/vgic-v3-sr.c；nVHE 下另有 hyp/nvhe/ 全套独立程序） | 世界切换临界区（进出 guest 的上下文保存恢复）、VTTBR/VTCR 装载、TLBI 原语执行、LR/APR/VMCR 切换、陷出第一落点过滤（`fixup_guest_exit`，能处理的就地处理并重入 guest）。**注**：hyp/pgtable.c 的页表 walker 虽在此目录，但编译进内核主体，由运行循环在缺页路径调用 | "hyp code"，**官方术语**（hyp = hypervisor 缩写，内核源码目录即此名） |
| PVM 软件模拟【V】 | `arch/arm64/kvm/pvm/`（pvm.c、pvm/mmu.c、pvm/exception.c 等） | OLK 厂商模式（`kvm-arm.mode=pvm`）：guest kernel 跑在物理 EL0、无 Stage-2，KVM 以影子 stage-1 + 软件逐条指令解码模拟 TLBI/AT/DC/sysreg 等 | OLK 特性名 "PVM"（与 pKVM 的 protected VM 无关） |
| vhost 内核线程 | `drivers/vhost/`（vhost.c、net.c、vsock.c、scsi.c）+ `kernel/vhost_task.c` | 内核侧 virtio 后端：以 `vhost_task` 线程（`CLONE_VM` 共享 QEMU mm）处理 vring 描述符，用自有 iotlb/umem 做 GPA→HVA 翻译，与 KVM 仅经 eventfd 耦合 | "vhost"，官方术语 |
| KVM-VFIO 桥接 | `virt/kvm/vfio.c` | 维护 VM 关联的 VFIO fd 链表、coherency 标志、设备 assign 通知（arm64 上 `kvm_arch_start/end_assignment` 为空实现） | 上游称 "KVM-VFIO device" |
| VFIO/IOMMU/SMMU 驱动 | `drivers/vfio/` + `drivers/iommu/`（arm-smmu-v3 等） | 设备直通：DMA 映射建立/撤销（IOVA→PA）、页 pin/unpin（FOLL_LONGTERM，unmap 先于 unpin）、SMMU 页表（STE/CD）管理 | "VFIO / SMMUv3 driver"，官方术语 |
| Host MM | `mm/` 核心 + mmu_notifier 机制 | 宿主内存回收、迁移、THP split 前经 mmu_notifier 通知 KVM 撤销 S2 映射并失效 TLB（kvm_main.c:818-867 的 range start/end） | "host MM"（宿主内存管理子系统） |
| GIC/ITS/定时器（硬件） | 硬件本身（驱动在 `drivers/irqchip/`：irq-gic-v3.c、irq-gic-v3-its.c） | 物理中断分发、ITS 门铃→LPI 翻译、GICv4 直投（VLPI/vPE/doorbell）、arch timer 到期信号 | GICv3/GICv4/ITS/arch timer，架构官方名 |

**数据存储**：

| 图中元素 | 实际内容 | 关键性质 |
|---|---|---|
| memslots | `struct kvm_memory_slot` 数组（kvm_host.h:601-625） | GPA↔HVA 映射+flags；双缓冲+RCU 切换；S2 PTE 只存 PA 不持页引用 |
| Stage-2 页表 | `kvm_pgtable`（hyp/pgtable.c）+ VMID 分配器（vmid.c） | 硬件 walker 使用的页表；BBM 协议维护；VMID 回卷需全刷 |
| 硬件 TLB | CPU 内缓存 S2 翻译的硬件结构 | 按 VMID 打标隔离；失效靠 TLBI 广播 |
| vcpu 状态 | `struct kvm_vcpu`（mode/requests/arch.ctxt/fault/mp_state/FP 归属） | mode/requests 为无锁协议（smp_mb/cmpxchg） |
| vgic 中断状态 | `struct vgic_irq`/AP list/LPI 列表/GICv4 vPE（include/kvm/arm_vgic.h） | 软件状态机在 EL1；LR 只做世界切换时的影子 |
| ITS/LPI 表 | guest RAM 中的 DTE/CTE/ITT/命令队列/LPI config+pending 表 | **guest 可直接写**；KVM 经 memslot HVA 读写 |
| Guest RAM | QEMU 进程地址空间页面 | 归属 host EL0 用户态；guest 内容填充 |
| kvm_io_bus 路由 | KVM MMIO 设备路由表 | 内核内设备（vGIC/ITS）优先、ioeventfd/coalesced 匹配 |
| vhost iotlb/umem | vhost 自己的 GPA→HVA 区间表 | 独立于 KVM memslot 的另一套翻译 |
| SMMU 页表 + VFIO pinned 页 | STE/CD、IOVA→PA 映射、VFIO type1 pin 的页 | 与 KVM S2 是独立失效域，无内核内通知链路 |

### 2.4 数据流清单

| 数据流（图内名称） | 源→目标 | 数据类型 | 接口 | guest 可控? | 校验 | 跨信任边界 |
|---|---|---|---|---|---|---|
| 陷出流 | Guest→EL2 hyp 代码 | ESR/FAR/HPFAR/访问类型 | 硬件陷出 | 部分（指令/IPA 触发，长度由 SAS 限 1/2/4/8） | FSC 白名单、IPA 上界、memslot 查找 | Guest↔Host EL2 |
| PVM 陷出流【V】 | Guest→PVM 软件模拟 | 指令流/shadow S1 描述符 | 物理 EL0 陷出 | 是（指令流） | shadow walk 校验（未审计） | Guest↔Host |
| 退出回报流 | KVM/arm64 运行循环与陷出处理→QEMU | MMIO 地址/len/data、NISV ESR、hypercall 参数、PSCI 事件 | kvm_run 共享页 | 是（地址/数据/功能号） | KVM 侧有限校验，QEMU 需重验 | 内核↔用户态 |
| 配置流 | QEMU→KVM 公共层 | 内存区域/ioeventfd 路由/GSI 路由/MSI 数据 | ioctl | VMM 可控 | 对齐/溢出/重叠/flags/长度 | 用户态↔内核 |
| 请求/kick 流 | KVM 公共层→KVM/arm64 运行循环与陷出处理 | 请求位、kick | requests 位图+IPI | 否（host 内部） | 屏障协议 | 无（同域） |
| EL2 调用流 | KVM/arm64 运行循环与陷出处理→EL2 hyp 代码 | TLBI 命令、vCPU 运行 | EL2 内直接调用（VHE） | 否 | — | 无（同 EL） |
| mmu_notifier 流 | Host MM→KVM 公共层 | 回收/迁移范围、新 PTE | mmu_notifier | 否（host 内部） | seq 计数器协议 | 无（同域） |
| 中断注入流 | KVM/arm64 运行循环与陷出处理→vGIC/ITS 模拟 | IRQ 注入请求 | 函数调用 | 间接（guest 影响 IRQ 状态） | vgic 状态机+owner 校验 | 无（同域） |
| LR 装载流 | vGIC/ITS 模拟→EL2 hyp 代码→硬件 GIC | LR 内容、VMCR、vPE resident | EL2 硬件寄存器 | 间接 | vgic 状态机 | 软件↔硬件 |
| host IRQ 流 | 硬件 GIC→KVM/arm64 运行循环与陷出处理 | host IRQ/doorbell/maintenance | 硬件中断 | 否 | — | 硬件↔软件 |
| ITS 命令流 | KVM/arm64 运行循环与陷出处理→vGIC/ITS 模拟 | CWRITER 写触发 | MMIO 陷出 | 是（命令内容在 guest RAM） | 命令语义校验（部分） | Guest↔Host |
| ITS 表流 | vGIC/ITS 模拟↔ITS/LPI 表 | DTE/CTE/ITT/命令队列/pending 表 | memslot HVA copy | 是（guest 直接写表） | ID 范围、可见 GFN（**无只读检查**） | Guest RAM↔内核 |
| DMA 流 | 物理设备→VFIO/IOMMU/SMMU 驱动→Guest RAM | DMA 读写 | IOVA 翻译 | 设备所有者（不可信） | SMMU 页表+VFIO pin 边界 | 设备↔内存 |
| MSI 流 | 物理设备→硬件 GIC/ITS | MSI/LPI | ITS 门铃+直投 | 设备所有者 | vLPI 映射 | 设备↔中断 |
| VFIO 映射流 | QEMU→VFIO/IOMMU/SMMU 驱动 | IOVA 映射/pin | ioctl | VMM | 对齐/回绕/重叠/DMA owner claim | 用户态↔内核 |
| vhost 配置流 | QEMU→vhost 内核线程 | 内存表/IOTLB 区间 | char dev ioctl | VMM 配置、guest 触发 | umem_access_ok/区间校验 | 用户态↔内核 |
| vring 数据流 | vhost 内核线程↔Guest RAM | vring 描述符/缓冲 | uaccess | 是（guest 写 vring） | 描述符索引/嵌套/对齐校验 | Guest RAM↔内核 |
| eventfd 信号流 | KVM/arm64 运行循环与陷出处理↔vhost 内核线程 | kick/call | eventfd | guest 触发（kick） | eventfd 机制 | 进程间 |
| ioeventfd 触发流 | KVM/arm64 运行循环与陷出处理→QEMU | MMIO 写命中→eventfd | eventfd | guest 触发（MMIO 写） | datamatch/长度/地址精确匹配 | 内核↔用户态 |
| MMIO 回填流 | QEMU→KVM/arm64 运行循环与陷出处理 | mmio.data 回填值 | kvm_run 共享页 | VMM 可控 | **KVM 不校验**（len 取 ESR） | 用户态↔内核 |

**两点关键说明**：vhost 与 KVM 无直接内核 API（仅 eventfd 耦合，vhost 用自己的 iotlb 做翻译）；arm64 上"远程 TLB 失效"是 EL2 的 inner-shareable TLBI 广播，不是 request 路径——图中如实反映。

### 2.5 信任边界划分

| 边界 ID | 涉及组件 | 信任关系 | 跨越边界的数据 | 必需的安全控制 |
|---|---|---|---|---|
| TB1 | Guest(EL1/EL0) ↔ Host EL2 | **guest 不可信** ↔ host 可信 | 陷出（ESR/FAR/HPFAR）、指令/访存、HVC/SMC 参数 | trap 配置（HCR_EL2/CPTR）、ESR EC 分派白名单、S2 翻译隔离、`fixup_guest_exit` 过滤 |
| TB2 | QEMU(host EL0) ↔ KVM(EL2) | QEMU 可信（VMM 操作者），**按"可能被攻破"对待** | ioctl 参数（memslot/路由/设备 fd）、kvm_run 回填数据 | `kvm->mm==current->mm`、`vcpu->mutex`、参数校验、`KVM_MEMSLOT_INVALID` 协议、VMM 侧重验 |
| TB3 | VM A ↔ VM B | 互不信任 | 无直接流（经共享硬件/内核） | S2+VMID 隔离、per-VM 数据结构、VMID 回卷全刷、TLBI 覆盖完整性 |
| TB4 | vCPU A ↔ vCPU B（同 VM） | guest 内部信任域 | PSCI CPU_ON 的 reset PC/r0、SGI | `mp_state_lock` 保一致性；**语义安全由 guest 自负**（设计决定） |
| TB5 | Guest RAM（QEMU mm）↔ KVM 解析器 | 半可信：guest 可写其 RAM，内核据此解析 | ITS/LPI 表、vring、pending 表 | 可见性检查（`kvm_is_visible_gfn`）、copy helper 失败安全、vhost iotlb/desc 校验 |
| TB6 | 设备 DMA ↔ 内存/中断 | **设备不可信** | DMA 读写、MSI | SMMU STE/CD/页表、VFIO MAP 校验+pin、unmap 先于 unpin、GICv4 vLPI 绑定 |
| TB7 | Host MM ↔ KVM | 双方可信，并发敏感 | 回收/迁移范围、新 PTE | `mn_active_invalidate_count`、`mmu_invalidate_seq` 协议、mmu_lock 写锁 |
| TB8 | 厂商扩展（PVM/virtCCA/RME）↔ 标准路径 | 未审计 | shadow S1 walk、指令解码、设备委派 | 需专项建模（PVM 下 guest kernel 跑在物理 EL0、无 S2，是 VHE 基准的例外；自认"不恢复完整特权隔离" pvm.c:68-74） |

**"能否被绕过"关键点**：TB1 绕过着=PVM 模式（无 S2，靠 shadow S1）；TB2 绕过条件=同进程内 fd 传递（`mm` 检查可被同 mm 线程满足）；TB5 的 KVM 侧解析器健壮性即边界强度；TB6 依赖 pin 与 unmap 顺序。

---

## 3. STRIDE 威胁分析

### 3.1 STRIDE 定义与 STRIDE-per-element 映射

| 类别 | 含义 | 对应属性 |
|---|---|---|
| S 身份伪造 | 冒充实体/伪造请求来源 | 认证 |
| T 数据篡改 | 未授权修改数据/配置/状态 | 完整性 |
| R 抵赖 | 否认安全敏感操作、无审计 | 可追责性 |
| I 信息泄露 | 未授权读取/侧信道 | 机密性 |
| D 拒绝服务 | 资源耗尽/畸形输入致崩溃 | 可用性 |
| E 权限提升 | 越权操作/跨隔离边界 | 授权控制 |

**STRIDE-per-element 映射表**（哪类组件重点查哪几类）：

| DFD 元素 | S | T | R | I | D | E | 本模型落点 |
|---|---|---|---|---|---|---|---|
| 外部实体 | ✓ | | | | | | 作为攻击者发起（§3.2.1），元素级威胁落在其交互边界上 |
| 处理过程 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 9 项（§3.2.2） |
| 数据存储 | | ✓ | | ✓ | | | 6 项（§3.2.3） |
| 数据流 | | ✓ | | ✓ | ✓ | | 7 项（§3.2.4） |

基准映射**非绝对限制**：外部实体可发过量请求造成 DoS；数据流源身份未认证可产生伪造（irqfd 伪造注入源即属此类扩展）。共识别 **22 项威胁**，以下按图内组件逐一分析——"落点"列的名字与 §2.2 图中元素一一对应。

### 3.2 按组件分析

#### 3.2.1 外部实体（Guest OS / vCPU、QEMU 进程、物理设备）

外部实体是攻击的**发起方**而非被攻击点——威胁不落在元素本身，而落在它们与系统的交互边界上（数据流/被写入的存储）。三者的攻击能力已列于 §1.2；由它们发起的威胁分散在以下三节中。其中 S 类（身份伪造）完全由外部实体发起：见 §3.2.4 的"irqfd 伪造注入源"。

#### 3.2.2 处理过程（9 项）

处理过程是 S/T/R/I/D/E 全覆盖的元素：既要防外部输入（S/T），自身也要不泄密（I）、不崩溃（D）、不被借手越权（E），并留下审计（R）。

| 威胁（按图内元素名归位） | 类别 | 威胁描述与攻击场景 | 前置条件 | 现有控制 | 验证状态 |
|---|---|---|---|---|---|
| KVM/arm64 运行循环与陷出处理：PSCI 跨 vCPU 状态覆写 | T | guest 经 CPU_ON 覆写另一 vCPU 的 reset PC/r0/be——VM 内篡改（设计允许） | guest 任意内核权限 | mp_state_lock；语义为 guest 内部事务 | Not Applicable（威胁级别） |
| EL2 hyp 代码：S2 walker 并发协议 | T | 并发（shared walker + BBM + RCU 延迟释放）若协议有误，可致页表结构损坏/释放后使用 | 复杂并发时序 | BBM LOCKED PTE、cmpxchg、RCU free、mmu_lock；**无形式化证明** | Under Investigation |
| KVM 公共层：安全操作无审计 | R | memslot 变更、设备 attach 等安全敏感操作无内核审计日志，多租户管理面不可追溯 | 需要事后取证 | 无（kernel 侧）；VMM 侧日志 | Identified |
| KVM/arm64 运行循环与陷出处理：sysreg 表项错误 | I | `sys_reg_descs` 表项/trap 配置错误 → guest 读/写不应暴露的宿主可见状态 | 表项缺陷 | 未知编码→UNDEF（sys_regs.c:4055-4062）；表驱动；**未全表审计** | Under Investigation |
| vhost 内核线程：共享 mm 越界 | I | vhost worker `CLONE_VM` 共享 QEMU mm，guest 数据驱动的高权限 worker 若 uaccess 越界可读写 QEMU 进程任意内存 | vhost 使用 + 描述符/iotlb 校验缺陷 | iotlb/umem 区间校验、access_ok；与"vring 描述符回绕"同源 | Under Investigation |
| KVM/arm64 运行循环与陷出处理：S2 映射越界逃逸 | E | guest 诱导 S2 映射越过 memslot 边界（映射非本 VM 页）→ 逃逸 | 缺页路径校验缺陷/memslot 竞态 | 分层校验（IPA 上界、memslot 查找、INVALID 协议、SRCU+seq）；**设计上已封，是最高价值不变量** | Mitigated（设计级） |
| KVM-VFIO 桥接：VFIO fd 任意挂载 | E | 同进程（mm 相同）内任意 VFIO fd 可 `KVM_DEV_VFIO_FILE_ADD` 挂到 VM——KVM 不校验 fd 所有权链 | 同 mm 线程持有他租户 VFIO fd | 同 mm 检查、group 单次打开、DMA owner claim、no-IOMMU 需 CAP_SYS_RAWIO | 信任假设内 Mitigated；多租户部署 Under Investigation |
| KVM/arm64 运行循环与陷出处理：厂商 hypercall 校验不足 | E | guest 调用 HISI IPIV/PVTIMER/TIMER_EARLY_INJECT 等厂商功能号，参数直接进入 host 处理（hypercalls.c:450-491）——校验面未审计 | 对应 config 开启（本 .config 仅 IPIV 开） | SMCCC filter/firmware bitmap；厂商 handler 各自校验 | Under Investigation |
| PVM 软件模拟：解析器未审计 | E | guest kernel 运行在物理 EL0，其指令流/页表描述符直接进入 KVM 解析器（`kvm_pvm_read_guest_insn`、shadow S1 walk，mmu.c:2142-2174）——解析器缺陷=host 提权；自认无完整特权隔离（pvm.c:68-74） | PVM 模式启用 | shadow S1 权限投影、walk 校验；**未逐条审计** | Under Investigation（优先级最高待审） |

检查未见落点威胁的进程：**EL2 hyp 代码**（世界切换路径）、**VFIO/IOMMU/SMMU 驱动**、**Host MM**——它们的风险经由数据流/存储条目体现。

#### 3.2.3 数据存储（6 项）

数据存储只查 T（被篡改）与 I（被读取）两类——存储自己不会伪造身份或越权，但可被容量耗尽（D 扩展）。

| 威胁（按图内元素名归位） | 类别 | 威胁描述与攻击场景 | 前置条件 | 现有控制 | 验证状态 |
|---|---|---|---|---|---|
| ITS/LPI 表（guest RAM 内）：表篡改 | T | guest 篡改自己 RAM 中的 DTE/CTE/ITT/命令队列/pending 表，vGIC/ITS 模拟解析这些表决定中断路由；构造畸形表可改变注入目标/触发回写 | guest 正常执行（无需逃逸） | `vgic_its_check_id/event_id`、target<online_vcpus、physical ID<2^16、可见 GFN 检查（**无只读检查**，vgic-its.c:1107-1191） | VM 内围栏 Mitigated；解析器健壮性 Under Investigation |
| 硬件 TLB + Stage-2 页表：TLB 失效不完整 | I | **核心不变量**：TLB 失效不完整 → 残留 S2 条目 → 本 VM 的 vCPU 用陈旧映射访问已回收/重分配的 host 页（可含他 VM 数据）→ 跨 VM 泄露 | 任一 unmap 路径漏刷 TLB（BBM/defer/迁移/回卷） | BBM 协议、`vmalls12e1is` 广播、`last_vcpu_ran` 本地刷、VMID 回卷全刷；arm64 无 request 兜底（**单点**） | Mitigated（设计级） |
| vcpu 状态（FP 归属）：FP/SVE 状态泄露 | I | FP 寄存器跨上下文泄露（guest A 的 FP 数据残留在 guest B 上下文） | `fp_owner` 状态机错误/竞态 | `fp_owner` 三态机（kvm_host.h:555-568）、fpsimd.c 切换 | Mitigated |
| vgic 中断状态（GICv4 vPE）：pending_last 竞态 | I | `pending_last` 无锁读（vgic.c:1145）→ 门铃/注入竞态致中断状态误报 | GICv4 直投启用（默认关） | 默认关闭；启用后依赖 ITS 驱动协议 | Under Investigation |
| vgic 中断状态（LPI 列表）：无界增长 | D | ITS MAPI 高频创建 LPI（physical ID<2^16）→ `vgic_add_lpi` 无界内存增长 | guest 任意执行 | 2^16 上界 + pending 表 GPA 可见性 | Mitigated（有限上界） |
| vcpu 状态（requests 位图）：请求位无消费者 | D | 若某路径置了无消费者请求位（如 arm64 的 `KVM_REQ_TLB_FLUSH`），vCPU 永久退出循环——**当前不可达，回归风险** | 未来代码改动 | 当前 arm64 无 TLB request 生产点 | Mitigated（当前）；列为回归护栏 |

检查未见落点威胁的存储：**memslots**（校验完整）、**Guest RAM**（自身内容属 guest 所有，风险经数据流体现）、**kvm_io_bus 路由**（注册校验见配置流）、**vhost iotlb/umem**（经 vring 数据流体现）、**SMMU 页表**（经 VFIO 映射流体现）。

#### 3.2.4 数据流（7 项）

数据流查 T（途中被篡改）、I（途中被泄露）、D（流被洪水淹没/放大）——另当数据流源身份未经认证时，产生 S 类扩展（irqfd 伪造注入源）。

| 威胁（按图内元素名归位） | 类别 | 威胁描述与攻击场景 | 前置条件 | 现有控制 | 验证状态 |
|---|---|---|---|---|---|
| 中断注入流：irqfd 伪造注入源 | S | 任何持有 irqfd eventfd 的 host 进程可向 guest 注入中断——注入者身份仅由 fd 权限约束 | 获得 eventfd fd（fork/SCM_RIGHTS/被攻破的 QEMU 线程） | fd 权限模型、routing 由 VMM 配置、`vgic_valid_spi` 校验 | Mitigated（fd 权限模型） |
| vring 数据流：vring 描述符回绕 | T | guest 构造 vring 描述符使 `translate_desc` 的 `addr+len-1` 回绕，绕过区间校验使 worker uaccess 越界 | 运行 vhost-net/vsock 的 VM | 描述符索引/嵌套/对齐校验（vhost.c:2662-2780）；**回绕无显式检查**（vhost.c:2507） | Under Investigation |
| 配置流：coalesced 区间截断 | T | VMM 误配（或利用缺校验）注册负/超大 coalesced zone：`__u32 size`→`int len` 无上界校验（coalesced_mmio.c:156-158），可能破坏 io bus 区间匹配 | VMM 调用 ioctl 的权限 | 安装路径 flags/对齐校验；size 上界**缺失** | Under Investigation |
| MMIO 回填流：回填数据信任 | I | KVM 信任 QEMU 回填的 `run->mmio.data`（不校验 len/is_write 一致性）——攻破 QEMU 者可向 guest 注入任意读回值（但 QEMU 本就掌控该 VM） | QEMU 被攻破 | VMM 信任模型；数据仅影响本 VM | Mitigated（信任模型内） |
| ITS 命令流：命令处理无节流 | D | guest 写 CWRITER 制造任意量命令流，处理无节流、错误静默忽略（vgic-its.c:1796-1812）→ host CPU/内存消耗 | guest 任意执行 | 无节流；每命令经 guest RAM 读（慢路径放大） | **Validated（暴露面）** |
| EL2 调用流（TLBI）：广播放大 | D | guest 内存搅动（THP split/缺页/migration）→ mmu_notifier → `vmalls12e1is` **全机广播**串行等待 → 跨租户 host 级 DoS 放大 | 多 VM 共存 + 内存压力 | 无（基线设计；direct-tlbi 系列的动机） | **Validated（暴露面）** |
| ioeventfd 触发流：写放大 | E | guest MMIO 写命中 ioeventfd → eventfd → 触发 VMM 侧任意动作；若 VMM 把敏感动作绑到 ioeventfd，guest 获得写放大能力 | VMM 配置策略 | datamatch/长度/地址精确匹配；安全策略在 VMM | Mitigated（VMM 策略域） |

### 3.3 代表性攻击场景

**场景 A（ITS/LPI 表篡改）**：guest 驱动写 ITS 命令队列 + DTE/ITT 表 → `vgic_its_process_commands` 读表时仅验证 ID 范围与 GFN 可见性 → 构造 ITTE 指向任意 collection → `MOVI` 把 LPI 目标改到任意 vCPU → 该 VM 内中断投递被 guest 劫持（预期语义内）；升级路径：表内容诱导 KVM 在 `kvm_write_guest_lock` 回写时命中只读 memslot → 写失败静默 → 状态分裂（pending_latch 与表不一致）→ 后续 fold/EOI 逻辑异常。**影响限于本 VM**，除非解析器内存缺陷（→E 类）。

**场景 B（广播 TLBI 放大）**：租户 VM 触发内存回收/THP split → host MM 调 `kvm_mmu_notifier_invalidate_range_start`（kvm_main.c:818）→ arm64 `kvm_arch_flush_remote_tlbs`（mmu.c:174）→ `vmalls12e1is` 在 inner-shareable 域广播并等待完成 → 128 核机上每次 memslot/dirty-log/回收操作全机同步抖动；多租户放大 → host 级可用性。**证据链完整，暴露面确认**（这正是 direct-tlbi 立项动机）。

**场景 C（PVM 解析器）**：PVM 模式下 guest EL0 执行任意指令，未识别的 EC 走 `kvm_handle_unknown` 读 guest 指令流逐条解码模拟（TLBI/AT/DC/sysreg）→ 解码器对非法编码/寄存器索引的处理若无边界 → host 上下文越界。**本构建 PVM 代码常驻但需 mode=pvm 启用；未审计**。

### 3.4 威胁验证要点

- **预防性控制**（输入校验、锁、BBM、trap 白名单）整体健壮；**检测性控制普遍缺失**——无速率限制（ITS 命令）、无审计日志、无运行时不变量断言（如 nr_spis 32 对齐不变量、请求位消费完整性）。
- 两项 Validated 的判定依据："ITS 命令无节流"=vgic-its.c:1796-1812 无节流+错误忽略为**源码事实**（可利用性未做性能实测）；"广播 TLBI 放大"=广播路径与触发链全部有 file:line 证据且无任何缓解。
- Under Investigation 项均已在表中注明具体疑点位置（vhost.c:2507 回绕、coalesced_mmio.c:156-158 截断、vgic.c:1145 无锁读等），未构造 POC 前不判定为漏洞。
- 所有结论已区分事实/假设/推测（【F】/【A】标注）。

---

## 4. 风险评估

综合攻击可行性、所需权限、接口暴露度、安全影响、现有缓解六因素评级：

| 威胁 | 风险 | 依据 |
|---|---|---|
| PVM 软件模拟：解析器未审计 | **High** | 厂商代码未审计 + 自认隔离不足 + 解析 guest 输入；启用面未确认 |
| S2 映射越界逃逸 / TLB 失效不完整 | **Critical→残余 High** | 已 Mitigated 但为最高价值不变量，任何 TLB/映射改动（含 direct-tlbi 类优化）触碰即升危 |
| vhost 内核线程：共享 mm 越界 / vring 描述符回绕 | **High** | vhost worker 共享 QEMU mm，guest 数据直达 |
| EL2 调用流（TLBI）：广播放大 | **Medium** | 已验证暴露面、跨租户、无缓解 |
| ITS 命令流：命令处理无节流 | **Medium** | 已验证无节流 |
| 厂商 hypercall 校验不足 | **Medium** | 厂商 hypercall 面未审计 |
| ITS/LPI 表篡改 / coalesced 区间截断 | **Medium** | 解析器健壮性/类型截断 |
| sysreg 表项错误 | **Medium** | sysreg 表未全审计 |
| VFIO fd 任意挂载 | **Medium** | 多租户部署下 fd 传递 |
| FP/SVE 状态泄露 / S2 walker 并发协议 / pending_last 竞态 / 请求位无消费者 | **Low** | 已缓解/理论性 |
| irqfd 伪造注入源 / PSCI 跨 vCPU 状态覆写 / ioeventfd 写放大 / 安全操作无审计 / LPI 列表无界增长 | **Low** | fd 模型/VMM 策略域 |

---

## 5. 消减措施

| 优先级 | 措施 | 对象威胁 | 影响评估 |
|---|---|---|---|
| P0 | ITS 命令处理加预算/比例节流；错误命令计数告警 | ITS 命令流：命令处理无节流 | 代码改动小；正常吞吐下无感知，需与 GIC 架构语义核对 |
| P0 | vhost iotlb 区间校验测试 + 回绕疑点修复（显式 u64 溢出检查，vhost.c:2507） | vring 数据流：描述符回绕；vhost 内核线程：共享 mm 越界 | 一行级修复；性能无影响 |
| P0 | coalesced zone size 上界校验（coalesced_mmio.c:156-158） | 配置流：coalesced 区间截断 | 一行级修复；性能无影响 |
| P1 | PVM 专项安全审计（指令解码/影子 walk 边界）；默认不启用/明确启用条件 | PVM 软件模拟：解析器未审计 | 审计工作量大；启用条件收紧可能影响现有部署 |
| P1 | 定向/范围冲刷优化（direct-tlbi 系列）+ vCPU 数阈值回退广播 | EL2 调用流（TLBI）：广播放大 | 即当前主线工作；需保持 TLB 失效不完整这一不变量覆盖 |
| P1 | 厂商 SMCCC 功能号逐一核参数校验 + filter 默认收紧 | 厂商 hypercall 校验不足 | 需与厂商协商默认策略 |
| P2 | TLB 失效路径运行时断言/一致性测试（脏页迁移反例、超分压测）；改动评审强制覆盖 S2 映射越界逃逸与 TLB 失效不完整两个不变量 | TLB 失效不完整 / S2 映射越界逃逸 | 测试建设投入；长期收益高 |
| P2 | sysreg 全表核对（trap 位×权限×UNDEF 兜底） | sysreg 表项错误 | 表审计工作量大，一次性 |
| P2 | KVM-VFIO attach 增加 fd 来源验证（或文档化信任假设） | VFIO fd 任意挂载 | 需评估多租户部署模型 |
| P3 | KCSAN/lockdep 压测 vcpu->mode 与 shared walker；请求位消费完整性静态检查 | S2 walker 并发协议 / pending_last 竞态 / 请求位无消费者 | 验证工具链建设 |
| P3 | memslot/设备 attach 审计日志 | 安全操作无审计 | 可选，管理面诉求 |

---

## 6. 待解决问题

1. PVM/virtCCA/RME 路径未做逐行审计（本次范围=标准 KVM 路径，厂商分支只标注入口）
2. `vcpu->mode`/shared walker 缺形式化或 KCSAN 证据
3. vhost 回绕、coalesced 截断缺 POC 实测
4. QEMU 侧设备模型校验不在本树（外部实体，未覆盖）
5. ITS 只读 memslot 语义、guest 直接写 pending 表的架构模型假设未与 GIC 规范逐条比对

---

## 附录：验证状态与证据索引

| 威胁 | 关键证据（file:line） |
|---|---|
| TLB 失效不完整 / S2 映射越界逃逸 | kvm_main.c:2162-2201（memslot 校验）、mmu.c:2526-2547（IPA 上界）、pgtable.c:888-925（BBM）、vhe/tlb.c:204-226（vmalls12e1is）、vmid.c:49-77（回卷全刷） |
| 广播 TLBI 放大 | kvm_main.c:818-867（notifier start）、mmu.c:174-178（arch flush）、arm.c:1587-1642（无 request 消费） |
| ITS 命令处理无节流 / ITS/LPI 表篡改 | vgic-its.c:1796-1812（命令处理无节流）、1107-1191（可见性检查）、2034-2061（无 TRANSLATER 区域） |
| vring 描述符回绕 / vhost 共享 mm 越界 | vhost.c:2507（addr+len-1）、2561-2780（描述符校验）、vhost_task.c:123-131（CLONE_VM） |
| VFIO fd 任意挂载 | virt/kvm/vfio.c:155-163（仅 fget+is_valid）、kvm_main.c:4959（mm 检查）、kvm_host.h:1710-1727（arm64 钩子为空） |
| PVM 解析器未审计 | mmu.c:2142-2174（shadow walk）、pvm/exception.c:19（指令读取）、pvm.c:68-74（隔离注释） |
| coalesced 区间截断 | coalesced_mmio.c:156-158（__u32→int len） |
| pending_last 竞态 | vgic.c:1145（pending_last 无锁读） |
| irqfd 伪造注入源 / ioeventfd 写放大 | eventfd.c:1027-1056（ioeventfd 校验）、328-487（irqfd）、vgic-irqfd.c:41-50（SPI 注入） |

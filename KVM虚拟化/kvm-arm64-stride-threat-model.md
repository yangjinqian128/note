# KVM/arm64 虚拟化架构低层次 STRIDE 威胁建模报告

> **分析目标**：openEuler OLK-6.6（HEAD `5a6921970e86`）KVM/arm64 虚拟化架构——vCPU 执行环、内存虚拟化、中断虚拟化、设备虚拟化与 DMA 四大子系统。
> **方法**：low-level-stride 六阶段流程（架构理解 → DFD → 信任边界 → STRIDE 识别 → 威胁验证 → 缓解与报告），全部结论基于本树源码取证（file:line）。
> **标注约定**：**【F】** 源码事实；**【A】** 假设/推断；**【V】** OLK 厂商扩展（PVM、virtCCA/CCA、vTLBID、DVMBM、IPIV、HDBSS——多数在本树 `.config` 中关闭，但代码常驻）。

---

## 1. 执行摘要

**系统概述**：KVM/arm64 采用 EL2 硬件辅助虚拟化：guest 运行于 EL1/EL0（VHE 下 host 内核即 EL2），隔离由 Stage-2 页表 + VMID 提供；vGICv3 软件状态机运行于 EL1，EL2 只做 LR/APR/VMCR 世界切换；设备经 MMIO 模拟（QEMU）、virtio/vhost（内核线程）、VFIO 直通（SMMU 翻译）三条路径。

**分析范围**：标准 KVM 路径全量覆盖；厂商扩展（PVM/virtCCA/RME/vTLBID）标注入口与风险，未做逐行审计。

**主要安全问题**：
1. 最高风险集中在**厂商扩展**——PVM 模式 guest 指令流/页表直接进入 KVM 解析器且自认隔离不足（E4，High，未审计）；
2. **guest 数据直达 host 处理器**的路径——vhost worker 共享 QEMU mm（I5/T2，High，回绕疑点未证实）、ITS/LPI 表位于 guest RAM 由 KVM 解析（T1，Medium）；
3. 两个**已验证暴露面**——ITS 命令处理无节流（D1）、全机广播 `vmalls12e1is` 放大（D2，即 direct-tlbi 特性的动机）；
4. 检测性控制（速率限制/审计/运行时不变量断言）整体缺失。

**整体评估**：标准路径的隔离体系设计健全——memslot 协议、BBM+广播 TLB 失效、vGIC 状态机、KVM S2 与 SMMU TLB 独立失效域均未发现可跨 VM 利用的漏洞；残余风险集中于厂商代码与"guest 数据进入 host 解析器"的边界。

---

## 2. 系统架构

### 2.1 组件四分类

| 类型 | 组件 |
|---|---|
| **外部实体** | Guest OS/vCPU（EL1+EL0）；QEMU 进程（host EL0）；物理设备（PCIe/DMA）；Host GIC/ITS + arch timer（硬件） |
| **处理过程** | KVM 公共层（virt/kvm: kvm_main.c/eventfd.c/irqchip.c/vfio.c）；KVM/arm64 EL1（arm.c/handle_exit.c/mmu.c/vgic\*/arch_timer.c/sys_regs.c/psci.c/hypercalls.c）；EL2 hyp（hyp/switch.c/entry.S/pgtable.c/tlb.c/vgic-v3-sr.c）；mmu_notifier 回调（宿主 MM 线程）；vhost 内核线程（drivers/vhost，`vhost_task` 共享 QEMU mm）；VFIO/IOMMU/SMMU 驱动 |
| **数据存储** | `struct kvm`（memslots/mmu/srcu）；`struct kvm_vcpu`（mode/requests/arch.ctxt/fault/mp_state）；Stage-2 页表+VMID/VTTBR；硬件 TLB；Guest RAM（QEMU 进程地址空间——S2 PTE 只存 PA、**不持页引用**【F】mmu.c:2006-2009）；vgic_irq 状态+AP list；ITS 的 DTE/CTE/ITT/命令队列+LPI config/pending 表（**均在 guest RAM**【F】）；GICv4 VPT（host 页）；kvm_io_bus/ioeventfd/coalesced ring；vhost iotlb/umem；SMMU STE/CD/页表+VFIO pinned pages |
| **数据流** | KVM_RUN ioctl 与 exit_reason；MMIO exit/return；irqfd/ioeventfd eventfd 信号；S2 缺页陷出；TLBI；mmu_notifier；中断注入（LR/直投）；ITS 命令处理；DMA/MSI；PSCI CPU_ON（vCPU→vCPU）；SMCCC HVC/SMC；vring kick/call |

### 2.2 关键组件职责（按子系统）

**vCPU 执行环**【F】`kvm_vcpu_ioctl`(kvm_main.c:4654) → `kvm_arch_vcpu_ioctl_run`(arm.c:1743)：关抢占/中断 → `smp_store_mb(mode, IN_GUEST_MODE)`(arm.c:1826) → `kvm_call_hyp_ret(__kvm_vcpu_run)` → EL2 装 VTTBR/Stage-2/trap → eret 进 guest → 陷出后 `fixup_guest_exit` 先在 EL2 处理（能处理则直接重入）→ 否则 EL1 `handle_exit`(handle_exit.c:464) 按 ESR_ELx_EC 查 `arm_exit_handlers[]`(handle_exit.c:348-377)。**请求机制**：`vcpu->requests` 无锁位图 + `smp_wmb`/`test+clear+smp_mb__after_atomic`；`vcpu->mode` 三态 OUTSIDE/IN/EXITING 是 WAIT 类请求的同步判据（kvm_host.h:568-577 的 cmpxchg IN→EXITING 有副作用）。**关键事实**：arm64 不用 `KVM_REQ_TLB_FLUSH`——`kvm_flush_remote_tlbs` 走 arch 钩子直接 `kvm_call_hyp(__kvm_tlb_flush_vmid)` 发 `vmalls12e1is` 广播（mmu.c:174-178），check_vcpu_requests 无 TLB 消费项【F】。

**内存虚拟化**【F】memslot 校验（对齐/access_ok/重叠/IPA 上界，kvm_main.c:2162-2201 + mmu.c:2526-2547）→ S2 缺页 `kvm_handle_guest_abort`(mmu.c:2056)：FSC 白名单 + IPA 边界 → SRCU 下查 memslot → `user_mem_abort`(mmu.c:1643)：VMA 查询 + **mmu_lock 之外 GUP** + mmu_seq 检查点 + 读锁下 `stage2_map`。**核心安全契约**：S2 PTE 不持页引用；宿主回收/迁移/THP split 靠 mmu_notifier 先清 S2+TLBI，fault 侧用 `mmu_invalidate_seq` 检测过期 GUP 结果（kvm_main.c:818-892, mmu.c:1790-1853）【F】。页表走 BBM 协议（`KVM_INVALID_PTE_LOCKED` + cmpxchg shared walker + RCU 延迟释放子表）。锁：mmu_lock（arm64 为 rwlock）、slots_lock、slots_arch_lock、srcu、mn_invalidate_lock。

**中断虚拟化**【F】vGICv3 软件状态机全在 EL1（vgic.c/vgic-mmio\*/vgic-its.c），EL2 只管 LR/APR/VMCR 世界切换与 CPU 接口 trap（hyp/vgic-v3-sr.c）；maintenance IRQ 只是退出触发器，状态在退出时 fold。注入两通道：①`kvm_vgic_inject_irq`(vgic.c:458，owner/电平沿校验)→ AP list → `KVM_REQ_IRQ_PENDING`+kick → 进 guest 前装 LR；②GICv4 直投（VFIO irq_bypass producer + KVM irqfd consumer → `kvm_vgic_v4_set_forwarding` → `its_map_vlpi`，默认关闭）。**最大 guest 可控面不是 MMIO，而是 guest RAM 里的 ITS/LPI 表**：KVM 经 memslot HVA 读写，部分路径只查可见性不查只读属性【F】vgic-its.c:1107-1191。

**设备与 DMA**【F】MMIO：S2 缺页 → `io_mem_abort`(mmio.c:169) → `kvm_io_bus_write/read`（内核内 vGIC/ITS 设备优先）→ 未命中 `KVM_EXIT_MMIO` 回 QEMU → 下次 KVM_RUN 时 `kvm_handle_mmio_return`（**KVM 信任 QEMU 填回的数据**，len 取 ESR）。vhost：`vhost_task` 内核线程 `CLONE_VM` 共享 QEMU mm，用**自己的** iotlb/umem 做 GPA→HVA，与 KVM 仅经 eventfd 耦合。VFIO 直通：arm64 上 `kvm_arch_start_assignment` 是 **no-op**【F】（`__KVM_HAVE_ARCH_ASSIGNED_DEVICE` 仅 x86 有）；设备 DMA 翻译完全在 SMMU 域（VFIO type1 pin FOLL_LONGTERM，先 unmap IOMMU 后 unpin）；**KVM S2 与 SMMU TLB 是独立失效域，内核内无通知链路**【F】。

### 2.3 安全资产清单

| 资产 | 拥有者 | 保护机制 | 失陷影响 |
|---|---|---|---|
| Guest RAM 内容 | VM | Stage-2 隔离（VMID+页表）、memslot 边界 | 跨 VM 机密性/完整性破坏 |
| Stage-2 页表/VMID/VTTBR | KVM（EL1/EL2 共管） | mmu_lock、BBM 协议、VMID 分配器 | 任意 guest 可映射任意 host 页 → 逃逸 |
| `vcpu->mode/requests` | KVM | 无锁协议（smp_mb/cmpxchg） | 失效迟到/永久不唤醒 → 隔离失效/DoS |
| vgic_irq/AP list/LR | KVM | irq_lock/ap_list_lock/lpi_list_lock | 中断伪造/丢失/跨 vCPU 投递 |
| ITS/LPI 表（guest RAM 内） | guest 编程、KVM 读写 | memslot 可见性检查、copy helper | 表篡改 → 中断注入目标被 guest 劫持 |
| kvm_io_bus/ioeventfd 路由 | VMM 配置 | 注册校验（地址/长度/flags） | guest MMIO 重定向/写放大 |
| SMMU 页表/VFIO pin | VFIO/IOMMU 驱动 | iommufd/VFIO 校验、unmap-先于-unpin | 设备 DMA 读写任意 host 内存 |
| vhost iotlb/umem | vhost/QEMU | 描述符校验、iotlb 区间校验 | 经共享 mm 的宿主内存读写 |
| Host 内核内存 | host | EL1/EL2 隔离、S2 不映射 host 页 | 全部沦陷 |

### 2.4 威胁参与者

1. **guest 内攻击者**（租户，任意 guest 内核权限）：主要威胁源，攻击面为陷出接口、guest RAM 中的表、vring；
2. **被攻破的 QEMU 进程**：拥有 memslot/ioeventfd/routing 配置权与 VFIO fd，可放大为任意 VM 控制；
3. **恶意 host 进程**（fd 传递/共享 mm 场景）：经 irqfd eventfd、VFIO fd 伪造注入或设备绑定；
4. **恶意设备**（DMA/MSI 源，不受信任的硬件所有者）：受 SMMU 与 GICv4 绑定约束；
5. **并发时序**（非恶意）：协议缺陷等价于攻击者。

### 2.5 关键事实与假设

- guest RAM 是 QEMU 进程地址空间页（`kvm->mm=current->mm`+mmgrab）【F】；内核允许 anon/file/hugetlbfs/VM_PFNMAP 多种 backing【F】；
- QEMU 每 vCPU 一线程、仅在 ioctl 外访问 kvm_run 是 ABI 假设【A】；
- PVM 模式 guest kernel 跑在物理 EL0、无 stage-2、靠 shadow S1（厂商特有高风险面）【F/V】；
- 本树 `.config` 仅 IPIV 等少数厂商项开启；virtCCA/CCA/vTLBID 源码常驻但关闭。

---

## 3. 数据流图（DFD）

```mermaid
flowchart TD
    subgraph EXT[外部实体]
        Guest[Guest OS / vCPU<br/>EL1+EL0]
        QEMU[QEMU 进程<br/>host EL0]
        Dev[物理设备<br/>PCIe/DMA/MSI]
    end

    subgraph KERNEL[Host 内核 EL1]
        KVM[KVM 公共层<br/>ioctl/memslot/io bus/irqfd/ioeventfd/mmu_notifier]
        KVMARM[KVM/arm64 EL1<br/>run loop/handle_exit/vGIC/ITS/timer/S2 fault]
        VHOST[vhost 内核线程<br/>共享 QEMU mm]
        VFIO[VFIO/IOMMU/SMMU 驱动]
        MM[Host MM<br/>回收/迁移/THP split]
    end

    subgraph HYP[信任边界 EL1↔EL2]
        EL2[EL2 hyp<br/>world switch/TLBI/pgtable walker/vgic-sr]
    end

    subgraph HW[信任边界 软件↔硬件]
        MMU[MMU/TLB<br/>+Stage-2 walker]
        GIC[GIC/ITS/timer]
        SMMU[SMMU]
    end

    subgraph STORE[数据存储]
        SLOTS[(memslots<br/>GPA↔HVA)]
        S2[(Stage-2 页表/VMID)]
        VCPU[(vcpu->mode/requests/arch)]
        VGIC[(vgic_irq/AP list/<br/>ITS+LPI 表∈guest RAM)]
        RAM[(Guest RAM<br/>QEMU 地址空间)]
    end

    Guest -->|"① S2 fault/MMIO/HVC/SMC/WFx 硬件陷出"| EL2
    EL2 -->|"未处理退出(ESR/FAR)"| KVMARM
    KVMARM -->|"② KVM_EXIT_MMIO/NISV/HYPERCALL/SYSTEM_EVENT"| QEMU
    QEMU -->|"③ KVM_RUN/SET_USER_MEMORY_REGION/ioeventfd/irqfd/SIGNAL_MSI"| KVM
    KVM -->|"④ TLBI/缺页/请求位/kick"| KVMARM
    KVMARM -->|"⑤ kvm_call_hyp: __kvm_tlb_flush_vmid/__kvm_vcpu_run"| EL2
    EL2 --> MMU
    MMU --> S2
    MMU -->|"guest 访存翻译"| RAM
    KVMARM --> SLOTS
    KVMARM --> VCPU
    KVMARM --> VGIC
    MM -->|"⑥ mmu_notifier: unmap gfn/TLBI/change_pte"| KVM
    KVMARM -->|"⑦ vgic_queue_irq/LR 装载/EOI fold"| GIC
    GIC -->|"host IRQ/doorbell/maintenance IRQ"| KVMARM
    Dev -->|"⑧ DMA(IOVA)"| SMMU
    SMMU -->|"翻译后访存"| RAM
    Dev -->|"⑨ MSI"| GIC
    QEMU -->|"⑩ VFIO_IOMMU_MAP_DMA(IOVA→pin)"| VFIO
    VFIO --> SMMU
    QEMU -->|"⑪ VHOST_SET_MEM_TABLE/IOTLB 消息"| VHOST
    VHOST -->|"uaccess 读写 vring"| RAM
    KVMARM -.->|"⑫ ioeventfd/irqfd eventfd 信号"| VHOST
    VHOST -.->|"call eventfd"| QEMU
```

### 3.1 数据流清单

| # | 源→目标 | 数据类型 | 接口 | guest 可控? | 校验 | 跨边界 |
|---|---|---|---|---|---|---|
| ① | Guest→EL2 | ESR/FAR/HPFAR/访问类型 | 硬件陷出 | 部分（指令/IPA 触发，长度由 SAS 限 1/2/4/8） | FSC 白名单、IPA 上界、memslot 查找 | Guest↔Host |
| ② | KVM→QEMU | MMIO 地址/len/data、NISV ESR、hypercall 参数、PSCI 事件 | kvm_run 共享页 | 是（地址/数据/功能号） | KVM 侧有限校验，QEMU 需重验 | 内核↔用户 |
| ③ | QEMU→KVM | 内存区域/ioeventfd 路由/GSI 路由/MSI 数据 | ioctl | VMM 可控 | 对齐/溢出/重叠/flags/长度 | 用户↔内核 |
| ④ | 公共层→arm64 | 请求位、kick、TLB flush 请求 | requests 位图+IPI | 否（host 内部） | 屏障协议 | 无 |
| ⑤ | EL1→EL2 | TLBI 命令、vCPU 运行 | kvm_call_hyp（VHE 直调/nVHE HVC） | 否 | — | EL1↔EL2 |
| ⑥ | Host MM→KVM | 回收/迁移范围、新 PTE | mmu_notifier | 否（host 内部） | seq 计数器协议 | MM↔KVM |
| ⑦ | KVM→GIC | LR 内容、VMCR、vPE resident | 硬件寄存器 | 间接（guest 影响 IRQ 状态） | vgic 状态机 | EL2↔硬件 |
| ⑧ | 设备→SMMU→RAM | DMA 读写 | IOVA 翻译 | 设备所有者（不可信） | SMMU 页表+VFIO pin 边界 | 设备↔内存 |
| ⑨ | 设备→GIC→KVM | MSI/LPI | ITS 门铃+直投 | 设备所有者 | vLPI 映射 | 设备↔中断 |
| ⑩ | QEMU→VFIO | IOVA 映射/pin | ioctl | VMM | 对齐/回绕/重叠/DMA owner claim | 用户↔内核 |
| ⑪ | QEMU→vhost | 内存表/IOTLB 区间 | char dev ioctl | VMM 配置、guest 触发 | umem_access_ok/区间校验 | 用户↔内核 |
| ⑫ | KVM→vhost | kick/call | eventfd | guest 触发（kick） | eventfd 机制 | 进程间 |

**两点关键说明**：vhost 与 KVM 无直接内核 API（仅 eventfd 耦合，vhost 用自己的 iotlb 做翻译）；arm64 上"远程 TLB 失效"是 EL2 的 inner-shareable TLBI 广播，不是 request 路径——DFD 中④⑤如实反映。

---

## 4. 信任边界分析

| 边界 ID | 涉及组件 | 信任关系 | 跨越边界的数据 | 必需的安全控制 |
|---|---|---|---|---|
| TB1 | Guest EL1/EL0 ↔ EL2 hyp | **guest 不可信** ↔ hyp 可信 | 陷出（ESR/FAR/HPFAR）、指令/访存、HVC/SMC 参数 | trap 配置（HCR_EL2/CPTR）、ESR EC 分派白名单、S2 翻译隔离、`fixup_guest_exit` 过滤 |
| TB2 | EL1 KVM ↔ EL2 hyp | kernel 半可信 ↔ hyp 更高信任 | TLBI 命令、vCPU 上下文、hyp 调用参数 | HVC/SMCCC 接口封闭、hyp 代码最小化、`kvm_call_hyp` 入口 |
| TB3 | QEMU（host EL0）↔ KVM | QEMU 可信（VMM 操作者），**按"可能被攻破"对待** | ioctl 参数（memslot/路由/设备 fd）、kvm_run 回填数据 | `kvm->mm==current->mm`、`vcpu->mutex`、参数校验、`KVM_MEMSLOT_INVALID` 协议、VMM 侧重验 |
| TB4 | VM A ↔ VM B | 互不信任 | 无直接流（经共享硬件/内核） | S2+VMID 隔离、per-VM 数据结构、VMID 回卷全刷、TLBI 覆盖完整性 |
| TB5 | vCPU A ↔ vCPU B（同 VM） | guest 内部信任域 | PSCI CPU_ON 的 reset PC/r0、SGI | `mp_state_lock` 保一致性；**语义安全由 guest 自负**（设计决定） |
| TB6 | Guest RAM（QEMU mm）↔ host 内核 | 半可信：guest 可写其 RAM，内核据此解析 | ITS/LPI 表、vring、pending 表 | 可见性检查（`kvm_is_visible_gfn`）、copy helper 失败安全、vhost iotlb/desc 校验 |
| TB7 | 设备 DMA ↔ 内存 | **设备不可信** | DMA 读写、MSI | SMMU STE/CD/页表、VFIO MAP 校验+pin、unmap 先于 unpin、GICv4 vLPI 绑定 |
| TB8 | Host MM ↔ KVM | 双方可信，并发敏感 | 回收/迁移范围、新 PTE | `mn_active_invalidate_count`、`mmu_invalidate_seq` 协议、mmu_lock 写锁 |
| TB9 | 厂商扩展（PVM/virtCCA/RME）↔ 标准路径 | 未审计 | shadow S1 walk、指令解码、设备委派 | 需专项建模（PVM 注释自认"不恢复完整特权隔离" pvm.c:68-74） |

**"能否被绕过"关键点**：TB1 绕过着=PVM 模式（无 S2，靠 shadow S1）；TB3 绕过条件=同进程内 fd 传递（`mm` 检查可被同 mm 线程满足）；TB6 的 KVM 侧解析器健壮性即边界强度；TB7 依赖 pin 与 unmap 顺序。

---

## 5. STRIDE 分析

### 5.1 per-element 检查清单

外部实体：S ✓（伪造注入源 S1）；进程：S/T/R/I/D/E 全覆盖；数据存储：T/I/D（TLB 不完整 I1、ITS 表篡改 T1、LPI 无界 D3）；数据流：T/I/D（vring 篡改 T2、MMIO 回填信任 I3、TLBI 放大 D2）。共识别 **20 项威胁**。

### 5.2 威胁清单

| ID | 元素 | 类别 | 威胁描述与攻击场景 | 前置条件 | 现有控制 |
|---|---|---|---|---|---|
| S1 | 数据流⑦⑨ 中断注入 | S | 伪造注入源：任何持有 irqfd eventfd 的 host 进程可向 guest 注入中断/信号任意 eventfd——注入者身份仅由 fd 权限约束 | 获得 eventfd fd（进程 fork/SCM_RIGHTS/被攻破的 QEMU 线程） | fd 权限模型、routing 由 VMM 配置、`vgic_valid_spi` 校验 |
| T1 | 存储：ITS/LPI 表（guest RAM） | T | guest 篡改自己 RAM 中的 DTE/CTE/ITT/命令队列/pending 表，KVM 解析这些表决定中断路由；构造畸形表可改变注入目标/触发回写 | guest 正常执行（无需逃逸） | `vgic_its_check_id/event_id`、target<online_vcpus、physical ID<2^16、可见 GFN 检查（**无只读检查**，vgic-its.c:1107-1191） |
| T2 | 数据流⑪ vhost vring | T | guest 构造 vring 描述符使 `translate_desc` 的 `addr+len-1` 回绕，绕过区间校验使 worker uaccess 越界 | 运行 vhost-net/vsock 的 VM | 描述符索引/嵌套/对齐校验（vhost.c:2662-2780）；**回绕无显式检查**（vhost.c:2507） |
| T3 | 数据流③ coalesced/ioeventfd 配置 | T | VMM 误配（或利用缺校验）注册负/超大 coalesced zone：`__u32 size`→`int len` 无上界校验（coalesced_mmio.c:156-158），可能破坏 io bus 区间匹配 | VMM 调用 ioctl 的权限 | 安装路径 flags/对齐校验；size 上界**缺失** |
| T4 | 进程 PSCI | T | guest 经 CPU_ON 覆写另一 vCPU 的 reset PC/r0/be——VM 内篡改（设计允许），仅一致性受 `mp_state_lock` 保护 | guest 任意内核权限 | mp_state_lock；语义为 guest 内部事务 |
| T5 | 进程 S2 walker | T | 并发（shared walker + BBM + RCU 延迟释放）若协议有误，可致页表结构损坏/释放后使用 | 复杂并发时序 | BBM LOCKED PTE、cmpxchg、RCU free、mmu_lock；**无形式化证明** |
| R1 | 进程 KVM 公共层 | R | memslot 变更、设备 attach、中断注入等安全敏感操作无内核审计日志，多租户管理面不可追溯 | 需要事后取证 | 无（kernel 侧）；VMM 侧日志 |
| I1 | 存储：TLB/S2 | I | **核心不变量**：TLB 失效不完整 → 残留 S2 条目 → 本 VM 的 vCPU 用陈旧映射访问已回收/重分配的 host 页（可含他 VM 数据）→ 跨 VM 泄露 | 任一 unmap 路径漏刷 TLB（BBM/defer/迁移/回卷） | BBM 协议、`vmalls12e1is` 广播、`last_vcpu_ran` 本地刷、VMID 回卷全刷；arm64 无 request 兜底（**单点**） |
| I2 | 存储：FP/SVE 状态 | I | FP 寄存器跨上下文泄露（guest A 的 FP 数据残留在 guest B 上下文） | `fp_owner` 状态机错误/竞态 | `fp_owner` 三态机（kvm_host.h:555-568）、fpsimd.c 切换 |
| I3 | 数据流② MMIO 回填 | I | KVM 信任 QEMU 回填的 `run->mmio.data`（不校验 len/is_write 一致性）——攻破 QEMU 者可向 guest 注入任意读回值（但 QEMU 本就掌控该 VM） | QEMU 被攻破 | VMM 信任模型；数据仅影响本 VM |
| I4 | 进程 sysreg 模拟 | I | `sys_reg_descs` 表项/trap 配置错误 → guest 读/写不应暴露的宿主可见状态 | 表项缺陷 | 未知编码→UNDEF（sys_regs.c:4055-4062）；表驱动；**未全表审计** |
| I5 | 进程 vhost worker | I | vhost worker `CLONE_VM` 共享 QEMU mm，guest 数据驱动的高权限 worker 若 uaccess 越界可读写 QEMU 进程任意内存（guest RAM+QEMU 自身状态） | vhost 使用 + 描述符/iotlb 校验缺陷 | iotlb/umem 区间校验、access_ok；与 T2 同源 |
| I6 | 存储：GICv4 | I | `pending_last` 无锁读（vgic.c:1145）→ 门铃/注入竞态致中断状态误报（一致性/泄露面） | GICv4 直投启用（默认关） | 默认关闭；启用后依赖 ITS 驱动协议 |
| D1 | 数据流：ITS 命令 | D | guest 写 CWRITER 制造任意量命令流，处理无节流、错误静默忽略（vgic-its.c:1796-1812）→ host CPU/内存消耗 | guest 任意执行 | 无节流；每命令经 guest RAM 读（慢路径放大） |
| D2 | 数据流④ TLBI | D | guest 内存搅动（THP split/缺页/migration）→ mmu_notifier → `vmalls12e1is` **全机广播**串行等待 → 跨租户 host 级 DoS 放大 | 多 VM 共存 + 内存压力 | 无（基线设计；direct-tlbi 系列的动机） |
| D3 | 存储：LPI 列表 | D | ITS MAPI 高频创建 LPI（physical ID<2^16）→ `vgic_add_lpi` 无界内存增长 | guest 任意执行 | 2^16 上界 + pending 表 GPA 可见性 |
| D4 | 存储：requests | D | 若某路径置了无消费者请求位（如 arm64 的 `KVM_REQ_TLB_FLUSH`），vCPU 永久退出循环——**当前不可达，回归风险** | 未来代码改动 | 当前 arm64 无 TLB request 生产点 |
| E1 | 进程 S2 map | E | guest 诱导 S2 映射越过 memslot 边界（映射非本 VM 页）→ 逃逸 | 缺页路径校验缺陷/memslot 竞态 | 分层校验（IPA 上界、memslot 查找、INVALID 协议、SRCU+seq）；**设计上已封，是最高价值不变量** |
| E2 | 进程 VFIO bridge | E | 同进程（mm 相同）内任意 VFIO fd 可 `KVM_DEV_VFIO_FILE_ADD` 挂到 VM——KVM 不校验 fd 所有权链 | 同 mm 线程持有他租户 VFIO fd | 同 mm 检查、group 单次打开、DMA owner claim、no-IOMMU 需 CAP_SYS_RAWIO |
| E3 | 进程 SMCCC 厂商扩展 | E | guest 调用 HISI IPIV/PVTIMER/TIMER_EARLY_INJECT 等厂商功能号，参数直接进入 host 处理（hypercalls.c:450-491）——校验面未审计 | 对应 config 开启（本 .config 仅 IPIV 开） | SMCCC filter/firmware bitmap；厂商 handler 各自校验 |
| E4 | 进程 PVM（厂商） | E | guest kernel 运行在物理 EL0，其指令流/页表描述符直接进入 KVM 解析器（`kvm_pvm_read_guest_insn`、shadow S1 walk，mmu.c:2142-2174）——解析器缺陷=host 提权；PVM 注释自认无完整特权隔离（pvm.c:68-74） | PVM 模式启用 | shadow S1 权限投影、walk 校验；**未逐条审计** |
| E5 | 数据流③ ioeventfd | E | guest MMIO 写命中 ioeventfd → eventfd → 触发 VMM 侧任意动作；若 VMM 把敏感动作绑到 ioeventfd，guest 获得写放大能力 | VMM 配置策略 | datamatch/长度/地址精确匹配；安全策略在 VMM |

### 5.3 代表性攻击场景

**场景 A（T1）**：guest 驱动写 ITS 命令队列 + DTE/ITT 表 → `vgic_its_process_commands` 读表时仅验证 ID 范围与 GFN 可见性 → 构造 ITTE 指向任意 collection → `MOVI` 把 LPI 目标改到任意 vCPU → 该 VM 内中断投递被 guest 劫持（预期语义内）；升级路径：表内容诱导 KVM 在 `kvm_write_guest_lock` 回写时命中只读 memslot → 写失败静默 → 状态分裂（pending_latch 与表不一致）→ 后续 fold/EOI 逻辑异常。**影响限于本 VM**，除非解析器内存缺陷（→E 类）。

**场景 B（D2）**：租户 VM 触发内存回收/THP split → host MM 调 `kvm_mmu_notifier_invalidate_range_start`（kvm_main.c:818）→ arm64 `kvm_arch_flush_remote_tlbs`（mmu.c:174）→ `vmalls12e1is` 在 inner-shareable 域广播并等待完成 → 128 核机上每次 memslot/dirty-log/回收操作全机同步抖动；多租户放大 → host 级可用性。**证据链完整，暴露面确认**（这正是 direct-tlbi 立项动机）。

**场景 C（E4）**：PVM 模式下 guest EL0 执行任意指令，未识别的 EC 走 `kvm_handle_unknown` 读 guest 指令流逐条解码模拟（TLBI/AT/DC/sysreg）→ 解码器对非法编码/寄存器索引的处理若无边界 → EL1 host 上下文越界。**本构建 PVM 代码常驻但需 mode=pvm 启用；未审计**。

---

## 6. 威胁验证

### 6.1 验证状态（逐项追踪实现后判定）

| ID | 验证状态 | 判定依据 |
|---|---|---|
| I1 | **Mitigated（设计级）** | BBM+广播 TLBI 协议完整（pgtable.c:888-925、tlb.c:204-226、vmid.c 回卷全刷）；残余风险=任何新增失效路径（如定向冲刷优化）必须保持覆盖 |
| E1 | **Mitigated（设计级）** | memslot 协议四层校验全部就位（kvm_main.c:2162-2201、mmu.c:2526-2547、SRCU+INVALID+seq）；未发现绕过路径 |
| I2 | **Mitigated** | fp_owner 三态机 + fpsimd.c 完整切换路径 |
| D4 | **Mitigated（当前）** | arm64 无 TLB request 生产/消费点；列为回归护栏 |
| T4 | **Not Applicable（威胁级别）** | guest 内部事务，边界清晰（mp_state_lock 只管一致性） |
| D2 | **Validated（暴露面）** | 广播路径与触发链全部有 file:line 证据；可利用性=内存压力场景，无缓解 |
| D1 | **Validated（暴露面）** | vgic-its.c:1796-1812 无节流+错误忽略为事实；未做性能实测 |
| T1 | **Mitigated（VM 内围栏）/ Under Investigation（解析器健壮性）** | ID/GFN 检查存在；只读属性不检查是事实，影响限于本 VM；解析器逐命令审计未做 |
| T2/I5 | **Under Investigation** | vhost.c:2507 回绕疑点明确，未构造 POC |
| T3 | **Under Investigation** | coalesced_mmio.c:156-158 类型截断是事实，io bus 匹配后果未实测 |
| T5 | **Under Investigation** | 协议设计健全（BBM/cmpxchg/RCU），无形式化证明/KCSAN 证据 |
| I4 | **Under Investigation** | sys_reg 表约百项未全表核对 trap/权限 |
| I6 | **Under Investigation** | pending_last 无锁读（vgic.c:1145）确认；竞态影响未评估 |
| E2 | **Mitigated（信任假设内）/ Under Investigation（多租户部署）** | 同 mm+group 单开+owner claim 是事实；fd 传递场景依赖部署模型 |
| E3 | **Under Investigation** | 本构建仅 IPIV 开启；其余 config 关闭（代码常驻） |
| E4 | **Under Investigation（优先级最高待审）** | PVM 全路径未审计，自认隔离不足；需启用条件复核 |
| E5 | **Mitigated（VMM 策略域）** | 精确匹配校验到位；残余风险属 VMM 配置 |
| S1 | **Mitigated（fd 权限模型）** | 注入者身份=fd 持有者；VMM 配置 routing |
| R1 | **Identified** | 内核侧无审计日志为事实；属管理面诉求 |
| D3 | **Mitigated（有限上界）** | 2^16 上限 + propbaser 约束；增长攻击的实际内存成本未实测 |

### 6.2 现有安全控制评估总结

**预防性控制**（输入校验、锁、BBM、trap 白名单）整体健壮；**检测性控制普遍缺失**——无速率限制（ITS 命令）、无审计日志、无运行时不变量断言（如 nr_spis 32 对齐不变量、请求位消费完整性）。所有结论已区分事实/假设/推测。

---

## 7. 风险评估

| ID | 风险 | 依据 |
|---|---|---|
| E4 PVM | **High** | 厂商代码未审计 + 自认隔离不足 + 解析 guest 输入；启用面未确认 |
| E1/I1 | **Critical→残余 High** | 已 Mitigated 但为最高价值不变量，任何 TLB/映射改动（含 direct-tlbi 类优化）触碰即升危 |
| I5/T2 | **High** | vhost worker 共享 QEMU mm，guest 数据直达 |
| D2 | **Medium** | 已验证暴露面、跨租户、无缓解 |
| D1 | **Medium** | 已验证无节流 |
| E3 | **Medium** | 厂商 hypercall 面未审计 |
| T1/T3 | **Medium** | 解析器健壮性/类型截断 |
| I4 | **Medium** | sysreg 表未全审计 |
| E2 | **Medium** | 多租户部署下 fd 传递 |
| I2/T5/I6/D4 | **Low** | 已缓解/理论性 |
| S1/T4/E5/R1/D3 | **Low** | fd 模型/VMM 策略域 |

---

## 8. 缓解措施建议（按优先级）

| # | 建议 | 对应威胁 | 性质 |
|---|---|---|---|
| ⑨ | ITS 命令处理加预算/比例节流；错误命令计数告警 | D1 | 低垂果实（改代码小） |
| ⑦ | vhost iotlb 区间校验测试 + 回绕疑点修复（显式 u64 溢出检查） | T2/I5 | 低垂果实 |
| ⑪ | coalesced size 上界校验；ITS 解析器逐命令审计+只读 memslot 语义明确 | T3/T1 | 低垂果实 |
| ① | PVM 专项安全审计（指令解码/影子 walk 边界）；默认不启用/明确启用条件 | E4 | 厂商高风险面 |
| ⑧ | 定向/范围冲刷优化（direct-tlbi 系列）+ vCPU 数阈值回退广播 | D2 | 性能/可用性主线 |
| ④⑤ | TLB 失效路径运行时断言/一致性测试（脏页迁移反例、超分压测）；改动评审强制覆盖 | I1/E1 | 不变量护栏 |
| ⑩ | 厂商 SMCCC 功能号逐一核参数校验 + filter 默认收紧 | E3 | 厂商面 |
| ⑬ | sysreg 全表核对（trap 位×权限×UNDEF 兜底） | I4 | 表审计 |
| ⑭ | KVM-VFIO attach 增加 fd 来源验证（或文档化信任假设） | E2 | 多租户 |
| ⑮⑯ | KCSAN/lockdep 压测 vcpu->mode 与 shared walker；请求位消费完整性静态检查 | T5/I6/D4 | 验证 |
| ⑰ | memslot/设备 attach 审计日志 | R1 | 可选 |

---

## 9. 待解决问题

1. PVM/virtCCA/RME 路径未做逐行审计（本次范围=标准 KVM 路径，厂商分支只标注入口）
2. `vcpu->mode`/shared walker 缺形式化或 KCSAN 证据
3. vhost 回绕、coalesced 截断缺 POC 实测
4. QEMU 侧设备模型校验不在本树（外部实体，未覆盖）
5. ITS 只读 memslot 语义、guest 直接写 pending 表的架构模型假设未与 GIC 规范逐条比对

---

## 附录：验证状态与证据索引

| 威胁 | 关键证据（file:line） |
|---|---|
| I1/E1 | kvm_main.c:2162-2201（memslot 校验）、mmu.c:2526-2547（IPA 上界）、pgtable.c:888-925（BBM）、tlb.c:204-226（vmalls12e1is）、vmid.c:49-77（回卷全刷） |
| D2 | kvm_main.c:818-867（notifier start）、mmu.c:174-178（arch flush）、arm.c:1587-1642（无 request 消费） |
| D1/T1 | vgic-its.c:1796-1812（命令处理无节流）、1107-1191（可见性检查）、2034-2061（无 TRANSLATER 区域） |
| T2/I5 | vhost.c:2507（addr+len-1）、2561-2780（描述符校验）、vhost_task.c:123-131（CLONE_VM） |
| E2 | virt/kvm/vfio.c:155-163（仅 fget+is_valid）、kvm_main.c:4959（mm 检查）、kvm_host.h:1710-1727（arm64 钩子为空） |
| E4 | mmu.c:2142-2174（shadow walk）、pvm/exception.c:19（指令读取）、pvm.c:68-74（隔离注释） |
| T3 | coalesced_mmio.c:156-158（__u32→int len） |
| I6 | vgic.c:1145（pending_last 无锁读） |
| S1/E5 | eventfd.c:1027-1056（ioeventfd 校验）、328-487（irqfd）、vgic-irqfd.c:41-50（SPI 注入） |

# KVM/arm64 数据流故事集（4 流 × 4 事件）

> **目的**：为《kvm-arm64-threat-model-simplified.md》的 4 条数据流各配一个**具体事件**，把整条流当作故事从头讲到尾——每个故事含场景设定、分幕调用链、状态变化、时间线表、落点威胁。
> **基准**：`ls64-kvm` @ `55df8fdbbfca`，VHE，GICv3（软件模拟 vGIC；故事 3/4 涉及 ITS）。
> **标注**：【★】写存储/硬件寄存器；【安全点】防护位置；【负向事实】本树验证过的"不存在/不生效"。

| 流 | 事件 | 一句话 |
|---|---|---|
| ① 陷出/重入流 | vCPU0 用 PSCI CPU_ON 拉起 vCPU1 | 一次 trap 如何变成"另一个 vCPU 的重新出发" |
| ② 内存翻译流 | guest 首次 touch 新分配页 | 一次 load 如何长出 S2 页表条目 |
| ③ 中断流 | guest 设备驱动发一个 MSI | 一次门铃写如何变成 guest 收到 LPI |
| ④ 设备直通流 | 直通网卡收包 DMA + MSI | 设备事务如何不经 CPU 到达 guest |

---

## 故事 1（流 ①）：vCPU0 用 PSCI CPU_ON 拉起 vCPU1

**场景**：2 vCPU 的 VM。vCPU1 此前执行 PSCI_CPU_OFF 后处于 STOPPED 状态（`mp_state`），其 KVM 线程阻塞在 `kvm_vcpu_sleep()`。现在 vCPU0 上的 guest 内核决定再次调度 vCPU1。

**幕 1——trap 与分发**（guest EL1 → hyp → KVM 循环）

```
vCPU0 执行 HVC #0（PSCI_CPU_ON）
 → 硬件 trap → hyp：fixup_guest_exit 不处理 PSCI 主体 → 返回 TRAP 退出码
 → 主循环 → handle_exit                    handle_exit.c:372
     └─ arm_exit_handlers[HVC64] → handle_hvc   handle_exit.c:37
          └─ kvm_smccc_call_handler             hypercalls.c:277
               └─ kvm_psci_call                 psci.c:469
```

**幕 2——改写目标 vCPU 的"出发配置"**（KVM 循环 → vCPU 状态）

```
kvm_psci_call → CPU_ON 分支
 ├─ 校验 affinity 与目标 vCPU 状态（mp_state_lock）
 ├─ 写 vCPU1 的 reset_state.pc/r0/be            ★写 vCPU 状态（guest 提供的 PC 值！）
 ├─ mp_state: STOPPED → RUNNABLE
 ├─ kvm_make_request(KVM_REQ_VCPU_RESET, vCPU1) ★写 requests 位图
 └─ 唤醒 vCPU1（wake_up，解除 kvm_vcpu_sleep 阻塞）
```

**幕 3——vCPU1 醒来消费请求**（KVM 循环 → vCPU 状态）

```
vCPU1 线程被调度回来 → kvm_arch_vcpu_ioctl_run 主循环
 ├─ check_vcpu_requests                        arm.c:1135
 │    ├─ KVM_REQ_SLEEP：mp_state 已 RUNNABLE → 不再睡眠
 │    └─ KVM_REQ_VCPU_RESET → kvm_reset_vcpu：把 reset_state 应用进 vcpu 上下文
 │         （PC = reset_state.pc，x0 = r0）
 └─ 继续主循环 → vcpu run 重入 guest
```

**幕 4——重入**：hyp 世界切换（`__kvm_vcpu_run_vhe`）→ eret → vCPU1 从 reset PC 开始执行，如同刚从处理器上电。

**时间线**：

| 幕 | 执行位置 | 关键帧 | 状态变化 |
|---|---|---|---|
| 1 | hyp → 循环 | handle_hvc → kvm_smccc_call_handler | 无 |
| 2 | 循环（PSCI） | reset_state.pc/r0 + RUNNABLE + VCPU_RESET | vCPU1 状态被"遥控" |
| 3 | 循环（vCPU1 自己） | check_vcpu_requests → kvm_reset_vcpu | requests 清位、上下文应用 |
| 4 | hyp → guest | __kvm_vcpu_run_vhe | CPU 交给 vCPU1 |

**落点威胁**：**T4**（PSCI 跨 vCPU 状态覆写——guest 内部语义，`mp_state_lock` 只保一致性）；**D4**（请求位协议——SLEEP/VCPU_RESET 消费顺序）。

---

## 故事 2（流 ②）：guest 首次 touch 新分配页

**场景**：guest 进程 malloc 4K 后第一次 load。此前该 IPA 在 S2 页表中无条目。

**幕 1——硬件 walker 走到死胡同**（guestOS → S2 页表，硬件）

```
guest 执行 ldr x0, [addr]
 → 硬件 S2 walker：按 VTTBR 找到页表，逐级走到底 → 叶子 invalid
 → 产生 DABT（FSC_FAULT）→ ESR/FAR/HPFAR 自动落盘 → trap 到 EL2
```

**幕 2——识别"这是 RAM 缺页"**（hyp → KVM 循环）

```
fixup_guest_exit 不处理 → TRAP 退出码 → handle_exit
 └─ arm_exit_handlers[DABT_LOW] → kvm_handle_guest_abort   mmu.c:1766
     ├─ FSC 白名单 ✓、IPA 上界 ✓【安全点 E1】
     ├─ SRCU 下 gfn_to_memslot：命中 → 是 RAM（不是 MMIO）
     └─ user_mem_abort                                     mmu.c:1472
```

**幕 3——拿页**（KVM 循环 ⇄ host 页表，锁外）

```
mmap_read_lock + vma_lookup → 匿名页
采样 mmu_seq【安全点 I1 契约】
__gfn_to_pfn_memslot → hva_to_pfn（GUP）    kvm_main.c:2833/2782
 → 拿到 PFN（QEMU 进程的宿主页）
```

**幕 4——写页表**（KVM 循环 → S2 页表，读锁内）

```
read_lock(mmu_lock) → mmu_invalidate_retry（seq 未变 → GUP 结果有效）
prot 构建（R+W）→ kvm_pgtable_stage2_map      hyp/pgtable.c:1040
 └─ 叶子层是空的：memcache 分配子表 → kvm_init_table_pte ★写 S2
     └─ stage2_make_pte（smp_store_release）  ★写 S2（无需 break，无 TLBI）
read_unlock → kvm_release_pfn_clean（放掉 GUP 引用）
```

**幕 5——重入命中**：重入 guest → 硬件 walker 命中新 PTE → 翻译进 TLB → load 完成。**此后 guest 再访问该页不再陷出**——直到这条翻译被 TLBI 失效或页被回收。

**时间线**：

| 幕 | 执行位置 | 关键帧 | 状态变化 |
|---|---|---|---|
| 1 | 硬件 | S2 walker | 无（产生 abort） |
| 2 | 循环 | kvm_handle_guest_abort | 识别 RAM |
| 3 | 循环（锁外） | hva_to_pfn（GUP） | 拿到 PFN |
| 4 | 循环（读锁） | stage2_map → make_pte | ★S2 页表长出新条目 |
| 5 | 硬件 | walker 命中 | TLB 缓存翻译 |

**落点威胁**：**E1**（memslot 边界 = 映射边界）；**I1**（seq 检查点 + BBM + TLBI 覆盖）；**D2**（变体：旧叶子 break 时触发广播 TLBI）。

---

## 故事 3（流 ③）：guest 设备驱动发一个 MSI（GICv3 + ITS）

**场景**：guest 内的 ITS 驱动已为 virtio 设备分配 LPI（INTID 8192+n），并把门铃地址写进设备 MSI 配置。现在 guest 设备驱动写门铃，表示"设备产生了一个 MSI"。

**幕 1——门铃写**（guestOS → 门铃 GPA）

```
guest 设备驱动：write(doorbell_gpa, 0)   // doorbell = GITS_TRANSLATER + devid*stride
```

**幕 2——关键设计点：这一写不进入 KVM 的 vITS MMIO 模拟**【负向事实】

```
门铃 GPA 落在 vITS MMIO 区间（base + 0x10040）
 → S2 缺页识别为 MMIO → io_mem_abort → kvm_io_bus 命中 ITS iodev
 → vgic_mmio 分派 → vgic_get_mmio_region 查 its_registers[]
 → 表中无 GITS_TRANSLATER 描述（vgic-its.c:2034-2061）→ 未命中 → 写被静默丢弃
真实路径：门铃 GPA 由 QEMU 侧注册（ioeventfd/设备模型），
 guest 写 → eventfd 信号或 KVM_EXIT_MMIO → QEMU → KVM_SIGNAL_MSI（或 irqfd MSI 路由）
```

> 说明：KVM 的 vITS 模拟**只吃命令队列**（CBASER/CWRITER），不吃门铃；门铃地址在 KVM 侧的用途是**host 侧注入的翻译缓存键**（vgic-its.c:746/787：`its->vgic_its_base + GITS_TRANSLATER`）。这条路径设计在 agent 侦察中被标记为"待运行验证"，若你的部署里 guest 直接写门铃有不同行为，以此处的运行结果为准。

**幕 3——host 侧反查 ITS**（KVM 公共层 → vGIC/ITS 模拟）

```
QEMU 调 KVM_SIGNAL_MSI（或 irqfd MSI routing 触发 kvm_set_msi）
 └─ vgic_its_inject_msi
     ├─ 用 MSI 地址在 KVM MMIO bus 反查 ITS iodev（校验 IODEV_ITS）
     ├─ 门铃地址 = 翻译缓存键 → cache 命中/未命中
     └─ vgic_its_trigger_msi                 vgic-its.c:930
```

**幕 4——解析 LPI**（vGIC/ITS 模拟 ⇄ guest 内存表）

```
vgic_its_trigger_msi → vgic_its_resolve_lpi  vgic-its.c:867
 ├─ cache 未命中 → its_lock 下读 guest RAM 表：
 │    DTE（devid）→ ITT → ITE（eventid）→ collection → target vCPU
 │    （kvm_read_guest 经 memslot HVA【T1 落点】）
 ├─ LPI 不存在 → vgic_add_lpi 分配 struct vgic_irq
 └─ 置 pending → vgic_queue_irq_unlock
      └─ AP list 入队 + KVM_REQ_IRQ_PENDING + kick
```

**幕 5~7——与故事 1/2 同款收尾**：

```
目标 vCPU 循环 → vgic_flush_lr_state → vgic_v3_populate_lr（vINTID=8192+n）
 → __vgic_v3_restore_state 写 ICH_LR  ★硬件
 → guest 读 ICC_IAR1_EL1 得到 LPI → 处理 → EOI（LPI 用 ICC_DIR，EOImode=1）
 → 退出时 kvm_vgic_sync_hwstate → fold → 软件状态同步
```

**时间线**：

| 幕 | 执行位置 | 关键帧 | 状态变化 |
|---|---|---|---|
| 1 | guest | 门铃写 | 无（不 trap 进 KVM ITS） |
| 2 | QEMU 中转 | eventfd/MMIO exit → KVM_SIGNAL_MSI | 无 |
| 3 | vGIC/ITS | vgic_its_inject_msi（cache 键=门铃） | cache 命中/未命中 |
| 4 | vGIC/ITS ⇄ 表 | resolve_lpi 读 DTE/ITT | pending、AP list |
| 5-7 | 循环 → hyp → guest | LR 装载 → IAR/EOI → fold | 硬件⇄软件同步 |

**落点威胁**：**T1/D1**（表解析与命令无节流）、**S1**（注入源身份=fd）、**I6**（GICv4 才有，本事件无）。

---

## 故事 4（流 ④）：直通网卡收包 → DMA 到 guest 内存 → MSI 通知

**场景**：网卡已直通（QEMU 做过 `KVM_DEV_VFIO_FILE_ADD` + `VFIO_IOMMU_MAP_DMA`，IOVA=GPA，页已 pin）。guest 驱动已配好收包 ring 与 MSI。

**幕 0——准备（回顾）**：

```
QEMU: KVM_DEV_VFIO_FILE_ADD → kvm_vfio_file_add     virt/kvm/vfio.c:148
QEMU: VFIO_IOMMU_MAP_DMA → vfio_dma_do_map          vfio_iommu_type1.c:1912
        ├─ 校验 → pin_user_pages_remote(FOLL_LONGTERM)  :583
        └─ iommu_map → arm_smmu_map_pages            arm-smmu-v3.c:3495
```

**幕 1——DMA 写**（物理设备 → IOMMU 域 → guest 内存，**纯硬件无软件栈**）

```
网卡收到包 → 发起 DMA 写事务（IOVA=guest GPA）
 → SMMU 硬件：SID 查 STE → 找到 S1/S2 配置 → 硬件 walk SMMU 页表
 → 翻译 PA → 数据写入 guest 内存（= QEMU mm 中被 pin 的页）
全程无 CPU/KVM 介入；错误才经事件队列交 arm_smmu_evtq_thread 处理
```

**幕 2——MSI 门铃**（物理设备 → 硬件 ITS → 两条注入分支）

```
网卡写 MSI 门铃 → 物理 ITS 翻译 LPI
 ├─ 分支 A【GICv4 直投，默认关】：vPE resident → VLPI 直接进 guest 的 vGIC
 │      （its_map_vlpi 绑定由 VFIO irq_bypass producer + KVM irqfd consumer 建立）
 └─ 分支 B【软件注入，默认路径】：
        host 中断 → VFIO 的 eventfd trigger → KVM irqfd → kvm_set_irq
         → vgic_its_inject_msi（同故事 3 幕 3）→ resolve LPI → 注入
```

**幕 3——guest 感知**：同故事 3 幕 5-7（LR → IAR → 收包处理 → EOI → fold）。

**时间线**：

| 幕 | 执行位置 | 关键帧 | 状态变化 |
|---|---|---|---|
| 0 | QEMU/VFIO | map + pin（准备） | IOMMU 页表 + pinned 页 |
| 1 | 硬件 | SMMU walker | guest 内存出现新数据 |
| 2 | 硬件 ITS + KVM | MSI → vLPI/irqfd 注入 | pending |
| 3 | 循环 → guest | LR → IAR/EOI | 中断被处理 |

**落点威胁**：**E2**（fd 挂载无所有权链校验）、**TB6**（pin 与 unmap 顺序——撤销时先 `arm_smmu_unmap_pages` 后 unpin，`:1625` 的 `vfio_dma_do_unmap`）；与故事 3 的差别：**MSI 源是不可信物理设备**，guest 内表现为普通中断。

---

## 四故事的共同骨架

```
事件发生 → trap/门铃/事务 → hyp 过滤或 KVM 识别（这是什么？）
 → 处理（状态机/建映射/注入）→ ★写存储或硬件 → 交还控制权
 → guest/硬件感知 → 收尾同步（fold/放引用/撤销）
```

四条流的故事差异只在"处理"一段：① 改写 vCPU 状态、② 写 S2 页表、③ 写 vGIC 状态与 LR、④ 全程硬件 + 注入复用 ③——**这正是精简模型 4 流的划分依据**。

## 相关笔记

- [kvm-arm64-threat-model-simplified.md](kvm-arm64-threat-model-simplified.md) —— 本故事集的框架（12 元素/4 流）
- [kvm-arm64-flow-callstacks.md](kvm-arm64-flow-callstacks.md) —— 18 条细流的逐帧调用栈
- [kvm-arm64-stride-threat-model.md](kvm-arm64-stride-threat-model.md) —— 完整威胁模型

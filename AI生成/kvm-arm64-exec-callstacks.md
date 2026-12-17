# KVM/arm64 处理过程调用栈串联（VHE 模式）

> **目的**：把《kvm-arm64-stride-threat-model.md》DFD 中各处理过程的代码逻辑用调用栈串起来——每条栈从入口函数到硬件动作，逐帧标注职责与安全检查点。
> **基准**：`ls64-kvm` 分支 @ `55df8fdbbfca`（= OLK-6.6 `5a6921970e86` + LS64 五连提交）。威胁建模笔记基于 `5a6921970e86`，行号与本文有小偏移（本树约 -400 行）。
> **模式**：VHE（host 内核在 EL2，`kvm_call_hyp` 为 EL2 内直接函数调用）。
> **阅读方式**：每条栈自上而下 = 调用方向；`│` 内注释为职责/安全检查点；【安全点】标注对应威胁模型中的防护位置。

---

## 0. 总览：一次 vCPU 运行的全链路

```mermaid
flowchart LR
    QEMU[QEMU] -->|KVM_RUN| IOCTL[kvm_vcpu_ioctl<br/>kvm_main.c:4231]
    IOCTL --> RUN[kvm_arch_vcpu_ioctl_run<br/>arm.c:1288 主循环]
    RUN -->|mode=IN| HYP[__kvm_vcpu_run_vhe<br/>vhe/switch.c:203]
    HYP -->|eret| GUEST[(Guest EL1/EL0)]
    GUEST -->|异常/中断| HYP
    HYP -->|未处理退出码| EXIT[handle_exit<br/>handle_exit.c:372]
    EXIT -->|ret>0 重入| RUN
    EXIT -->|ret=0 KVM_EXIT_*| QEMU
    RUN -->|缺页| MMU[user_mem_abort mmu.c:1472]
    RUN -->|MMIO| IO[io_mem_abort mmio.c:168]
    RUN -->|中断| VGIC[kvm_vgic_inject_irq vgic.c:455]
    EXIT -->|hypercall| HC[kvm_smccc_call_handler hypercalls.c:277]
```

---

## 1. KVM 公共层（virt/kvm/）

### 1.1 ioctl 总入口（QEMU → KVM 的所有请求）

```
kvm_vcpu_ioctl                        virt/kvm/kvm_main.c:4231
 ├─ 校验 vcpu->kvm->mm == current->mm（VM 归属检查）
 ├─ mutex_lock(&vcpu->mutex)（串行化同一 vCPU 的 ioctl）
 └─ KVM_RUN → kvm_arch_vcpu_ioctl_run  arch/arm64/kvm/arm.c:1288   ← 见 §2
kvm_device_ioctl                      virt/kvm/kvm_main.c:4517
 └─ 校验 dev->kvm->mm == current->mm（KVM 设备 fd 归属检查）
     └─ KVM_SET_DEVICE_ATTR(KVM_DEV_VFIO_FILE_ADD) → kvm_vfio_set_file  virt/kvm/vfio.c:282   ← 见 §6
```

### 1.2 memslot 变更（guest 内存地图的建立/删除）

```
kvm_vm_ioctl KVM_SET_USER_MEMORY_REGION(_V2)
 └─ kvm_vm_ioctl_set_memory_region   virt/kvm/kvm_main.c:2141
     └─ kvm_set_memory_region        :2129（持 kvm->slots_lock）
         └─ __kvm_set_memory_region  :2025
             ├─ 【安全点】字段校验：页对齐/access_ok/GPA+size 溢出/重叠检查
             │     （E1 S2 映射越界逃逸的第一道防线）
             ├─ arch 钩子 kvm_arch_prepare_memory_region → IPA 上界检查
             │     arch/arm64/kvm/mmu.c（-EFAULT 拒绝超界）
             └─ kvm_set_memslot      :2129 附近（持 slots_arch_lock）
                 ├─ [DELETE/MOVE] kvm_invalidate_memslot :1821
                 │    ├─ 标记 KVM_MEMSLOT_INVALID 并切换 active 集
                 │    ├─ kvm_arch_flush_shadow_memslot  mmu.c:2235
                 │    │    └─ 【安全点】先清 S2 映射 + TLB，再允许删 slot
                 │    └─ kvm_arch_guest_memory_reclaimed
                 └─ kvm_swap_active_memslots :1631
                      ├─ 等待 mn_active_invalidate_count == 0（与 mmu_notifier 互斥）
                      ├─ rcu_assign_pointer(active)
                      └─ synchronize_srcu_expedited（等旧读者退出）
     └─ kvm_commit_memory_region     :1734（更新计数、释放旧 slot）
```

### 1.3 中断注入的 fd 通道（irqfd / ioeventfd）

```
QEMU 写 eventfd
 └─ irqfd_wakeup                     virt/kvm/eventfd.c:209（SRCU 下取 routing 快照）
     ├─ 快路径 kvm_arch_set_irq_inatomic → kvm_vgic_inject_irq（irq 上下文）
     └─ 慢路径排 irqfd_inject work → kvm_set_irq → kvm_irq_map_gsi
          └─ vgic_irqfd_set_irq      arch/arm64/kvm/vgic/vgic-irqfd.c:41
               └─ kvm_vgic_inject_irq   ← 见 §3.1

guest MMIO 写命中 ioeventfd
 └─ io_mem_abort → kvm_io_bus_write
     └─ ioeventfd_write              virt/kvm/eventfd.c:808
          ├─ 地址精确匹配 + datamatch 1/2/4/8 位宽比较
          └─ eventfd_signal → 唤醒 QEMU/vhost
```

### 1.4 mmu_notifier 通道（宿主回收/迁移/THP split → KVM）

```
宿主 mm 回收/迁移/THP split
 └─ kvm_mmu_notifier_invalidate_range_start   virt/kvm/kvm_main.c:788
     ├─ mn_active_invalidate_count++（与 memslot 切换互斥）
     └─ __kvm_handle_hva_range                :596
         ├─ SRCU 下 HVA→GFN 区间换算
         ├─ kvm_mmu_invalidate_begin          :759（写锁下 in_progress++）
         ├─ kvm_mmu_unmap_gfn_range           :1916
         │    └─ kvm_unmap_gfn_range          arch/arm64/kvm/mmu.c:1916
         │         └─ __unmap_stage2_range    mmu.c:322
         │              └─ kvm_pgtable_stage2_unmap  hyp/pgtable.c:1139   ← 见 §4.3
         └─ flush_on_ret → kvm_flush_remote_tlbs  kvm_main.c:361   ← 见 §4.2
 └─ kvm_mmu_notifier_invalidate_range_end     （seq++/in_progress--/唤醒等待者）
```

---

## 2. KVM/arm64 运行循环与陷出处理

### 2.1 主循环（进/出 guest 的完整路径）

```
kvm_arch_vcpu_ioctl_run              arch/arm64/kvm/arm.c:1288
 ├─ 上次 KVM_EXIT_MMIO → kvm_handle_mmio_return   mmio.c:108（QEMU 回填值写回 guest 寄存器）
 ├─ vcpu_load                         kvm_main.c:223 → kvm_arch_vcpu_load  arm.c:741
 │    ├─ last_vcpu_ran 检查 → kvm_call_hyp(__kvm_flush_cpu_context)  ← 换 vCPU 本地刷
 │    │     vhe/tlb.c:190（vmalle1 + ic iallu）
 │    └─ kvm_vcpu_load_sysregs_vhe / FP / vgic_load / timer_load
 └─ while (ret > 0)：                             arm.c:1288 内主循环
      ├─ check_vcpu_requests         arm.c:1135
      │    ├─ 【安全点】请求位消费：SLEEP/VCPU_RESET/IRQ_PENDING/RELOAD_GICv4/…
      │    │     （D4 请求位无消费者回归护栏：arm64 无 TLB flush 位，勿加）
      │    └─ kvm_vcpu_exit_request  arm.c:1228（最后时刻请求检查）
      ├─ preempt_disable → kvm_arm_vmid_update   vmid.c:155（VMID 分配/回卷全刷）
      ├─ local_irq_disable → kvm_vgic_flush_hwstate  vgic.c:1021   ← 见 §3.1
      ├─ mode = IN_GUEST_MODE（smp_store_mb）    arm.c 主循环内
      ├─ kvm_arm_vcpu_enter_exit     arm.c:1267
      │    └─ kvm_call_hyp_ret(__kvm_vcpu_run)   ← 进入 EL2 临界区，见 §4.1
      ├─ ← 返回退出码；mode = OUTSIDE_GUEST_MODE
      ├─ kvm_vgic_sync_hwstate       vgic.c:966（fold LR）  ← 见 §3.1
      ├─ handle_exit_early           handle_exit.c:424（HDBSS 脏页缓冲 flush 等）
      └─ handle_exit                 handle_exit.c:372   ← 见 §2.2
           ├─ ret > 0 → 继续循环（重入 guest）
           └─ ret = 0 → 返回 QEMU（KVM_EXIT_*）
```

### 2.2 陷出分派（ESR_ELx_EC → handler）

```
handle_exit                          arch/arm64/kvm/handle_exit.c:372
 ├─ IRQ → 返回 1（重入）；SError → 返回 1；HYP_GONE → KVM_EXIT_FAIL_ENTRY
 └─ TRAP → handle_trap_exceptions    :347
      └─ arm_exit_handlers[EC]       :259（分派表）
           ├─ SYS64 → kvm_handle_sys_reg    sys_regs.c:3683
           │     ├─ 查 sys_reg_descs 表（【I4】未知编码→UNDEF）
           │     └─ 读/写 vcpu->arch.ctxt 或跳转厂商路径
           ├─ DABT/IABT → kvm_handle_guest_abort  mmu.c:1766
           │     ├─ FSC 白名单 + IPA 上界（【E1】）
           │     ├─ SRCU 下 gfn_to_memslot（memslot 生命周期）
           │     ├─ 无 slot/只读写 → io_mem_abort   mmio.c:168
           │     │    ├─ kvm_io_bus_write/read（内核内 vGIC/ITS 设备优先）
           │     │    └─ 未命中 → 填 run->mmio → KVM_EXIT_MMIO 回 QEMU
           │     ├─ FSC_ACCESS → handle_access_fault  mmu.c:1739（mkyoung）
           │     └─ FSC_FAULT/PERM → user_mem_abort   mmu.c:1472
           │          ├─ mmap_read_lock 下 vma_lookup + 粒度选择
           │          ├─ 【安全点】mmu_seq 采样（GUP 前）
           │          ├─ hva_to_pfn（GUP，mmu_lock 之外）  kvm_main.c:2782
           │          ├─ read_lock(mmu_lock)
           │          ├─ 【安全点】mmu_invalidate_retry（GUP 结果过期检测，I1 契约）
           │          ├─ 权限构建（R/W/X/DEVICE/DBM）
           │          └─ kvm_pgtable_stage2_map   pgtable.c:1040   ← 见 §4.3
           ├─ HVC64/32 → handle_hvc :37 → kvm_smccc_call_handler  hypercalls.c:277
           │     ├─ 【E3】SMCCC filter/firmware bitmap（含厂商 IPIV/PVTIMER 分支）
           │     └─ PSCI → kvm_psci_call   psci.c:469
           │           ├─ 【T4】CPU_ON 写目标 vCPU reset_state（mp_state_lock）
           │           └─ SYSTEM_OFF/RESET → 全 vCPU STOPPED + KVM_EXIT_SYSTEM_EVENT
           ├─ SMC → handle_smc :56（非零 imm → ~0）
           ├─ WFx → kvm_handle_wfx :115 → kvm_vcpu_wfi  arm.c:1066
           │     → kvm_vcpu_halt → kvm_vcpu_block  kvm_main.c:3567
           │          （阻塞等待：请求位/信号/timer；被 kick 唤醒）
           └─ ERET/debug/FP/SVE/PAC → :224/:167/各自 handler
```

---

## 3. vGIC/ITS 模拟（arch/arm64/kvm/vgic/）

### 3.1 中断注入与 LR 装载（host → guest）

```
kvm_vgic_inject_irq                  vgic.c:455
 ├─ 【安全点】vgic_validate_injection：owner 匹配、电平/边沿语义
 ├─ irq_lock 下更新 pending_latch/line_level
 └─ vgic_queue_irq_unlock
      ├─ ap_list_lock 下加入目标 vCPU 的 AP list
      └─ kvm_make_request(KVM_REQ_IRQ_PENDING) + kvm_vcpu_kick  kvm_main.c:275

[目标 vCPU 下一轮进入 guest 前]
kvm_vgic_flush_hwstate               vgic.c:1021
 └─ vgic_flush_lr_state              vgic.c:842
      ├─ 按 active>NMI>priority 排序 AP list
      └─ vgic_v3_populate_lr         vgic-v3.c:110
           └─ 写 ICH_LR<n>_EL2（vINTID/HW/pending/active/EOI/priority）

[退出 guest 时]
kvm_vgic_sync_hwstate               vgic.c:966
 └─ vgic_fold_lr_state：读 LR 硬件状态折回软件（active/edge pending/level resampling）
```

### 3.2 ITS 命令处理（guest 写 CWRITER → 命令队列）

```
guest MMIO 写 GITS_CWRITER
 └─ io_mem_abort → vgic 的 ITS iodev dispatch
     └─ vgic_its_process_commands    vgic-its.c:1785
          ├─ 【D1】命令循环无节流、错误静默忽略（validated 暴露面）
          └─ vgic_its_handle_command :1667
               ├─ MAPD/MAPC：check_id（ID 范围 + 目标 GPA 可见性，【T1】）
               ├─ MAPI/MAPTI：physical ID 8192..2^16 校验
               ├─ INT → vgic_its_trigger_msi   :930
               │    └─ vgic_its_resolve_lpi    :867
               │         ├─ translation cache 命中/未命中
               │         ├─ vgic_add_lpi（分配 struct vgic_irq，【D3】2^16 上界）
               │         └─ 置 pending → vgic_queue_irq_unlock
               └─ CLEAR/INV/DISCARD：写回 guest RAM 表（kvm_write_guest_lock）
                     （表读写经 memslot HVA，见 §2.2 copy helper 链）
```

---

## 4. EL2 hyp 代码（arch/arm64/kvm/hyp/）

### 4.1 世界切换（进/出 guest 临界区）

```
kvm_call_hyp_ret(__kvm_vcpu_run)     （VHE：直接函数调用）
 └─ __kvm_vcpu_run                   vhe/switch.c:259
     ├─ local_daif_mask（关中断）
     └─ __kvm_vcpu_run_vhe           :203
          ├─ 保存 host sysregs（含 PMU/debug）
          ├─ __load_stage2（写 VTCR_EL2/VTTBR_EL2/VMID）  ← 隔离的硬件锚点
          ├─ __activate_traps（HCR_EL2/CPTR 等，TB1 防线）
          ├─ 恢复 guest sysregs → __guest_enter（entry.S）→ eret 进 guest
          │    [guest 运行——hyp 不介入，硬件 S2 翻译]
          ├─ ← 陷出：__guest_exit 保存 guest 寄存器，写 vcpu->arch.fault
          ├─ fixup_guest_exit（switch.h）
          │    ├─ vGIC CPU 接口访问 → __vgic_v3_perform_cpuif_access 就地模拟 → 重入
          │    ├─ 部分 sysreg/SError 等 → 就地处理 → 重入
          │    └─ 不能处理 → 返回退出码给 EL1 主循环
          └─ __deactivate_traps / 恢复 host sysregs
```

### 4.2 TLB 失效执行

```
kvm_flush_remote_tlbs               virt/kvm/kvm_main.c:361
 └─ kvm_arch_flush_remote_tlbs      arch/arm64/kvm/mmu.c:171（返回 0，不再发 request）
     └─ kvm_call_hyp(__kvm_tlb_flush_vmid)
          └─ __kvm_tlb_flush_vmid    vhe/tlb.c:174
               ├─ __tlb_switch_to_guest：翻转 HCR_EL2.TGE（让 TLBI 作用于 guest 视图）
               └─ vmalls12e1is + dsb(ish) + isb    ← 【D2】全机广播（validated 暴露面）

范围版本：
kvm_flush_remote_tlbs_range        kvm_main.c:382
 └─ kvm_arch_flush_remote_tlbs_range  mmu.c:177 → kvm_tlb_flush_vmid_range  pgtable.c:675
     ├─ 支持 TLBIRANGE 且页数 ≤ MAX → __kvm_tlb_flush_vmid_range  vhe/tlb.c:146（ipas2e1is）
     └─ 否则回退 __kvm_tlb_flush_vmid（整 VMID）

迁移版本：
kvm_arch_vcpu_load → last_vcpu_ran 检查 → __kvm_flush_cpu_context  vhe/tlb.c:190
（vmalle1 + ic iallu——本地刷，只覆盖 S1+I-cache，不覆盖 S2）
```

### 4.3 Stage-2 页表操作（BBM 协议）

> 归属说明：walker（hyp/pgtable.c）编译进内核主体，由**运行循环**在缺页路径调用（普通内核上下文，持 mmu_lock）；只有 walk 过程中的 TLBI 经 `kvm_call_hyp` 短暂进入 EL2 临界区。因此本节栈帧的执行者 = §2 运行循环，TLBI 帧 = 本节开头 hyp。

```
kvm_pgtable_stage2_map              hyp/pgtable.c:1040（walk: TABLE_PRE|LEAF）
 └─ 叶子映射：stage2_map_walker_try_leaf
      ├─ stage2_try_break_pte       :785
      │    ├─ cmpxchg 写入 KVM_INVALID_PTE_LOCKED（BBM 第一步）
      │    ├─ 旧值=table → kvm_tlb_flush_vmid_range  :675（按 granule 刷）
      │    ├─ 旧值=leaf → __kvm_tlb_flush_vmid_ipa   vhe/tlb.c:82
      │    └─ counted PTE → put_page
      └─ stage2_make_pte（smp_store_release 发布新 PTE）

kvm_pgtable_stage2_unmap           :1139
 ├─ 逐叶 stage2_unmap_put_pte       :849（清 0 → __kvm_tlb_flush_vmid_ipa）
 └─ 支持 defer：遍历后整段 kvm_tlb_flush_vmid_range（TLBIRANGE + FWB 时）
```

---

## 5. vhost 内核线程（drivers/vhost/）

```
guest 写 virtqueue kick 寄存器（MMIO）
 └─ ioeventfd_write → eventfd_signal
     └─ vhost_poll_wakeup           drivers/vhost/vhost.c:164
          └─ vhost_poll_queue       :337 → vhost_task 唤醒（共享 QEMU mm 的内核线程）
               └─ handle_tx         drivers/vhost/net.c:980
                    ├─ vhost_get_vq_desc   vhost.c:2588
                    │    ├─ 【T2】head/desc 索引上界、循环检测、间接描述符嵌套拒绝
                    │    └─ translate_desc   vhost.c:2426（另有一份 :1157）
                    │         ├─ 查 dev->iotlb（VHOST_IOTLB_UPDATE 建立的区间）或 umem
                    │         └─ 【T2/I5 疑点】addr+len-1 无显式 u64 回绕检查
                    ├─ 经 uaccess 读 guest 缓冲（GPA→HVA 由 vhost 自己翻译，与 KVM S2 无关）
                    ├─ 后端收发（socket/tun）
                    └─ 写回 used ring → vhost_signal  :2838 → call eventfd
                         └─ KVM irqfd → vgic 注入（§3.1，闭环）
```

---

## 6. KVM-VFIO 桥接（virt/kvm/vfio.c）

```
QEMU 打开 /dev/vfio/… 后：
kvm_device_ioctl KVM_SET_DEVICE_ATTR(KVM_DEV_VFIO_FILE_ADD)
 └─ kvm_vfio_set_file               virt/kvm/vfio.c:282
     └─ kvm_vfio_file_add           :148
          ├─ fget(fd) + vfio_file_is_valid（仅验 fd 类型）
          ├─ 【E2】无额外所有权链校验（同 mm 检查在 kvm_device_ioctl :4517 层）
          ├─ kvm_arch_start_assignment（arm64 为空实现——无 assigned 计数）
          ├─ vfio_file_set_kvm      drivers/vfio/vfio_main.c（group/device→kvm 指针）
          └─ kvm_vfio_update_coherency（任一 noncoherent → register）
     └─ 释放路径 kvm_vfio_file_del → kvm_arch_end_assignment（arm64 no-op）
```

## 7. VFIO/IOMMU/SMMU（drivers/vfio/ + drivers/iommu/）

```
QEMU VFIO_IOMMU_MAP_DMA（IOVA=GPA）
 └─ vfio_dma_do_map                 drivers/vfio/vfio_iommu_type1.c:1912
     ├─ 【TB6】校验：size/iova/vaddr 非零、对齐、无回绕、区间不重叠
     ├─ pin_user_pages_remote       :583（FOLL_LONGTERM 长驻 pin）
     ├─ iommu_map → arm_smmu_map_pages（SMMU 页表/CMDQ 建立 IOVA→PA）
     └─ 失败回滚 unpin

QEMU VFIO_IOMMU_UNMAP_DMA
 └─ vfio_dma_do_unmap               :1625
     ├─ 【安全点】先 iommu_unmap（撤销设备翻译 + SMMU TLBI）
     └─ 后 unpin（顺序保证设备不再可达后才释放页）
```

## 8. Host MM → KVM（已在 §1.4；宿主侧三条触发栈见）

参考《休眠唤醒/kvm-arm64-vm-memory-cow-callstack.md》——VMM 设备线程写 / guest 首写 gup / THP split 三条宿主栈，全部汇聚到 §1.4 的 mmu_notifier 通道。

## 9. PVM 软件模拟（厂商，简要）

```
PVM 模式（guest kernel 物理 EL0，无 S2）
 └─ 陷出 → kvm_handle_unknown（handle_exit.c）
     └─ kvm_pvm_read_guest_insn（pvm/exception.c:19）读 guest 指令流
          └─ 逐指令解码模拟：kvm_pvm_emulate_{tlbi,at,dc,sysreg}
               （【E4】解析器未审计——威胁模型 High 项）
```

---

## 10. 调用栈 × 威胁模型对应表

| 威胁（威胁模型笔记） | 坐落的栈帧 |
|---|---|
| E1 S2 映射越界逃逸 | §1.2 `__kvm_set_memory_region` 校验 → §2.2 `kvm_handle_guest_abort` → `user_mem_abort` |
| I1 TLB 失效不完整 | §4.3 BBM + §4.2 TLBI + §2.1 `last_vcpu_ran`/VMID 回卷 |
| D2 广播 TLBI 放大 | §4.2 `__kvm_tlb_flush_vmid`（vmalls12e1is）← §1.4/§1.2 触发 |
| D1 ITS 命令无节流 | §3.2 `vgic_its_process_commands`（vgic-its.c:1785） |
| T1 ITS/LPI 表篡改 | §3.2 `vgic_its_handle_command` 的表读写（check_id/可见性检查点） |
| T2/I5 vring 回绕 / vhost 共享 mm | §5 `translate_desc`（vhost.c:2426）与 `vhost_get_vq_desc` |
| T3 coalesced 截断 | §1.3 io bus 注册路径（coalesced_mmio.c） |
| S1 irqfd 伪造注入源 | §1.3 `irqfd_wakeup` → §3.1 `kvm_vgic_inject_irq` |
| E5 ioeventfd 写放大 | §1.3 `ioeventfd_write`（eventfd.c:808） |
| T4 PSCI 跨 vCPU 覆写 | §2.2 `kvm_psci_call`（psci.c:469） |
| E3 厂商 hypercall | §2.2 `kvm_smccc_call_handler`（hypercalls.c:277） |
| I4 sysreg 表项错误 | §2.2 `kvm_handle_sys_reg`（sys_regs.c:3683） |
| E2 VFIO fd 任意挂载 | §6 `kvm_vfio_file_add`（vfio.c:148） |
| E4 PVM 解析器 | §9 `kvm_pvm_read_guest_insn` |
| D4 请求位无消费者 | §2.1 `check_vcpu_requests`（arm.c:1135） |
| R1 无审计 | §1.1/§1.2 ioctl 层（无日志点） |

---

## 相关笔记

- [kvm-arm64-stride-threat-model.md](kvm-arm64-stride-threat-model.md) —— 本笔记的上游威胁模型（DFD/信任边界/22 项威胁）
- [../休眠唤醒/kvm-arm64-vm-memory-cow-callstack.md](../休眠唤醒/kvm-arm64-vm-memory-cow-callstack.md) —— 宿主侧 mmu_notifier 三条触发栈
- [../休眠唤醒/…](../休眠唤醒/) —— 沙箱 resume 场景实测

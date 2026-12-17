# KVM/arm64 数据流调用栈（按 DFD 数据流组织）

> **目的**：与《kvm-arm64-exec-callstacks.md》（按处理过程组织）互补——本笔记按《kvm-arm64-stride-threat-model.md》DFD 中的**数据流**逐条给出调用栈，从"数据/控制从哪走到哪"的视角串代码。
> **基准**：`ls64-kvm` @ `55df8fdbbfca`（= OLK-6.6 `5a6921970e86` + LS64 五连提交），VHE 模式。全部行号为当前树 grep 核验值。
> **标注**：【安全点】= 威胁模型中的防护位置；【★】= 写数据存储/硬件寄存器的帧。

---

## 流 1：陷出流（Guest → EL2 hyp 代码）

五种 guest trap（S2 缺页 / MMIO / HVC / SMC / WFx）共享同一条硬件入口，在 hyp 层按 EC 分流：

```
硬件：guest 执行/访存触发 trap，ESR_EL2/FAR_EL2/HPFAR_EL2 自动写入
 └─ 向量表 __kvm_hyp_vector（hyp-entry.S）→ el1_sync / el1_irq / el1_error
     └─ ARM_EXCEPTION_TRAP → __guest_exit              hyp/entry.S:108
          ├─ 保存 guest GPR/SP_EL0 → vcpu 上下文
          └─ pending SError → fault.disr_el1
 └─ __kvm_vcpu_run_vhe（vhe/switch.c:203）内 fixup 循环 :242
     └─ fixup_guest_exit :175 → __fixup_guest_exit     hyp/include/hyp/switch.h:685
          ├─ 读 ESR_EL2 按 EC 查 hyp_exit_handlers[]   vhe/switch.c:163
          └─ 处置分两类：
               ├─ 能在 EL2 内处理（vGIC CPU 接口、部分 sysreg、SError…）
               │    → 就地处理 → 循环 :242 直接重入 guest
               └─ 不能处理（S2 缺页/MMIO/WFx/HVC 主体…）→ 返回退出码
```

| trap 类型 | hyp 层处置 |
|---|---|
| S2 缺页（DABT/IABT） | 不处理 → 回 EL1（流 4） |
| MMIO（DABT 无 memslot） | 不处理 → 回 EL1（流 6） |
| HVC/SMC | hyp 表有快路径（PSCI/SMCCC 部分）；其余回 EL1（handle_hvc :37 / handle_smc :56） |
| WFx | 不处理 → 回 EL1（kvm_handle_wfx handle_exit.c:115） |

## 流 2：VTTBR/VTCR 写入（KVM/arm64 → EL2 hyp 代码 → S2 页表生效）

```
kvm_arch_vcpu_ioctl_run 主循环
 ├─ preempt_disable → kvm_arm_vmid_update        vmid.c:155（arm.c:1341 调用）
 │      （VMID 可能换新/回卷——与装载必须同一不可抢占窗口）
 └─ kvm_arm_vcpu_enter_exit                      arm.c:1267
     └─ kvm_call_hyp_ret(__kvm_vcpu_run) → __kvm_vcpu_run_vhe   vhe/switch.c:203
          └─ __load_stage2                       vhe/switch.c:226（__activate_traps 之前）
               ├─ write_sysreg(arch->vtcr, vtcr_el2)       kvm_mmu.h:300  ★
               └─ write_sysreg(kvm_get_vttbr(mmu), vttbr_el2)  kvm_mmu.h:301  ★
                    └─ kvm_get_vttbr = pgd_phys | vmid.id<<SHIFT | CNP  kvm_mmu.h:285
TLBI 路径同款：
kvm_call_hyp(__kvm_tlb_flush_vmid_ipa) → __tlb_switch_to_guest（vhe/tlb.c:40，装载+清 TGE）
                                       → __tlb_switch_to_host（:70，VTTBR=0+恢复 HCR）
```

## 流 3：未处理退出流（EL2 hyp 代码 → KVM/arm64 运行循环）

```
fixup 不能处理 → 返回 exception_index（ARM_EXCEPTION_*）
 └─ kvm_call_hyp_ret 返回 → kvm_arm_vcpu_enter_exit 返回   arm.c:1267
 └─ 主循环：mode=OUTSIDE → 开中断 → sync PMU/VGIC/timer
     ├─ handle_exit_early(vcpu, ret)            arm.c:1449（SError/RAS，开抢占前）
     └─ handle_exit(vcpu, ret)                  arm.c:1479 → handle_exit.c:372
          ├─ 按 exception_index 大类：IRQ/SError → 返回 1 重入
          └─ TRAP → handle_trap_exceptions :347
               ├─ 读 vcpu->arch.fault.esr_el2（kvm_vcpu_get_esr）
               └─ arm_exit_handlers[EC] :259 → 各 handler
信息载体两类：
 ├─ 退出码（函数返回值）：控制流分类
 └─ vcpu->arch.fault.{esr,far,hpfar}（switch.h:689/:311 写入）：现场细节
```

## 流 4：S2 缺页映射/权限更新（KVM/arm64 运行循环 → S2 页表）

```
kvm_handle_guest_abort                          mmu.c:1766（FSC 白名单/IPA 上界/SEA）
 └─ user_mem_abort                              mmu.c:1472
     ├─ [锁外] vma_lookup + kvm_mmu_topup_memory_cache
     ├─ [锁外] 采样 mmu_seq → __gfn_to_pfn_memslot → hva_to_pfn   kvm_main.c:2833/2782
     ├─ read_lock(mmu_lock) :1655 → mmu_invalidate_retry :1657【安全点 I1 契约】
     ├─ transparent_hugepage_adjust :1669 → prot 构建
     └─ kvm_pgtable_stage2_map                  hyp/pgtable.c:1040
          └─ stage2_map_walker_try_leaf :917
               ├─ stage2_try_break_pte :785
               │    ├─ cmpxchg 写 LOCKED PTE                        ★写 S2
               │    └─ kvm_call_hyp(TLBI ipa/range) :813/675        暂入 hyp
               └─ stage2_make_pte :824（smp_store_release）        ★写 S2
     ├─ kvm_set_pfn_dirty / mark_page_dirty_in_slot :1728/1729
     └─ read_unlock → kvm_release_pfn_clean
权限 relax：user_mem_abort（FSC_PERM 分支）→ kvm_pgtable_stage2_relax_perms pgtable.c:1301
AF 老化：handle_access_fault mmu.c:1739 → kvm_pgtable_stage2_mkyoung :1748（无 TLBI）
```

## 流 5：ITS 命令流 + 中断注入流（KVM/arm64 → vGIC/ITS 模拟 ⇄ ITS/LPI 表）

```
【ITS 命令】guest 写 CWRITER → 陷出流 → io_mem_abort mmio.c:168 → ITS iodev
 └─ vgic_its_process_commands                  vgic-its.c:1785【D1 无节流落点】
     └─ vgic_its_handle_command                :1667
          ├─ MAPD/MAPC/MAPI…：kvm_read_guest_lock 读 guest RAM 表【T1 落点】
          ├─ INT → vgic_its_trigger_msi :930 → vgic_its_resolve_lpi :867
          │        └─ vgic_add_lpi → vgic_queue_irq_unlock
          └─ CLEAR 等：kvm_write_guest_lock 回写表
【注入】kvm_vgic_inject_irq                    vgic.c:455
 ├─ vgic_validate_injection（owner/电平沿）【S1 校验落点】
 └─ vgic_queue_irq_unlock → AP list + kvm_make_request(IRQ_PENDING)
     + kvm_vcpu_kick（接流 7）
```

## 流 6：MMIO 回填流（QEMU 进程 → KVM/arm64 运行循环）

```
【去程】io_mem_abort                            mmio.c:168
 ├─ ISV 解码（SAS/WNR/SRT：len 1/2/4/8、方向、寄存器）
 ├─ kvm_io_bus_write/read（内核内设备命中即完成）
 └─ 未命中 → 填 run->mmio → KVM_EXIT_MMIO → 主循环退出回 QEMU
【回程】下次 KVM_RUN → kvm_vcpu_ioctl kvm_main.c:4231
 └─ kvm_arch_vcpu_ioctl_run arm.c:1288 开头
     └─ kvm_handle_mmio_return                 mmio.c:108
          ├─ 读 run->mmio.data（QEMU 回填值；KVM 不校验 len/is_write 一致性【I3】）
          ├─ vcpu_set_reg → guest 寄存器（按 ESR 的 len/SSE/SF 截断）
          └─ kvm_incr_pc → 继续主循环 → 重入 guest
```

## 流 7：请求/kick 流（KVM 公共层 → KVM/arm64 运行循环）

```
【生产】kvm_make_request / kvm_make_all_cpus_request
 └─ kvm_make_vcpu_request                      kvm_main.c:275
     ├─ __kvm_make_request（smp_wmb + set_bit）★写 vcpu->requests
     ├─ kvm_request_needs_ipi :245（读 mode；cmpxchg IN→EXITING 有副作用）
     ├─ 无 NO_WAKEUP → kvm_vcpu_wake_up :3722（唤醒阻塞 vCPU）
     └─ 需 IPI → 收集 vcpu->cpu → smp_call_function_many / send_reschedule
【消费】vCPU 线程：kvm_vcpu_exit_request arm.c:1228（进 guest 前最后检查）
 └─ check_vcpu_requests arm.c:1135（test+clear+smp_mb__after_atomic）【D4 回归护栏】
```

## 流 8：vGIC 模拟 ↔ 硬件 GIC（LR 装载 / host IRQ / maintenance）

```
【装载】进 guest 前：kvm_vgic_flush_hwstate    vgic.c:1021
 └─ vgic_flush_lr_state :842（active>NMI>priority 排序）
     └─ vgic_v3_populate_lr vgic-v3.c:110（算 vINTID/HW/pending/active/EOI 位）
          └─ __vgic_v3_restore_state           hyp/vgic-v3-sr.c:239
               └─ 写 ICH_LR<n>_EL2 / ICH_VMCR_EL2     ★写硬件
【折回】退出 guest：kvm_vgic_sync_hwstate      vgic.c:966
 └─ vgic_fold_lr_state → __vgic_v3_save_state  hyp/vgic-v3-sr.c:204
     └─ 读 ICH_ELRSR_EL2/LR → 折回软件 active/pending      ★读硬件
【host IRQ 流】硬件 GIC → doorbell/maintenance IRQ → 踢出 guest → fold 时一并处理
```

## 流 9：配置流（QEMU 进程 → KVM 公共层）

```
kvm_vcpu_ioctl :4231 / kvm_vm_ioctl / kvm_device_ioctl kvm_main.c:4517
 ├─ KVM_SET_USER_MEMORY_REGION → kvm_vm_ioctl_set_memory_region :2141
 │    └─ kvm_set_memory_region :2129 → __kvm_set_memory_region :2025
 │         ├─ 字段校验（对齐/access_ok/溢出/重叠）【E1 第一道防线】
 │         ├─ [DELETE/MOVE] kvm_invalidate_memslot :1821（INVALID+清 S2）
 │         └─ kvm_swap_active_memslots :1631（等 notifier + SRCU 同步）
 ├─ KVM_IRQFD → kvm_irqfd_assign                eventfd.c:328（flags 校验+注册）
 ├─ KVM_IOEVENTFD → ioeventfd 注册（地址/长度/datamatch 校验）
 └─ KVM_CREATE_DEVICE → kvm_ioctl_create_device :4596
```

## 流 10：VFIO fd 挂载（KVM 公共层 → KVM-VFIO 桥接 → VFIO 驱动）

```
kvm_device_ioctl                               kvm_main.c:4517（dev->kvm->mm==current->mm）
 └─ KVM_SET_DEVICE_ATTR(KVM_DEV_VFIO_FILE_ADD)
     └─ kvm_vfio_set_file                      virt/kvm/vfio.c:282
          └─ kvm_vfio_file_add                 :148
               ├─ fget(fd) + vfio_file_is_valid（仅验 fd 类型）【E2 落点】
               ├─ kvm_arch_start_assignment（arm64 空实现——无 assigned 计数）
               ├─ vfio_file_set_kvm（drivers/vfio/vfio_main.c；group/device→kvm 指针）
               └─ kvm_vfio_update_coherency（noncoherent 注册）
```

## 流 11：DMA 流（物理设备 → SMMU → Guest RAM）

**运行时是纯硬件路径，没有软件调用栈**——软件只做"准备"，事务全程硬件：

```
设备发起 DMA 事务（携带 IOVA）
 → SMMU 硬件：按 SID 查 STE → 找到 S1/S2 配置 → 硬件 walk SMMU 页表
 → TLB 命中 → 翻译得 PA → 访存目标（= QEMU mm 中被 pin 的页）
软件侧只有两处介入：
 ├─ 准备 = 流 12（map/pin 建立翻译）
 └─ 失配/故障 → SMMU 事件队列 → arm_smmu_evtq_thread（驱动线程处理错误）
```

## 流 12：VFIO 映射流（QEMU 进程 → VFIO 驱动 → SMMU 页表）

```
【建立】QEMU VFIO_IOMMU_MAP_DMA → vfio_iommu_type1_ioctl
 └─ vfio_dma_do_map                            vfio_iommu_type1.c:1912
     ├─ 校验：size/iova/vaddr 非零、对齐、无回绕、区间不重叠【TB6】
     ├─ pin_user_pages_remote                  :583（FOLL_LONGTERM 长驻 pin）
     ├─ iommu_map → arm_smmu_map_pages         arm-smmu-v3.c:3495
     │      └─ 建 S1/S2 页表 + CMDQ 下发（含 TLBI）
     └─ 失败回滚 unpin
【撤销】VFIO_IOMMU_UNMAP_DMA → vfio_dma_do_unmap :1625
     ├─ 先 iommu_unmap → arm_smmu_unmap_pages  :3507（SMMU TLBI 先撤销翻译）
     └─ 后 unpin（顺序 = "设备不再可达后才释放页"的安全契约）
```

---

## 附录：12 条流 × DFD 边 × 威胁对照

| # | 流 | DFD 边 | 落点威胁 |
|---|---|---|---|
| 1 | 陷出流 | Guest→HYP | TB1 第一道过滤 |
| 2 | VTTBR/VTCR 写入 | HYP→S2 | I1 不变量的一部分 |
| 3 | 未处理退出流 | HYP→KVMARM | 分发表兜底（I4） |
| 4 | 缺页映射/权限更新 | KVMARM→S2 | E1/I1 核心路径 |
| 5 | ITS 命令/中断注入 | KVMARM→VGICPROC⇄ITSTBL | D1/T1/S1 |
| 6 | MMIO 回填流 | QEMU→KVMARM | I3 |
| 7 | 请求/kick 流 | KVM→KVMARM | D4/T5 协议 |
| 8 | LR 装载/host IRQ | VGICPROC⇄HYP→硬件 | I6 |
| 9 | 配置流 | QEMU→KVM | E1/T3 校验层 |
| 10 | VFIO fd 挂载 | KVM→KVMBRIDGE→VFIO | E2 |
| 11 | DMA 流 | Dev→SMMU→RAM | TB6 硬件路径 |
| 12 | VFIO 映射流 | QEMU→VFIO→SMMUPGT | TB6 pin/unmap 顺序 |

## 相关笔记

- [kvm-arm64-stride-threat-model.md](kvm-arm64-stride-threat-model.md) —— DFD/信任边界/22 项威胁（本笔记的图）
- [kvm-arm64-exec-callstacks.md](kvm-arm64-exec-callstacks.md) —— 按处理过程组织的调用栈（互补视角）

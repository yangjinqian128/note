# KVM arm64：沙箱 resume 后虚机内存 CoW 完整内核调用栈（OLK-6.6）

> **场景**：沙箱（VM）resume 时虚机内存被去重/共享，共享页在 VMM 进程页表（primary MMU / S1）中被映射为**只读**。
> 任何一侧的写——VMM 设备线程直写 guest RAM、guest 首写（S2 无映射）、THP 分裂——都会触发 CoW，
> 并通过 mmu_notifier 强制 KVM **同步**失效 stage-2 中指向旧页的映射。
> **实测瓶颈**：S2 unmap 尾部的一次全 VMID TLB 广播（`vmalls12e1is` + `dsb`），火焰图热点 `__tlb_switch_to_host`。
> 内核：openEuler OLK-6.6（已回移 6.13 时代 KVM mmu_notifier 重构，见 §5）。行号均取自 `/home/code/kernel` 工作树。

---

VMM 设备线程（vsock / virtio-net rx）把数据写进 guest RAM → 宿主 EL0 数据异常（ESR.EC = DABT_LOW）。

```
VMM 设备线程 (EL0) 写只读共享页
  │
arch/arm64/kernel/entry-common.c
  el0t_64_sync_handler()                       :875   ← ESR_ELx_EC(esr) 分发
    el0_da()                                   :694   ← 读 FAR_EL1, enter_from_user_mode
      do_mem_abort()         arch/arm64/mm/fault.c  :1018  ← esr_to_fault_info()
        do_page_fault()              fault.c        :644   ← is_write_abort() → FAULT_FLAG_WRITE (:678)
          __do_page_fault()          fault.c        :614
            handle_mm_fault()     mm/memory.c  :6114
              __handle_mm_fault()              :5880  ← pgd/pud/pmd 逐级走
                handle_pte_fault()             :5796
                  pte_present && !pte_write && FAULT_FLAG_WRITE
                  do_wp_page()                 :3748
                    wp_page_copy()             :3418  ← 分配新页 + 复制数据
                      │
                      ├─【软件通知边界】S2 还指着旧页，guest vCPU 可能在别的核上跑，
                      │  必须同步 unmap + flush，不能延迟（notifier 契约）
                      │  mmu_notifier_range_init(MMU_NOTIFY_CLEAR)          :3468
                      │  mmu_notifier_invalidate_range_start()              :3471
                      │    __mmu_notifier_invalidate_range_start()  mm/mmu_notifier.c :536
                      │      mn_hlist_invalidate_range_start()      mm/mmu_notifier.c :475
                      │        ops->invalidate_range_start()
                      │        = kvm_mmu_notifier_invalidate_range_start()  virt/kvm/kvm_main.c :818
                      │            (mn_invalidate_lock; mn_active_invalidate_count++;
                      │             gfn_to_pfn_cache_invalidate_start; guest_memory_reclaimed)
                      │            __kvm_handle_hva_range()                 kvm_main.c :609
                      │              kvm_for_each_memslot_in_hva_range → HVA 区间转 GFN
                      │              handler = kvm_mmu_unmap_gfn_range()    kvm_main.c :812
                      │                kvm_unmap_gfn_range()  arch/arm64/kvm/mmu.c :1912
                      │                  __unmap_stage2_range()              mmu.c :322
                      │                    stage2_apply_range()             mmu.c :58   ← 分块循环
                      │                      kvm_pgtable_stage2_unmap()     hyp/pgtable.c :1153
                      │                        kvm_pgtable_walk()  ← 页表遍历，逐级回调 stage2_unmap_walker
                      │                          stage2_unmap_walker()      pgtable.c :1110
                      │                            stage2_unmap_put_pte()   pgtable.c :863
                      │                              kvm_clear_pte()        ← 清 S2 PTE（break）
                      │                        /* unmap 尾部的延迟 range flush */
                      │                        if (stage2_unmap_defer_tlb_flush())  pgtable.c :850
                      │                          kvm_tlb_flush_vmid_range() pgtable.c :675
                      │                            ├─ !system_supports_tlb_range()
                      │                            │  或 pages > MAX_TLBI_RANGE_PAGES：
                      │                            │   kvm_call_hyp(__kvm_tlb_flush_vmid)  hyp/vhe/tlb.c :174
                      │                            │     __tlb_switch_to_guest()  ← 切到目标 VMID（VHE：翻 HCR_EL2.TGE + __load_stage2）
                      │                            │     __tlbi(vmalls12e1is)     ← ★ 全 VMID 广播
                      │                            │     dsb(ish); isb()          ← ★ 真正的等待：等所有 PE 完成 TLBI
                      │                            │     __tlb_switch_to_host()   ← ★ 火焰图热点：等待成本被采样归因到这里（witness，见上一行）
                      │                            └─ 否则：
                      │                                kvm_call_hyp(__kvm_tlb_flush_vmid_range)  hyp/vhe/tlb.c :146
                      │                                  __flush_s2_tlb_range_op(ipas2e1is, ...)
                      │                                  + vmalle1is
                      │
                      ├─【S1 PTE 替换（start/end 之间执行）】
                      │  ptep_clear_flush()                                  :3507  ← 清 S1 PTE + flush
                      │  folio_add_new_anon_rmap() / folio_add_lru_vma()      :3508
                      │  set_pte_at_notify()                                  :3516  ← 新页 PTE + change_pte
                      │    → mmu_notifier_change_pte()
                      │      → kvm_mmu_notifier_change_pte()             kvm_main.c :745
                      │        → kvm_handle_hva_range(1页, kvm_change_spte_gfn)  kvm_main.c :767
                      │          → kvm_change_spte_gfn()                kvm_main.c :728
                      │            → kvm_set_spte_gfn()                 mmu.c :1925
                      │              kvm_pgtable_stage2_map(PROT_R)     ← 新 PFN 以只读映回 S2；
                      │                                                   guest 再写时走 S2 权限异常升 RW
                      │
                      └─ mmu_notifier_invalidate_range_end()                  :3553
```


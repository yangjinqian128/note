# 技术笔记索引

KVM/arm64 虚拟化与中断子系统学习笔记,按内容分 7 个主题组织。

## [KVM虚拟化](KVM虚拟化/) — KVM/arm64 核心

- [ARM64 KVM-QEMU 寄存器虚拟化详解](KVM虚拟化/arm64_kvm_register_virtualization.md)
- [Guest 系统寄存器访问 Trap 全路径](KVM虚拟化/arm64_kvm_guest_trap_path.md)
- [kvm_arch_init_vm / VM 创建笔记(openEuler OLK-6.6)](KVM虚拟化/kvm_arch_init_vm_x86_vs_arm64.md)
- [KVM 寄存器 ID 的 size 编码与 QEMU 寄存器宽度判定](KVM虚拟化/kvm_reg_id_size_encoding.md)
- [arm64 CNP(Common Not Private)特性解析](KVM虚拟化/arm64-cnp-feature.md)
- [arm64 PV qspinlock(KVM backend)笔记](KVM虚拟化/pv-qspinlock-arm64-kvm.md)

## [中断与GIC](中断与GIC/) — 中断控制器与中断虚拟化

- [Linux 内核 GIC ITS MSI 源码深度解析](中断与GIC/GIC_ITS_MSI_深度解析.md)
- [GICv4.0 和 GICv4.1 的中断路由区别](中断与GIC/GICv4.0和GICv4.1的中断路由区别.md)
- [GICv3 / GICv4.1 vSGI 注入路径内核实现笔记](中断与GIC/gic-v3-v4-vsgi-note.md)
- [Direct LPI(GICR 直访 LPI 操作,绕过 ITS)](中断与GIC/directLPI.md)
- [X86 vs ARM64:LPI/vLPI 中断机制深度对比](中断与GIC/x86_vs_arm64_lpi_vlpi_comparison.md)
- [KVM_DEV_ARM_VGIC_GRP_CPU_SYSREGS 通道解析](中断与GIC/vgic_cpu_sysregs_ioctl.md)
- [arm64 IPI 时延测试驱动](中断与GIC/ipi-latency-driver-report.md)
- [GICv5 专题](中断与GIC/gicv5/):架构与实现、内存表、IWB 驱动、SGI/vSGI、VMOVP、内核中断数据结构、主线补丁集合入情况(7 篇)
- [GICv5 主线补丁集合入情况](中断与GIC/gicv5/gicv5-upstream-patchsets.md)

## [设备直通](设备直通/) — VFIO 直通与 I/O 虚拟化

- [VFIO 直通特性:GICv4.0/4.1 与 vSVA/vSMMU 解析](设备直通/vfio-gicv4-vsva-vsmmu.md)
- [irq_bypass 分析笔记](设备直通/irq_bypass_analysis.md)
- [VFIO/PCI 动态 MSI-X 分配 — 研究总结](设备直通/msix_dynamic_allocation_summary.md)
- [Shadow Device(影子设备)研究笔记](设备直通/shadow_device.md)
- [Virtio-Net 源码分析笔记](设备直通/virtio-net-source-analysis.md)

## [休眠唤醒](休眠唤醒/) — 系统 suspend/resume

- [内核系统休眠/唤醒全景分析(arm64 · PSCI SYSTEM_SUSPEND)](休眠唤醒/suspend-resume-analysis.md)
- [arm-smmu-v3 系统挂起/恢复分析](休眠唤醒/smmu-suspend-resume-analysis.md)
- [arm64 deep(mem)休眠唤醒对 KVM 虚机功能影响分析](休眠唤醒/kvm-arm64-suspend-resume-analysis.md)
- [沙箱 resume 后虚机内存 CoW 完整内核调用栈(OLK-6.6)](休眠唤醒/kvm-arm64-vm-memory-cow-callstack.md)

## [NMI特性](NMI特性/) — FEAT_NMI 硬件特性与 vNMI 虚拟化

- [arm64 FEAT_NMI RFC v2 Patch Set 分析](NMI特性/feat_nmi_patchset_analysis.md)
- [openEuler 当前硬件 NMI 方案 vs Murzin FEAT_NMI RFC v2 对比](NMI特性/feat_nmi_openeuler_vs_rfc_comparison.md)
- [主线 FEAT_NMI v2 方案回合 openEuler 6.6 的策略分析](NMI特性/feat_nmi_backport_strategy.md)
- [vNMI(FEAT_GIC_NMI 虚拟化)使能逻辑与代码架构笔记](NMI特性/vNMI-notes.md)

## [TLBID特性](TLBID特性/) — FEAT_TLBID 域失效

- [FEAT_TLBID KVM/arm64 架构设计:TLBI 域失效](TLBID特性/feat-tlbid-kvm-design.md)
- [FEAT_TLBID 域语义探测驱动设计(tlbid_probe)](TLBID特性/tlbid-probe-design.md)
- [FEAT_TLBID 指令注入测试驱动(tlbid_inject)](TLBID特性/tlbid-inject-driver.md)
- [KABI 简介与 vTLBID 的 KABI 影响评估](TLBID特性/kabi-vtlbid-impact.md)

## [Cube沙箱](Cube沙箱/) — CubeSandbox 研究与实践

- [Agent 沙箱(Agent Sandbox)调研笔记](Cube沙箱/agent-sandbox-research.md)
- [CubeSandbox 架构讲解](Cube沙箱/cube-sandbox-learning-notes.md)
- [CubeSandbox 模板创建 & 沙箱启动全链路](Cube沙箱/cube-template-creation-flow.md)
- [CubeSandbox 沙箱操作速查](Cube沙箱/cube-sandbox-operations.md)
- [Cube 沙箱 cgroup 绑核笔记](Cube沙箱/cube-cgroup-cpu-binding.md)
- [Cube(CubeSandbox)性能测试笔记](Cube沙箱/cube-performance-testing.md)
- [Cube 沙箱 PV qspinlock 性能测试笔记](Cube沙箱/cube-pvspinlock-perf-testing.md)
- [使用 openEuler 内核作为 CubeSandbox guest 内核](Cube沙箱/cube-openeuler-guest-kernel.md)
- [模板快照前 sleep 5s 使沙箱创建变快 — 5-Why 分析](Cube沙箱/cube-snapshot-sleep-analysis.md)
- [Cube 部署后宿主机目录结构](Cube沙箱/cube-deploy-directory-layout.md)
- [CubeSandbox 示例脚本速查(examples/)](Cube沙箱/cube-examples-scripts.md)

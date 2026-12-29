# GICv5 主线补丁集合入情况

> 整理时间：2026-12-29
> 主线基线：Linux v7.4-rc1（实验环境 `/home/code/atomgit/linux`，HEAD `477dfa19bd3bc`，含 vTLBID 研究分支改动）
> 单位：按邮件 patch set（series）整理；链接给最新一版 cover letter；"合入版本"按进入 mainline 的 release 计。

## 结论速览

- 主机侧：6.17 起合入，7.0 补齐 ACPI；IRS/ITS/IWB、PPI/SPI/LPI、MSI、wired interrupts 均已支持。
- KVM 侧：7.1 原生 vGICv5（仅 PPI）；7.4 加入 IRS，支持 SPI/LPI 和 SMP GICv5 guest；7.5 继续补 IRS/ITS 修复。
- 7.5 指 2026-12 合并窗口中已进入 mainline 的内容，7.5-rc1 尚未发布；未合入项按截至 2026-12-29 的邮件列表状态标注。

## Patch set 总表

| # | Patch set | 链接 | 是否合入 | 合入版本 | 描述 |
|---|---|---|---|---|---|
| 1 | **Arm GICv5: Host driver implementation** | [v7 cover](https://lore.kernel.org/linux-kernel/20250703-gicv5-host-v7-0-12e71f1b3528@kernel.org/) | 是 | 6.17 | 主机侧驱动首版，31 patches：IRS、ITS、IWB、PPI/SPI/LPI、MSI、wired interrupts、SMP bring-up、`gic_kvm_info`、DT bindings。 |
| 2 | **KVM: arm64: Enable GICv3 guests on GICv5 hosts using FEAT_GCIE_LEGACY** | [v2 cover](https://lore.kernel.org/linux-arm-kernel/20250627100847.1022515-1-sascha.bischoff@arm.com/) | 是 | 6.17 | 5 patches。利用 `FEAT_GCIE_LEGACY`，在 GICv5 主机上通过 legacy vGIC 接口运行现有 GICv3 VM。 |
| 3 | **irqchip/gic-v5: Minor clean-ups/fixes** | [v1 cover](https://lore.kernel.org/linux-kernel/20250801-gic-v5-fixes-6-17-v1-0-4fcedaccf9e6@kernel.org/) | 部分 | 6.17 | 3 patches。其中 iwb `iounmap` 失败路径修复和 `IRQD_RESEND_WHEN_IN_PROGRESS` 清理先在 6.17（irq/urgent）合入；module boilerplate 改造未随该 series 合入。 |
| 4 | **irqchip/gic-v5: Holdover fixes** | [v2 resend](https://lore.kernel.org/linux-arm-kernel/20250908082745.113718-1-lpieralisi@kernel.org/) | 是 | 6.18 | 3 patches（Dan Carpenter）。ITS 错误处理路径修复：cleanup 循环变量、IRQ domain alloc 错误处理等。 |
| 5 | **KVM: arm64: Add NV support to GICv5 in GICv3 emulation mode** | [cover](https://lore.kernel.org/linux-arm-kernel/20250828105925.3865158-1-sascha.bischoff@arm.com/) | 是 | 6.18 | 5 patches。为 GICv3-on-GICv5 模拟增加 nested virtualization 支持；增加 `GCIE_LEGACY` cpucap，并改用 `ARM64_HAS_GICV5_LEGACY` 探测。 |
| 6 | **irqchip/gic-v5: Code first ACPI boot support** | [v3 cover](https://lore.kernel.org/linux-acpi/20260115-gicv5-host-acpi-v3-0-c13a9a150388@kernel.org/) | 是 | 7.0 | GICv5 的 ACPI 启动支持：ACPI MADT 的 IRS/ITS、IORT 的 IWB、ACPI probing，以及对应的 ACPICA 更新。 |
| 7 | **KVM: arm64: Introduce vGIC-v5 with PPI support** | [v7 cover](https://lore.kernel.org/linux-arm-kernel/20260319154937.3619520-1-sascha.bischoff@arm.com/) | 是 | 7.1 | 41 patches。原生 vGICv5 首版：仅 PPI + CPU interface，含 hyp save/restore、timer/PMU PPI、selftest、文档。其中 irqchip 前置补丁 `irqchip/gic-v5: Check if impl is virt capable` 作为该系列第 33 patch 先于 7.0 合入。 |
| 8 | **KVM: arm64: vgic-v5 fixes for 7.2**（v1 原名 Second batch of vgic fixes for 7.1） | [v2 cover](https://lore.kernel.org/linux-arm-kernel/20260520132635.GA4027812@e124191.cambridge.arm.com/) | 是 | 7.2 | 18 patches。清理/修复 vGICv5 PPI；修复 GICv3-on-GICv5 guest 的定时器中断；含 irqchip priority drop、文档和 selftest 修复。v1 因错过 7.1 窗口被重发为 7.2。 |
| 9 | **irqchip/gic-v5: Tidy up LPI allocation** | [v1 cover](https://lkml.iu.edu/hypermail/linux/kernel/2604.3/12324.html) | 是 | 7.2 | 3 patches。把 LPI 的分配/释放移入 LPI domain，支持一次分配多个 LPI/IPI，移除 `gicv5_alloc_lpi()/free_lpi()` 外部 wrapper。 |
| 10 | **KVM: arm64: GICv5 KVM IRS review fixes** | [v2 cover](https://lists.infradead.org/pipermail/linux-arm-kernel/2026-August/1160673.html) | 是 | 7.3 | 4 patches。Sashiko 审查 IRS 系列发现的 KVM 问题：`gic_kvm_info` 释放、timer PPI 校验、越界 PPI、SPI 数组下溢。 |
| 11 | **irqchip/gic-v5: GICv5 KVM IRS review fixes** | [v2 cover](https://lkml.iu.edu/2608.1/05777.html) | 是 | 7.3 | 2 patches。IRS teardown 时清 per-CPU IRS 指针/IAFFID；disable CPU interface 后补 `isb()`。 |
| 12 | **irqchip/gic-v5: Misc fixes following sashiko's report** | [v1 cover](https://lkml.iu.edu/2608.1/07528.html) | 是 | 7.3 | 7 patches。MADT IAFFID 解析中检查 `get_logical_index()`、NULL LPI domain 处理、probe 失败时禁用 IRS、`gicv5_init_common()` 错误路径、IRS iomem 释放等。 |
| 13 | **KVM: arm64: Add GICv5 IRS support** | [v6 cover](https://lore.kernel.org/linux-arm-kernel/20260904113404.4051341-1-sascha.bischoff@arm.com/) | 是 | 7.4 | 49 patches。vIRS、SPI + LPI、SMP GICv5 guest、VPE doorbell、IST save/restore、迁移支持、userspace IRS MMIO、irqfd SPI、ACPI `gic_kvm_info`。首次支持 SMP GICv5 guest。 |
| 14 | **KVM: arm64: pKVM host hypercall and GICv5 CPU interface fixes** | [v3 cover](https://lkml.iu.edu/hypermail/linux/kernel/2610.1/09267.html) | 是 | 7.4 | 5 patches。pKVM 下拒绝 host 可调用的 GICv5 CPU interface hypercall、校验 host 提供的 vgic model、限制 nVHE 访问 GICv5 CPU interface。 |
| 15 | **irqchip/gic-v5: Fix misc IRS and ITS host driver issues** | [v5 cover](https://kernelthread.org/t/20261209-host_gicv5_fixes-v5-0-1adf97b363aa@arm.com) | 是 | 7.5 | v5 14 patches。IRS/ITS host 修复：SPI 必须有 IRS 支撑、1ofN/DPS、ITS invalidation 串行化、线性 DT/ITT、ACPI noncoherent、L1/L2 DTE 失效、ITT 保留、IRS 同步等；7.5 irq/drivers 合入，另有 Fuad/Zenghui/Vladimir 的配套修复。 |
| 16 | **KVM: arm64: gic-v5: Limit IRS_IDR2.ID_BITS to 16 bits** | [v2, 单 patch](https://lore.kernel.org/linux-kernel/20261202100559.1607674-1-fuad.tabba@linux.dev/) | 是 | 7.5 | 限制 userspace 写 IRS_IDR2 的 ID_BITS ≤ 16，避免单个 `kzalloc()` 的 LPI IST 超过 `KMALLOC_MAX_SIZE`。 |
| 17 | **KVM: arm64: Fix GICv5 timer lockdep and WFI doorbell handling** | [v3 cover](https://lore.kernel.org/linux-kernel/20261213100043.741587-1-justin.he@arm.com/) | 否 | —（评审中） | Jia He，v3 3 patches。给 timer PPI 单独 lockdep class；WFI 期间保留 doorbell；处理 IRS reload；取代早期 `Fix irq_desc locks taken under the runqueue lock` v2。 |
| 18 | **KVM: arm64: vgic: Rework WFI entry/exit (and a bit more)** | [series](https://kernelthread.org/series/20261218145455.3631025-1-maz@kernel.org) | 否 | —（评审中） | Marc Zyngier，v1 8 patches。重构 vgic 的 WFI entry/exit，覆盖 vgic-v4/v5 的 put/load、residency、doorbell 和 `RELOAD_GIC` 请求；与 #17 有重叠。 |
| 19 | **KVM: arm64: Fix VGICv5 IRS setup and irqfd capability reporting** | [series](https://ci.syzbot.org/series/839b7584-6a6a-4c11-b36c-0f380ee3299a) | 否 | —（评审中） | Sascha Bischoff，v2 10 patches。IRS PA 范围与校验、简化 SPI 选择、guest IST 格式校验、RAZ/WI IRS 寄存器、编码寄存器值、1ofN 下 VPE selection 控制、irqfd resampling capability。 |
| 20 | **irqchip/gic-v5: Bring up and preserve the IRI link** | [单 patch](https://lkml.iu.edu/hypermail/linux/kernel/2609.0/11397.html) | 否 | —（未见合入） | 定义 `ICC_CR0_EL1` 的 LINK/LINK_IDLE，改为 RMW 方式使能，并在 EL3 缺失时由内核拉起 CPU interface–IRI link；截至 7.5-rc1 未见合入。 |

## 说明

### 已在本实验环境主线树中确认

`/home/code/atomgit/linux`（v7.4-rc1 基线）中存在以下 GICv5 相关文件：

- `drivers/irqchip/irq-gic-v5.c`
- `drivers/irqchip/irq-gic-v5-irs.c`
- `drivers/irqchip/irq-gic-v5-its.c`
- `drivers/irqchip/irq-gic-v5-iwb.c`
- `arch/arm64/kvm/vgic/vgic-v5.c`
- `arch/arm64/kvm/vgic/vgic-v5-tables.c`
- `arch/arm64/kvm/vgic/vgic-irs-v5.c`

### 表外内容

- 还有一些 **单 patch 修复** 未单独成行，例如 7.4 的 `irqchip/gic-v5: Install root IRQ handler last in gicv5_init_common()`、`Fix standalone IRSes OF probe`、DT binding 放宽，以及 7.5 的 pKVM 相关补丁（如向 protected VM 暴露 GICv3 CPU interface）。
- 7.4 及以前条目以 mainline release/merge commit 为准；7.5 条目来自 7.5-rc1 的 KVM/irq pull（2026-12）；未合入条目按截至 2026-12-29 的邮件列表状态判断，后续可能变化。

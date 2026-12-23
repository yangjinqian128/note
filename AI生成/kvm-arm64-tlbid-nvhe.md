# KVM/arm64 TLBID 使能时 nVHE 启动卡死：陷阱落在宿主头上，hyp-stub 只会"原路退回"

> 基准代码：OLK-6.6（/home/code/kernel，分支 fix/kvm-arm64-tallint），所有 file:line 于 2026-12-23 核实。
> 同一特性在 atomgit 主线移植分支 v7.4-rc7-20-g477dfa19bd3bc 上存在同名系列提交（如 477dfa19bd3bc "KVM: arm64: Fix vTLBID rebase fallout in arm.c"）；本文以 OLK-6.6 行号为准，未逐行对照移植分支。
> 三个问题：①当前卡死问题及触发原因；②如何显式不支持 nVHE；③若要支持 nVHE 需要改哪些东西。

---

## 第〇章 前置知识

本章先把理解问题所需的四个概念讲清楚。不掌握它们，后面的分析会像天书。

### 0.1 ARM 异常级别：四层楼，上层可以"截胡"下层

ARM CPU 把代码按特权分成四个异常级别（Exception Level），越高越有权：

```
EL3  固件（BIOS/ATF）            ← 机器上电从这里开始
EL2  Hypervisor（虚拟机监控器）
EL1  操作系统内核
EL0  应用程序
```

核心规则：**上层可以给下层设陷阱（trap）**。比如 EL2 可以声明："下面 EL1 执行 TLBI 指令时，先别执行，交给我处理。" EL1 一旦执行该指令，CPU 就"截胡"——不执行它，转而把控制权交给 EL2。EL2 处理完后可以选择模拟这条指令、翻译它、或者拒绝它。

KVM 跑虚拟机，角色分配就是：EL2 = KVM，EL1 = 虚拟机里的内核，EL0 = 虚拟机里的应用。

### 0.2 VHE 与 nVHE：KVM 的两种"排班方式"

**VHE**（Virtualization Host Extensions）：硬件优化，让宿主内核直接跑在 **EL2**，虚拟机跑在 EL1。宿主能直接读写 EL2 寄存器（因为它自己就在 EL2）。

**nVHE**（经典方式）：宿主内核跑在 **EL1**——和虚拟机同级！KVM 的 hypervisor 部分单独待在 EL2。

由此产生两个 nVHE 的"原罪"，后面会反复用到：

1. **宿主碰不了 EL2 的寄存器**（宿主在 EL1，EL1 访问 EL2 寄存器是未定义行为）；
2. **EL2 的一切陷阱手段无法区分宿主和 guest**——陷阱只认"执行级别是 EL1"，而宿主和 guest 都在 EL1，一起被拦。

### 0.3 hyp-stub：EL2 的"临时值班室"

机器上电后，CPU 经 EL3 固件进入内核时**还在 EL2**。nVHE 模式下，内核要降到 EL1 去跑。但 EL2 不能没人：EL1 随时可能有异常（陷阱）飞到 EL2，EL2 必须有一张异常向量表告诉 CPU 去哪处理。而 KVM 要等内核启动到很后期才初始化。

所以内核启动早期在 EL2 放了个**极简替身**：hyp-stub（arch/arm64/kernel/hyp-stub.S）。它只认 4 种 HVC 调用（HVC 可以理解为 EL1 主动打给 EL2 的"电话"）：

```asm
SYM_CODE_START_LOCAL(elx_sync)          // hyp-stub.S:48
	cmp	x0, #HVC_SET_VECTORS        // hyp-stub.S:49  换向量表
	b.ne	1f
	msr	vbar_el2, x1
	b	9f

1:	cmp	x0, #HVC_FINALISE_EL2        // hyp-stub.S:54  最终化 EL2 状态
	b.eq	__finalise_el2

2:	cmp	x0, #HVC_SOFT_RESTART        // hyp-stub.S:57  kexec/重启
	b.ne	3f
	...
	br	x4				// no return

3:	cmp	x0, #HVC_RESET_VECTORS       // hyp-stub.S:65  还原向量表
	beq	9f				// Nothing to reset!

	/* Someone called kvm_call_hyp() against the hyp-stub... */
	mov_q	x0, HVC_STUB_ERR            // hyp-stub.S:69
	eret                                // hyp-stub.S:70  原路退回！
```

**记住它的性格：不报错、不 panic，不认识的异常一律塞个错误码、`eret` 原路退回。**（hyp-stub.S:69-70）这本来是防御"KVM 没上岗就有人误调 hypervisor 功能"的逻辑，但它在本文的卡死问题里扮演了关键角色。

顺带一个重要的先例：hyp-stub 的 `__finalise_el2`（hyp-stub.S:76-77）里已经有一次"清陷阱位"的操作——

```asm
	bic	x1, x1, #HCRX_EL2_TALLINT_MASK	// Don't trap ALLINT   hyp-stub.S:87
```

这说明"硬件复位默认开陷阱、启动时由 EL2 清掉"正是这台机器的设计模式。本文的主角陷阱位恰恰没人想起要清。

KVM 真正初始化时，会打 HVC_SET_VECTORS 电话把 EL2 的向量表换成真正的 hypervisor 代码，hyp-stub 光荣下岗。

### 0.4 TLBID 特性是什么

**TLBID（TLBI Domains，FEAT_TLBID，Armv9.3 引入）**：传统 TLBI（TLB 失效广播）一广播就是全系统所有核，噪音大。TLBID 把 CPU/SMMU 划分成若干"域（domain）"，TLBI 指令可以携带域 ID，**只打给目标域内的核**，减少无谓的 TLB 冲刷（Kconfig 说明见 arch/arm64/Kconfig:2325-2330）。

- **宿主侧用法**：ACPI 表描述域拓扑，`mm/tlbid.c` 解析并维护（`parse_tlbid_topology` mm/tlbid.c:255），TLB 刷新路径按当前进程的 cpumask 挑一个最合适的域（`pick_best_domain` mm/tlbid.c:217），发出带域的 `tlbip` 指令（tlbflush.h:471-479 的 `__tlbip` 宏，域刷新路径 tlbflush.h:631-643）。
- **虚拟化需求**：guest 的域 ID 是"虚拟域"，要翻译成物理域 ID。硬件为此提供了一套 EL2 设施：VTLBID0~3_EL2 翻译寄存器、HCRX_EL2.VTLBIDEn 使能位、以及 **HCR_EL2.TTLB/TTLBIS/TTLBOS 三个陷阱位**（kvm_arm.h:50/54/55，分别对应 bit 25/54/55）。

陷阱位的设计意图：**EL2 需要插手 guest 的 TLBI**，所以硬件允许 EL2 把"EL1 执行 TLBI"设成陷阱。EL2 拦下后有两种玩法：trap-and-emulate（软件模拟），或更优雅的——置 VTLBIDEn=1，硬件自动把 guest 的虚拟域翻译成物理域，guest 的 TLBI **连陷阱都不用走**。KVM 代码选择的是后者（switch.h:260-261）。

注意一个关键事实：**陷阱硬件不认识"宿主/guest"，只认执行级别 EL1**。设计意图是拦 guest，但 nVHE 下宿主也在 EL1——这就是本文一切问题的根源。

---

## 第一章 当前问题及触发原因分析

### 1.1 现象

| 组合 | 结果 |
|---|---|
| BIOS 使能 TLBID + VHE | 启动正常 |
| BIOS 不使能 TLBID + nVHE | 启动正常 |
| **BIOS 使能 TLBID + nVHE** | **OS 启动直接卡死**，还没到启动虚拟机；无报错、无 panic，纯粹冻住 |

### 1.2 从头到尾的时间线（六步）

**第 1 步：固件使能特性，埋下陷阱（EL3）**

BIOS 按配置使能 TLBID。副作用：EL2 的陷阱位 `HCR_EL2.TTLBIS`（kvm_arm.h:54）复位为 1——语义是"EL1 执行的 TLBI 指令，拦到 EL2"。这是刻意设计：特性需要 EL2 虚拟化，硬件默认"拦"，期望 EL2 软件来接管。谁使能特性，谁就得把 EL2 侧配好。

**第 2 步：内核选择 nVHE，降到 EL1，EL2 坐上值班室**

内核在 EL2 接管，选 nVHE：宿主降到 EL1，EL2 放 hyp-stub 值班。此时硬件状态是"陷阱位 = 1"，而**从启动到现在没有任何代码动过它**——stub 只清了 TALLINT（hyp-stub.S:87），KVM 还没初始化。

**第 3 步：宿主在 EL1 发出 TLBI，被拦**

宿主内核在 EL1 正常执行，发出第一条 IS 变体 TLBI（`tlbi ...is`）。陷阱位生效 → 指令不执行，异常飞到 EL2。**这里全是宿主自己的 TLBI，没有任何 guest**——陷阱不认身份，只认级别。

**第 4 步：hyp-stub 不认识，原路退回**

EL2 的 hyp-stub 收到异常：不是它认的 4 种 HVC 之一 → 塞错误码 → `eret` 退回 EL1（hyp-stub.S:69-70）。不打印、不 panic。

**第 5 步：同一条指令无限重试**

EL1 回到刚才那条 TLBI——指令没执行完，继续执行 → 又被拦 → 又退回 → 又执行……无限陷阱循环，CPU 永远停在这条指令上。

**第 6 步：中断关着，无人能救 → 卡死**

宿主 TLB 刷新路径在发指令前就关了本地中断（`flush_tlb_begin` 里 `local_irq_save`，tlbflush.h:191——防止刷新过程被打断造成 TLB 不一致）。中断关着 + 死循环无出口 = OS 彻底冻住。

```
BIOS 使能 TLBID
   │
   ▼
HCR_EL2.TTLBIS = 1（EL1 的 TLBI 会被拦）
   │
   ▼
内核 nVHE：宿主降到 EL1，EL2 坐 hyp-stub 值班室
   │
   ▼
宿主在 EL1 发 TLBI ──被拦──► EL2 hyp-stub：不是 4 种 HVC ──eret──► 回到 EL1
      ▲                                                              │
      └──────────────────── 同一条指令重新执行 ────────────────────────┘
                            （无限循环，且本地中断已关）
```

### 1.3 根因归纳：三处疏漏叠加，缺一个都不会卡死

| # | 疏漏 | 位置 | 说明 |
|---|---|---|---|
| 1 | 固件默认开陷阱 | 硬件复位行为 | 这是**对的**设计（期望 EL2 接管），但意味着 EL2 软件有义务处理 |
| 2 | 内核该处理的没处理 | `cpu_enable_tlbid()` 是空壳 | cpufeature.c:2831-2857：探测函数 `test_has_tlbid`（cpufeature.c:2818-2828）把特性 cap 置上，但启用回调里 VHE/nVHE 两个分支**全是 TODO 注释、一行代码没有**。VHE 分支注释自己写着要"Configure HCRX_EL2 and **HCR_EL2** to enable VTLBID transforms at EL1"——没做 |
| 3 | 值班室把异常变死循环 | hyp-stub 静默 eret | hyp-stub.S:69-70 对未知陷阱"原路退回"，把本该报错的异常变成不可打断的死循环 |

另外，KVM 的 nVHE hyp 初始化写的宿主 HCR 也不含这些位：`HCR_HOST_NVHE_FLAGS = HCR_RW | HCR_API | HCR_APK | HCR_ATA`（kvm_arm.h:108，hyp-init.S:263 使用）——没置 1 是好事，但也说明**没有人显式负责"清掉硬件给的 1"**。

### 1.4 为什么唯独这个组合会死

| 场景 | 为什么没事 |
|---|---|
| TLBID 开 + **VHE** | 宿主在 EL2 跑。TTLBIS 只拦 EL1&0，**拦不到 EL2 上的宿主**——自己拦不到自己。空壳回调的漏洞恰好被 VHE 掩盖 |
| TLBID 关 + **nVHE** | BIOS 不使能 → 陷阱位不生效；且 ID 寄存器字段为 0，`test_has_tlbid` 不通过（它要求 TLBIDIDR_EL1.NOS/NIS > 0，cpufeature.c:2826-2827），`system_supports_tlbid()`（cpufeature.h:938-943）为假，宿主不会发带域指令 |
| TLBID 开 + **nVHE** | 宿主在 EL1 发 TLBI → 被拦 → stub 退回 → 死循环 |

### 1.5 一个待确认的细节：陷阱拦的范围是宽是窄

陷阱到底拦"所有 IS 变体 TLBI"还是"只有带域的 TLBIP"，决定卡死点在哪：

- **证据偏向"宽"**：emulate-nested.c:571-590 把**不带域的普通指令** VMALLE1IS、VAE1IS、VALE1IS 等也映射到 TTLBIS 陷阱位。若如此，卡死发生在启动更早期——宿主在 EL1 的第一条普通 `tlbi ...is` 就挂，与 CONFIG_ARM64_TLBID 开不开都无关；
- **若"窄"**（只拦 TLBIP）：卡死发生在特性 cap 置位之后，宿主第一次走域刷新路径（tlbflush.h:631-643）发 `tlbip` 时才挂。

**判别实验**：BIOS 开 TLBID + nVHE，`CONFIG_ARM64_TLBID=n` 重编内核——还是卡死就是"宽"，能启动就是"窄"。配合卡死现场看 PC 停在 `tlbi ...is` 还是 `tlbip`，两种结论立刻分清。

---

## 第二章 如何不支持 nVHE（显式拒绝方案）

如果业务上没有"nVHE + TLBID"组合的需求，最诚实的做法是显式拒绝。仓库里已有现成先例。

### 2.1 先例：DVMBM 与 IPIV 的门禁

同目录下功能同构的 DVMBM 特性明确拒绝 nVHE（arch/arm64/kvm/hisilicon/hisi_virt.c:241-243）：

```c
	if (!is_kernel_in_hyp_mode()) {
		kvm_info("Hisi dvmbm not supported by KVM nVHE mode\n");
		return false;
	}
```

IPIV 同样如此（hisi_virt.c:191）。照抄即可。

### 2.2 TLBID 需要的门禁位置

TLBID 目前**没有任何 nVHE 检查**，需要补两处：

1. **宿主特性层**：`system_supports_tlbid()`（cpufeature.h:938-943）目前只查 `CONFIG_ARM64_TLBID && SYSINSTR128 && ARM64_HAS_TLBID`。加 `is_kernel_in_hyp_mode()` 后，宿主在 nVHE 下直接不走域刷新路径（tlbflush.h:631-643、694-701 的域分支失效），退化为传统广播 TLBI。
2. **KVM 虚拟化层**：`KVM_CAP_ARM_TLBIDOMAIN` 的广告（arm.c:721-724）与 `kvm_arm_init_tlbidomain` 的初始化（arm.c:336 起）同样加 VHE 判断，guest 侧彻底不暴露 TLBID（guest 可见 ID 寄存器字段被 mask，sys_regs.c:1596-1604）。

### 2.3 关键补充：光门禁可能不够

如果 1.5 的判别实验证明陷阱是"宽"的（拦所有 IS TLBI），那么 **nVHE + BIOS 使能 TLBID 时，即使内核不开 CONFIG_ARM64_TLBID，宿主的第一条普通 `tlbi ...is` 依然会被拦**——门禁只能让内核"不用"这个特性，挡不住硬件"拦"。

此时必须在**启动早期清陷阱位**（这正好是第三章第一步的内容）：hyp-stub 的 `__finalise_el2` 里，像清 TALLINT 那样把 TTLB* 清掉。也就是说：

- 陷阱"窄"：两处门禁即可（第二章 2.2）；
- 陷阱"宽"：门禁 + 启动清位（第二章 2.2 + 第三章 3.2）。

### 2.4 为什么"让 hyp-stub 遇到未知陷阱就 panic"不是方案

把 hyp-stub.S:69-70 的"静默 eret"改成打印 ESR_EL2 再死循环，只能把"无声卡死"变成"可诊断卡死"——**诊断价值有，可用性价值为零**（宿主还是起不来）。它应当作为调试辅助（见 1.5 的判别实验），而不是修复方案。

---

## 第三章 如果支持 nVHE，需要改哪些东西

核心思路一句话：**把陷阱从宿主的路径上拿掉（宿主放行），只在 guest 运行时按需开拦截/翻译。** 分四步。

### 3.1 前提：查硬件手册确认 TTLB* 可写

以下方案成立的前提是 **HCR_EL2.TTLB/TTLBIS/TTLBOS 在 EL2 侧可写 0（放行）**。若手册规定这些位在特性使能时 RES1（只读 1），即 EL1 的 TLBI 必须永远进 EL2，那么 nVHE 下宿主每条 TLBI 都要 EL2 模拟一遍，性能不可接受——基本等于该硬件不支持"nVHE + 宿主 TLBID"，只能回到第二章的拒绝方案。

### 3.2 第一步：hyp-stub finalise_el2 清 TTLB*（解决启动卡死）

学 TALLINT 的现成写法（hyp-stub.S:87），在 `__finalise_el2` 的 `finalise_el2_state` 宏后补：

```asm
	mrs_s	x1, SYS_HCR_EL2
	bic	x1, x1, #(HCR_TTLB | HCR_TTLBIS | HCR_TTLBOS)	// 宿主 TLBI 放行
	msr_s	SYS_HCR_EL2, x1
```

这一步让宿主**从 EL1 的第一条 TLBI 起**就能原生执行（包括带域的 TLBIP），启动卡死消失。`__finalise_el2` 在每颗 CPU 降到 EL1 前都会跑（boot CPU 和 secondaries 都走 el2_setup 路径），一次改动能覆盖所有核。

### 3.3 第二步：实现 cpu_enable_tlbid 的 nVHE 分支（宿主 TLBID 真正可用）

cpufeature.c:2847-2856 的 nVHE TODO 分支写的是宿主自己要配的 **EL1 寄存器**——nVHE 下宿主配 EL1 寄存器没有任何障碍，直接把 TODO 落地：

- 配 `SCTLR2MASK_EL1` 使 `SCTLR2_EL1.TLBOSNIS` 可写；
- 置 `SCTLR2_EL1.TLBOSNIS`，让 EL1 执行的 TLBI *OS* 变体同时覆盖 OS+IS 两个域。

做完 3.2+3.3，宿主侧的 TLBID（ACPI 域拓扑 + tlbflush.h 域定向刷新）在 nVHE 下就通了，**不涉及任何 guest**。

### 3.4 第三步：KVM 侧宿主 HCR 卫生（陷阱永不落在宿主头上）

宿主和 guest 的 HCR_EL2 本来就是分开切换的：

- guest entry 写 `vcpu->arch.hcr_el2`（switch.h:300 附近 `___activate_traps`）；
- guest exit 回宿主写 `HCR_HOST_VHE_FLAGS`（VHE，vhe/switch.c:228）或 `HCR_HOST_NVHE_FLAGS`（nVHE，kvm_arm.h:108、hyp-init.S:263）。

nVHE 的 `HCR_HOST_NVHE_FLAGS` 目前只有 RW|API|APK|ATA，**天然不含 TTLB 位——等于每次退出 guest 都顺手清了**。所以 KVM 起来之后宿主路径其实不会再被拦；要做的只是：确认两条 host-exit 路径都明确不含这些位，加注释防止将来有人往里加。

### 3.5 第四步：guest 的 vTLBID 下沉到 hyp（只有要虚拟化给 guest 才需要）

这一步才是把 TLBID 给 guest 用的改造，本质是解决 nVHE 的"原罪一"（宿主碰不了 EL2 寄存器）。三处：

| 现有代码（宿主上下文，nVHE 下非法） | 改法 |
|---|---|
| `kvm_arm_update_tlbid_map` 直接写 SYS_VTLBID0~3_EL2（arm.c:944 等） | 挪进 hyp：guest entry 切换路径，或 vcpu_load 里走 `kvm_call_hyp`（vcpu_load 在 `get_cpu()` 下执行，满足 nVHE hostcall 的禁抢断/本 CPU 要求；arm.c:1187、1976 有同类用法） |
| `set_tlbididr_trap`/`clear_tlbididr_trap` 直接读写 SYS_HFGRTR2_EL2（arm.c:1007-1009、1147-1149） | 挪进 `__activate_traps_common`/`__deactivate_traps_common`（switch.h，本身在 EL2 跑，VHE/nVHE 共用）。顺手解决"陷阱罩住宿主"问题：TLBIDIDR 陷阱只在 guest 运行时生效 |
| guest entry 置 HCRX_EL2.VTLBIDEn（switch.h:260-261，已有） | 保留即可——它让 guest 的带域 TLBI 走硬件翻译，**连陷阱都不用走**（这是陷阱位的替代方案：要么 trap-and-emulate，要么 VTLBIDEn 硬件翻译，KVM 选后者） |

### 3.6 改动量小结

| 目标 | 需要做的 | 工作量 |
|---|---|---|
| 只让宿主在 nVHE 下能用 TLBID（不虚拟化给 guest） | 3.2（stub 三行汇编）+ 3.3（实现空壳回调）+ 3.4（注释级卫生检查） | 小 |
| 完整支持（含 guest vTLBID） | 上述全部 + 3.5（VTLBIDn 编程、TLBIDIDR 陷阱下沉 hyp） | 中等，模式现成（MPAM 的陷阱切换、kvm_call_hyp 都是模板） |
| 不想支持 | 第二章：两处门禁（学 DVMBM）+ 若陷阱"宽"再补 3.2 的清位 | 一行到三行 |

真机验证清单（无论哪条路）：vCPU 跨 pCPU 迁移时 domain_map 重编程、`KVM_REQ_RELOAD_VTLBID`（arm.c:1130、1640-1641）kick 其他 vCPU 的时序、多 VM 共用 pCPU、CPU 热插拔。

---

## 章末自测题

1. nVHE 与 VHE 的本质区别是什么？为什么同一个"空壳回调"在 VHE 下不暴露问题、在 nVHE 下导致启动卡死？
2. HCR_EL2.TTLBIS 陷阱位拦的对象是谁？它能否区分"宿主"和"guest"？为什么？
3. hyp-stub 是什么？它在启动流程里扮演什么角色？它遇到不认识的异常时做什么？hyp-stub.S 里哪段代码是本文卡死循环的"帮凶"？
4. 简述 BIOS 使能 TLBID + nVHE 启动卡死的六步时间线。三处疏漏各是什么？
5. 如何用 `CONFIG_ARM64_TLBID=n` 重编内核来判别陷阱拦的范围是宽还是窄？两种结果分别说明什么？
6. 若要支持 nVHE + TLBID，四步改造分别解决什么问题？哪一步解决启动卡死、哪一步让宿主 TLBID 可用、哪一步是虚拟化给 guest 的前提？

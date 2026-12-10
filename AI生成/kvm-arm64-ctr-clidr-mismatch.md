# KVM/arm64：改了 CTR_EL0 却没重算 CLIDR_EL1 —— guest 缓存视图自相矛盾

> 基准代码：OLK-6.6（/home/code/kernel，commit 5a6921970e86）；主线对照：/home/code/atomgit/linux（v7.4-rc1）。
> 所有 `file:line` 均已在本机核实。本文区分「代码事实」「原理」「推断」。

## 0. 一页纸结论（大白话）

- **问题**：QEMU 在虚机开机前把 guest 的 CTR_EL0 里 IDC/DIC 清成 0（意思是"你老实做 cache 维护"），但 CLIDR_EL1 是按**宿主机** CTR 在 vCPU reset 时算好、之后不再重算的——两张"体检单"从此矛盾：CTR 说"要维护"，CLIDR 说"不用维护"。
- **后果**：guest 内核自己会"调解"矛盾，按 CLIDR 把 IDC 又提升回 1，QEMU 的保护开关被 guest 自己拨回去，完全失效。当前宿主上无害；**跨异构热迁移**到 IDC=0 的机器后，guest 继续跳过维护，存在数据损坏风险。
- **严重度**：低（无内存安全问题，方向安全——IDC/DIC 只能清零不能置位），但迁移场景可升级。
- **触发条件**：VMM 显式写 CTR_EL0 清 IDC/DIC（迁移兼容/保守配置）。不写则不触发。
- **额外发现**：OLK 有与主线同款的 TID2/TID4 trap 决策（`vcpu_reset_hcr`，kvm_emulate.h:88-94），但只在 vCPU reset 时计算一次，缺少主线 v6.11 的"首 run 前重算"机制（`kvm_calculate_traps`）——EVT 宿主上 INIT 时选了 TID4 的话（TID4 不 trap CTR_EL0），QEMU 随后写的 per-VM CTR 到不了 guest，写入等于白写；非 EVT 宿主选 TID2 则矛盾真实可见。主线同样存在派生不一致，且因首 run 重算，矛盾在主线始终可见（见第 5 章）。

## 1. 前置知识：cache 维护的两张"体检单"

### 1.1 为什么 CPU 需要软件做 cache 维护

CPU 的 L1/L2 缓存是**私有副本**：内存里的数据改了，缓存里的旧副本不会自动消失；缓存里的新数据也可能还没写回内存。多数时候硬件（cache 一致性协议）帮软件兜底，但有两个场景必须软件显式动手：

- **指令与数据一致**：程序把新代码写到内存再跳过去执行，必须先把数据缓存刷到统一点（PoU，Point of Unification），再让指令缓存失效，否则 CPU 可能执行到旧指令。
- **DMA/异构设备**：外设读内存前，软件要把数据缓存刷到一致性点（PoC，Point of Coherency）。

这类操作统称 cache maintenance（缓存维护），对应 arm64 的 `dc cvau`（刷到 PoU）、`dc civac`（刷到 PoC）、`ic ivau` 等指令。

### 1.2 CTR_EL0：CPU 的缓存"体检单"

CTR_EL0（Cache Type Register）描述缓存的**行为属性**，guest 内核据此决定怎么做维护。关键位：

| 字段 | 含义 |
|---|---|
| IDC | 硬件保证指令-数据一致性，**不需要** clean to PoU（为 1 时可跳过维护） |
| DIC | 不需要 invalidate icache to PoU |
| DminLine / IminLine | D/I 缓存行大小（维护指令按行遍历用） |
| L1Ip | L1 指令缓存的索引策略（VIPT/PIPT） |

Linux 内核读 CTR_EL0 决定维护策略：例如 `ARM64_HAS_CACHE_IDC` cpucap 置位时，`__clean_dcache_area_pou()`、`dcache_clean_pou()` 等被 alternatives 机制直接补丁成"只做 dsb 就返回"（arch/arm64/mm/cache.S:29、cache.S:126）。

### 1.3 CLIDR_EL1：缓存层级"地图"，由 CTR 派生

CLIDR_EL1（Cache Level ID Register）描述缓存的**拓扑**：哪一层是什么类型（数据/指令/统一）、干净到哪一层（LoUU/LoUIS）、一致性覆盖到哪一层（LoC）。

关键点：**CLIDR 的内容与 CTR 的 IDC/DIC 强耦合**。CTR.IDC=1（不用做维护）时，CLIDR 的 LoUU/LoUIS 应当为 0——即"不需要干净到 PoU 的层级"这种形状：

```c
/* arch/arm64/kvm/sys_regs.c:2128-2149（reset_clidr 的 IDC 分支） */
if ((ctr_el0 & CTR_EL0_IDC)) {
    loc = (ctr_el0 & CTR_EL0_DIC) ? 1 : 2;
    clidr = CACHE_TYPE_UNIFIED << CLIDR_CTYPE_SHIFT(loc);  /* LoUU=0、LoUIS=0 */
} else {
    loc = 1;
    clidr = 1 << CLIDR_LOUU_SHIFT;                          /* LoUU=1 */
    clidr |= 1 << CLIDR_LOUIS_SHIFT;                        /* LoUIS=1 */
    clidr |= CACHE_TYPE_DATA << CLIDR_CTYPE_SHIFT(1);
}
```

也就是说：**CLIDR 的"形状"取决于 CTR 的 IDC/DIC**。这是本文问题成立的物理基础。

### 1.4 guest 内核会"调解"两张单子的矛盾

Linux 有一条历史启发式：如果 CTR.IDC=0（说"要维护"），但 CLIDR 长得像"不用维护"（LoC==0，或 LoUU==LoUIS==0），就把**有效 IDC 提升回 1**——因为某些 CPU 的 CLIDR 就是这么"暗示"的：

```c
/* arch/arm64/include/asm/cache.h:127-140 */
static inline u32 __attribute_const__ read_cpuid_effective_cachetype(void)
{
	u32 ctr = read_cpuid_cachetype();
	...
	if (!(ctr & BIT(CTR_EL0_IDC_SHIFT))) {
		u64 clidr = read_sysreg(clidr_el1);

		if (CLIDR_LOC(clidr) == 0 ||
		    (CLIDR_LOUIS(clidr) == 0 && CLIDR_LOUU(clidr) == 0))
			ctr |= BIT(CTR_EL0_IDC_SHIFT);   /* 提升！ */
	}
	return ctr;
}
```

这条启发式在**宿主**内核里是用来"发现"实际有 IDC 能力的 CPU 的；但它在 **guest 里同样生效**——这正是第 4 章影响链的支点。

## 2. 虚拟化层怎么处理这两个寄存器

### 2.1 KVM 编造 CLIDR：reset_clidr 的由来

物理 CLIDR 的值**会随物理 CPU 变化**（big.LITTLE 异构机），guest 在不同物理 CPU 间漂移时若直读物理寄存器，看到的地图会跳变。所以主线 v6.3（commit `7af0c2534f4c5` "KVM: arm64: Normalize cache configuration"）引入 `reset_clidr()`：按**宿主机 sanitised CTR** 编造一个稳定的 CLIDR 存进 vCPU 的寄存器槽，guest 读 CLIDR_EL1（被 trap 时）由 `access_clidr` 返回这个槽里的值（OLK：arch/arm64/kvm/sys_regs.c:2108-2116、2122-2172）。

当时 CTR_EL0 还不能由用户态改，读宿主机 CTR 来派生是**正确**的——guest 看到的 CTR 就是宿主机的 CTR。

### 2.2 CLIDR 在 vCPU INIT 时"定格"

CLIDR_EL1 是 per-vCPU 寄存器，`.reset = reset_clidr`。vCPU reset（KVM_ARM_VCPU_INIT，或首 run 前的惰性 init）时 `kvm_reset_sys_regs()` 遍历 sys_reg 表调用 reset 函数，而 per-vCPU 路径有"只初始化一次"的守卫：

```c
/* arch/arm64/kvm/sys_regs.c:4077-4084 */
static void reset_vcpu_ftr_id_reg(struct kvm_vcpu *vcpu, const struct sys_reg_desc *reg)
{
	if (kvm_vcpu_initialized(vcpu))
		return;
	reg->reset(vcpu, reg);
}
```

**代码事实**：CLIDR_EL1 的值在 vCPU INIT 时按宿主机 CTR 算好，此后 reset 流程不会再碰它。

### 2.3 CTR_EL0 变成 per-VM 可写，写入窗口恰好是 INIT 之后

OLK 把 CTR_EL0 设成 per-VM 可写 ID 寄存器：

```c
/* arch/arm64/kvm/sys_regs.c:3041-3045 */
ID_WRITABLE(CTR_EL0, CTR_EL0_DIC_MASK |
		     CTR_EL0_IDC_MASK |
		     CTR_EL0_DminLine_MASK |
		     CTR_EL0_L1Ip_MASK |
		     CTR_EL0_IminLine_MASK),
```

写路径 `set_id_reg`（sys_regs.c:2032-2071）：首 run 后写入返回 -EBUSY；首 run 前经 `arm64_check_features` 逐字段校验后存入 `kvm->arch.id_regs[]`（per-VM 数组）。guest 读 CTR_EL0 由 `access_ctr`（sys_regs.c:2098-2106）返回 per-VM 值。

**写入窗口只有一段**：INIT 之前写会被 `reset_vm_ftr_id_reg`（sys_regs.c:4066-4075）在 INIT 时用 reset 值覆盖（白写）；首 run 之后写被 -EBUSY 拒绝。所以任何"写成功"的 CTR 写入，都发生在 **CLIDR 已经定格之后**——这就是问题的时序根源。

**校验只能清零不能置位**：`arm64_check_features`（sys_regs.c:1477-1518）以宿主机 sanitised 值为上限，IDC/DIC 在特性表里是 `FTR_LOWER_SAFE`（arch/arm64/kernel/cpufeature.c:490-491），所以用户态**只能清 IDC/DIC、不能置位**。方向安全，是"低危"评级的重要依据。

**为什么要允许清 IDC/DIC**：热迁移兼容。源宿主有 IDC（guest 可跳过维护），目标宿主可能没有——若 guest 在源机养成了"不维护"的习惯，迁过去就危险。VMM 提前统一清成 0，逼 guest 一直做维护，迁到哪都安全。用户态的 QEMU 分支确实支持这么做（/home/code/qemu/target/arm/cpu-sysreg-properties.c:659-669 为 CTR_EL0 的 IDC/DIC 等字段生成可写属性，kvm64.c:994 在 vcpu init 阶段写回 KVM）。

## 3. 问题：写 CTR 不重算 CLIDR

### 3.1 时序

```
KVM_ARM_VCPU_INIT
    └─ kvm_reset_sys_regs()
         ├─ CLIDR_EL1.reset = reset_clidr()   ← 按【宿主机】CTR 算好，定格
         └─ CTR_EL0   .reset = host sanitised → 写入 per-VM 数组
QEMU: KVM_SET_ONE_REG(CTR_EL0, IDC=0, DIC=0)
    └─ set_id_reg → arm64_check_features ✓ → kvm_set_vm_id_reg()   ← 只落库，不碰 CLIDR
guest: mrs CTR_EL0   → access_ctr   → per-VM 值（IDC=0，"要维护"）
guest: mrs CLIDR_EL1 → access_clidr → INIT 定格值（LoUU=LoUIS=0，"不用维护"）
                                     ↑ 矛盾
```

### 3.2 为什么 set 时的校验防不住

两个 set 路径的校验是**单寄存器合法性**校验，互相不看对方：

| 写入 | 校验函数 | 校验对象 | 触碰 CLIDR？ |
|---|---|---|---|
| CTR_EL0 | `set_id_reg` → `arm64_check_features` | CTR 值 vs 宿主机 CTR 上限 | ❌ |
| CLIDR_EL1 | `set_clidr` | CLIDR 值 vs 宿主机 CTR（RES0 + IDC 形状） | — |

而问题场景里 QEMU **只写 CTR、从不写 CLIDR**——guest 看到的 CLIDR 是 reset 的**默认派生值**，不是任何一次 set 的结果，`set_clidr` 一次都不会执行。校验只能回答"这个值合不合法"，回答不了"另一个寄存器的缓存派生值还跟不跟得上"——只有重算能解决。

### 3.3 数值实例

宿主机 IDC=1、DIC=1：

1. INIT：`reset_clidr` → `clidr = unified@LoC=1`，LoUU=0、LoUIS=0，定格；
2. QEMU 写 CTR：清 IDC/DIC → 校验通过（清零是 safe 方向）→ 落库；
3. guest 读：CTR_EL0.IDC=0（"clean-to-PoU 需要做"）；CLIDR_EL1.LoUU=LoUIS=0（"不需要"）。

## 4. 影响链：QEMU 的保护开关被 guest 内核自己拨回去

### 4.1 guest 内核的"自我调解"（本树代码，guest 与宿主同源）

```
guest 开机
 ├─ cpuinfo.c:321  info->reg_ctr = read_cpuid_effective_cachetype()
 │     读 CTR(IDC=0) → 读 CLIDR(LoUU=LoUIS=0) → 启发式命中 → 有效 IDC 提升为 1
 ├─ cpufeature.c:1137  init_cpu_ftr_reg(SYS_CTR_EL0, reg_ctr)
 │     → arm64_ftr_reg_ctrel0.sys_val.IDC = 1
 ├─ cpufeature.c:1715-1724  has_cache_idc（SCOPE_SYSTEM 读 sys_val）→ 通过
 │     → ARM64_HAS_CACHE_IDC cpucap 置位
 └─ alternatives 打补丁：
       cache.S:29   caches_clean_inval_pou_macro：IDC 分支 → 跳过 dc cvau，只 dsb
       cache.S:126  dcache_clean_pou：IDC 分支 → 只 dsb + ret（CPU suspend/PSCI 路径）
```

**结果**：guest 实际行为 = "有 IDC 的机器"，clean-to-PoU 全部跳过。QEMU 清 IDC 想强制保守维护，被过期 CLIDR 完全击穿。

### 4.2 后果分级

| 场景 | 后果 |
|---|---|
| 当前宿主（真有 IDC） | **无害**——跳过维护物理上安全 |
| guest /sys 缓存拓扑 | cacheinfo.c:24-50 按 CLIDR 报拓扑：只报一层"L1 unified"、无 I/D 分离，与自身 CTR 矛盾；lscpu/lstopo 显示怪异（纯展示层） |
| **跨异构热迁移**（清 IDC 的动机所在） | cpucap 是 guest 启动时定死的，CLIDR 值随虚机状态一起迁走；迁到 IDC=0 的机器后 guest 继续跳过维护 → **潜在数据损坏**。这是唯一能升级为真问题的路径 |

### 4.3 DIC 侧不受影响

提升启发式（cache.h:133）只在 `CTR.IDC==0` 时触发、且只动 IDC 位；DIC=0 保持 → icache 维护照做（cache.S:37-40 的 DIC 分支）。QEMU 清 DIC 的意图是达成的，影响集中在 IDC 一条链 + cacheinfo。

## 5. OLK 与主线的差异（多代码库对照）

### 5.1 主线同样存在"派生不一致"

- 主线 v6.13 起 CTR_EL0 同样用户态可写：commit `e9b57d7f9740d` "KVM: arm64: Make L1Ip feature in CTR_EL0 writable from userspace"（作者 Shameer Kolothum，华为）。`set_ctr_el0`（atomgit sys_regs.c:2449）只对 L1Ip 加 VIPT/PIPT 门禁，IDC/DIC 走通用 safe-value 校验、**清零放行**。OLK 的 `ID_WRITABLE(CTR_EL0, ...)` 即此工作的同源回移。
- 主线的 `reset_clidr`/`set_clidr`（v6.3 引入，commit `7af0c2534f4c5`）至今仍读宿主机 sanitised CTR，**从未随 CTR 可写化更新**（atomgit sys_regs.c:2593、2647）。截至 v7.4-rc1 无修复提交。
- **推断**：主线同样存在本文描述的不一致，且因为 trap 完备（见下），矛盾在主线是真实 guest 可见的。

### 5.2 OLK 特有：TID2/TID4 决策只在 reset 时算，缺首 run 重算

- HCR_EL2.TID2 是 trap CTR_EL0/CCSIDR2_EL1/CLIDR_EL1/CSSELR_EL1 的位（arch/arm64/include/asm/kvm_arm.h:95 注释）；TID4（FEAT_EVT）trap CCSIDR/CCSIDR2/CLIDR 但**不 trap CTR_EL0**。
- OLK 有与主线 `vcpu_set_hcr` 相同的决策逻辑：`vcpu_reset_hcr`（arch/arm64/include/asm/kvm_emulate.h:88-94）——per-VM CTR == 宿主且 EVT 可用 → TID4，否则 → TID2。
- **差异在调用时机**：OLK 只在 `kvm_reset_vcpu`（arm.c:2300）即 INIT 时算一次；主线 v6.11（commit `f1ff3fc5209a1`）把 trap 计算拆成 `kvm_calculate_traps()`，在首 run 路径（atomgit arm.c:1094，`kvm_vcpu_finalize_sys_regs` 之后）**重算**——QEMU 写入的 per-VM CTR 能反映到 trap 选择。
- **推论**：OLK 上 QEMU 清 IDC/DIC 后（INIT 之后、首 run 之前）：
  - 非 EVT 宿主（INIT 选了 TID2）：CTR_EL0 一直 trap → guest 看到 IDC=0 + 过期 CLIDR → **矛盾真实可见**（报告场景成立）；
  - EVT 宿主（INIT 选了 TID4）：TID4 不 trap CTR_EL0 → guest 直读物理 CTR（IDC=1）+ 被 trap 的编造 CLIDR → 内部自洽，但 **QEMU 的写入对 guest 不可见**（写了个寂寞）。

| | 主线 v6.13+ | OLK-6.6（非 EVT 宿主） | OLK-6.6（EVT 宿主） |
|---|---|---|---|
| 写 per-VM CTR（清 IDC/DIC） | 合法落库 | 合法落库 | 合法落库 |
| guest 读 CTR_EL0 | 首 run 重算后 TID2 → 看到 IDC=0 | TID2 → 看到 IDC=0 | TID4 → **直读物理，看不到写入** |
| guest 读 CLIDR_EL1 | trap → 宿主派生 LoUU=LoUIS=0 | trap → 宿主派生 LoUU=LoUIS=0 | trap → 宿主派生 LoUU=LoUIS=0 |
| 结果 | 矛盾可见，影响链成立 | 矛盾可见，影响链成立 | 写入无效（无矛盾） |

## 6. 修复方向

**主体是"重算"，不是"加校验"**。完整方案四个点：

1. **`reset_clidr`/`set_clidr` 换源**：`read_sanitised_ftr_reg(SYS_CTR_EL0)` → `kvm_read_vm_id_reg(vcpu->kvm, SYS_CTR_EL0)`。
2. **reset 循环改两趟**：CLIDR_EL1 在 sys_reg 表里排在 CTR_EL0 **之前**（sys_regs.c:3033 vs 3041），直接换源会让首次 INIT 读到全 0 的 per-VM CTR。需先跑一趟初始化所有 `is_vm_ftr_id_reg`（含 CTR_EL0），再跑 per-vCPU 寄存器。
3. **写 CTR 成功后同步重算**：`set_id_reg` 落库后对已 INIT 的 vCPU 重跑 `reset_clidr`（config_lock 已持有），否则多 vCPU 场景里早 INIT 的 vCPU 永远持有旧 CLIDR。
4. **`set_clidr` 校验也换源**：否则 VMM 清 IDC 后仍能手写 IDC 风格 CLIDR（LoUU=LoUIS=0）通过校验，从后门重新制造不一致。

附带两点：`reset_clidr` 换源后，`set_clidr` 的 `idc` 判断（`!CLIDR_LOC(val) || (!CLIDR_LOUIS(val) && !CLIDR_LOUU(val))`，sys_regs.c:2178）与宿主内核 cache.h:134 的启发式同源，换源后语义自然对齐；OLK 另需回移主线 `kvm_calculate_traps` 的"首 run 重算"机制（至少 vcpu_set_hcr 部分），否则 EVT 宿主上 TID4 不 trap CTR_EL0，修了派生、guest 依然看不到 QEMU 写入的 CTR。

**上游化建议**：主线上这条链路真能触发（trap 完备），修复 patch 可上报 kvmarm 列表；可写 CTR 的原始作者是华为（Shameer Kolothum），内部跟进路径顺。

## 7. 附：问题全景

```
宿主机 CTR (IDC=1, DIC=1)
   │  INIT 时派生一次                    QEMU 写 per-VM CTR (IDC=0, DIC=0)
   ▼                                        ▼
CLIDR_EL1 (vCPU 槽, LoUU=LoUIS=0)      kvm->arch.id_regs[CTR]
   │  "不用维护"                            │  "要维护"
   └─────────────── guest 视角自相矛盾 ──────┘
                        │
              guest 内核 read_cpuid_effective_cachetype()
                        │  CLIDR 形状 → 有效 IDC 提升回 1
                        ▼
              ARM64_HAS_CACHE_IDC 置位 → 维护被 alternatives 跳过
                        │
        当前宿主: 无害 │ 跨异构迁移: 潜在数据损坏
```

## 自测题

1. CLIDR_EL1 的哪几个字段决定"是否需要 clean-to-PoU"？IDC=1 时它们应是什么形状？
2. 为什么"写 CTR 前先校验"防不住这个不一致？校验能回答什么问题、不能回答什么问题？
3. "guest 能否看到 per-VM CTR"由哪个 HCR 位决定？OLK 与主线各自在什么时机计算这个 trap？为什么 EVT 宿主上时机差异会导致 QEMU 的写入不可见？

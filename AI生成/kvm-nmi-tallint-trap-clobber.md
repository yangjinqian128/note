# KVM/arm64 FEAT_NMI 隐藏缺陷：TALLINT trap 被整寄存器回写抹掉，host 现场保存被污染

> 基准代码：OLK-6.6（commit 5a6921970e86），所有 file:line 已核实；主线对照 v7.4-rc1。
> 两个独立缺陷：缺陷一影响所有 FEAT_NMI 硬件上的 guest 功能语义；缺陷二在 nVHE + host 启用 NMI 时危及 host 稳定性。

## 1. 结论速览

| 缺陷 | 现象 | 影响面 |
|---|---|---|
| 一：trap 锁被抹掉 | 进 guest 时先打开 HCRX_EL2.TALLINT，随后 HCX 块整寄存器回写把它覆盖 | VHE/nVHE 都中招：guest 可原生执行 ALLINT，`undef_access` 成死代码，隐藏承诺被绕过 |
| 二：host 现场存晚了 | 保存 host HCRX 的动作在开锁之后，保存值带 TALLINT=1；退出时原样还给 host | 仅 nVHE：host 自己执行 ALLINT 时被 trap 到 EL2，落入 `default: BUG()` |

## 2. 前置知识

### 2.1 FEAT_NMI 与 ALLINT

ARM v8.8 引入 FEAT_NMI：PSTATE 里多了一个 ALLINT 位。置 1 后，**所有**物理中断——普通 IRQ、FIQ、NMI——一律屏蔽（硬件级"一键静音"）。软件用三条指令操作它：`ALLINT`（读写该位）、`ALLINT_SET`（置 1）、`ALLINT_CLR`（清 0）。

### 2.2 KVM 想"隐藏"它：撒谎 + 上锁

KVM 目前不给 guest 开放 FEAT_NMI（vGIC 的 NMI 支持未就绪）。隐藏一个 CPU 特性要做两件事：

1. **撒谎**：ID_AA64PFR1_EL1.NMI 字段向 guest 报 0——`sys_regs.c:1562` 按 `kvm->arch.pfr1_nmi` 生成（该值由 userspace 协商，默认 0，`sys_regs.c:1987`）。
2. **上锁**：光撒谎不够，硬件真的支持 ALLINT，guest 耍赖执行照样成功。所以 KVM 打开 **HCRX_EL2.TALLINT**：guest 在 EL1 执行 ALLINT 类指令时被截获（trap）到 EL2，KVM 注入 UNDEF，装作指令不存在。`sys_regs.c:2595-2596、2903` 三个 ALLINT 的 `undef_access` 表项就是这套处置流程。

一句话：**TALLINT 是那把锁，undef_access 是锁背后的处置流程。**

### 2.3 进出 guest 的"现场保存/恢复"

HCRX_EL2 是 EL2 的系统寄存器，guest 运行期间 KVM 把它改成 guest 需要的值；切回 host 前必须恢复 host 自己的值。KVM 的规矩：**进 guest 时把 host 现值存进 host_ctxt（`switch.h:262`），出 guest 时原样写回（`switch.h:287`）**。规矩本身没毛病，毛病出在"存的时机"。

### 2.4 VHE 与 nVHE

- **VHE**：host 跑在 EL2，guest 在 EL1。HCRX_EL2 只约束 EL1，管不到 EL2 上的 host——host 侧永远安全。
- **nVHE**：host 跑在 EL1，hypervisor 在 EL2。HCRX_EL2 **直接约束 host 自己**。缺陷二只在这条路上伤人。

## 3. 缺陷一：锁开了，然后整本账被重抄

### 3.1 时间线（进 guest，`__activate_traps_common`）

```
switch.h:231   if (ARM64_HAS_NMI && !pfr1_nmi)
switch.h:233       sysreg_clear_set_s(SYS_HCRX_EL2, 0, TALLINT)   ← 开锁（RMW 只动一位）
switch.h:238   if (ARM64_HAS_HCX) {
switch.h:239       u64 hcrx = HCRX_GUEST_FLAGS;                   ← 草稿里没有 TALLINT
switch.h:249-261   hcrx |= EnALS / EnASR / FPMR / VTLBID ...      ← 也没有
switch.h:262       host_ctxt.HCRX = 读当前 HCRX;                  ← 现场保存（此时锁是开的！）
switch.h:263       write_sysreg_s(hcrx, SYS_HCRX_EL2);            ← 整寄存器覆盖，锁没了
               }
```

`HCRX_GUEST_FLAGS`（`kvm_arm.h:112`）只有 `SMPME | TCR2En`，后面追加的位也不含 TALLINT。第 263 行把整个寄存器写成这份草稿，第 233 行刚打开的那一位被抹掉。

这段为什么必然执行？FEAT_NMI 是 v8.8 特性，而 HCX（HCRX_EL2 寄存器本身）自 v8.7 起强制存在——能谈 NMI 的 CPU 必然进 HCX 块。

### 3.2 后果

guest 在 EL1 执行 ALLINT 类指令**不再被截获**，硬件直接放行：

- `sys_regs.c` 里三个 ALLINT 的 `undef_access` 表项成为死代码；
- guest 自由读写 ALLINT 状态，而 ID 寄存器却告诉它"你没这功能"——隐藏承诺被绕过（门禁说"此门禁止通行"，但门根本不上锁）。

边界：ALLINT 是 guest 自己的状态，绕过隐藏**不会**造成跨 guest 信息泄露，性质是"功能契约失效 + 死代码"。

## 4. 缺陷二：现场存晚了，锁留给 host

### 4.1 时间线（出 guest，`__deactivate_traps_common`）

```
switch.h:276   if (ARM64_HAS_NMI && !pfr1_nmi)
switch.h:278       sysreg_clear_set_s(SYS_HCRX_EL2, TALLINT, 0)  ← 关锁（guest 现值里锁本来就是 0，no-op）
switch.h:286   if (ARM64_HAS_HCX)
switch.h:287       write_sysreg_s(host_ctxt.HCRX, SYS_HCRX_EL2)  ← 还现场：把 TALLINT=1 写回 host！
```

根源在 3.1 的第 262 行：**保存发生在开锁之后**，存进 host_ctxt 的值带着 TALLINT=1。退出时第 287 行"原样归还"，把锁留在了 host 自己的 HCRX 里。第 278 行的"关锁"作用在 guest 现值上，救不了。

### 4.2 后果链（仅 nVHE + host 启用 NMI）

1. host 在 EL1 执行 ALLINT_SET——这是常态：`system_uses_nmi()` 成立时（`cpufeature.h:903`：CONFIG_ARM64_NMI + ARM64_USES_NMI + 非优先级掩码模式），每次 EL1 异常入口的 `local_daif_mask()`（`entry-common.c:134、163、492-540`）都调 `_allint_set()`（`nmi.h:27`，真实执行 ALLINT_SET 指令）；
2. TALLINT=1 时该指令被截获到 EL2。nVHE 下 host 期间 VBAR_EL2 指向 `__kvm_hyp_host_vector`（`nvhe/switch.c:112`），其 `host_el1_sync_vect` 只认 HVC（`host.S:171-181`），sysreg trap 落入 `__host_exit` 异常退出路径；
3. EL2 侧 `handle_trap()`（`hyp-main.c:418`）只处理 HVC/SMC/SVE/内存 abort，**其余 EC 一律 `default: BUG()`**。

即：guest 跑过一次之后，host 下一次中断入口就可能把自己 trap 进 EL2 的 BUG()。boot 代码的意图是明确的——`hyp-stub.S:87` 有注释 `// Don't trap ALLINT`，host HCRX 初始化（`el2_setup.h:29-43`）也不含 TALLINT。

## 5. 触发条件汇总

| 缺陷 | 硬件 | 模式 | 其他条件 |
|---|---|---|---|
| 一：trap 被抹掉 | 带 FEAT_NMI（v8.8+） | VHE / nVHE 均可 | guest 未申请 NMI（pfr1_nmi=0，默认） |
| 二：host 残留锁 | 带 FEAT_NMI | 仅 nVHE | host 启用 NMI（ARM64_USES_NMI） |

## 6. 出处与主线对比

- OLK 来源：`032d8169dbdc`（"KVM: arm64: Hide FEAT_NMI from guests"，backport 自 Mark Brown 2022 年 out-of-tree `arm64-nmi` 分支）+ `e2895896e01f`（加 pfr1_nmi 条件）。
- 主线（v7.4-rc1）**没有**这段 trap 逻辑：KVM switch 路径不设 TALLINT，只在 `config.c:967` 把 HCRX_EL2.TALLINT 挂进 FEAT_NMI 门控（用于嵌套虚拟化下过滤 guest hypervisor 写虚拟 HCRX）。问题仅存在于这条 backport 线。

## 7. 修复方案

https://lore.kernel.org/linux-efi/20260703100135.2512312-12-ruanjinjie@huawei.com/

把 TALLINT 折进 `hcrx` 草稿统一回写，并把 host 现场保存挪到任何 HCRX 修改之前：

```c
/* switch.h __activate_traps_common */
if (cpus_have_final_cap(ARM64_HAS_HCX)) {
        u64 hcrx = HCRX_GUEST_FLAGS;
        if (cpus_have_final_cap(ARM64_HAS_NMI) &&
            !kern_hyp_va(vcpu->kvm)->arch.pfr1_nmi)
                hcrx |= HCRX_EL2_TALLINT;              /* 折进来，不再单独 RMW */
        if (vcpu_has_nv(vcpu) && !is_hyp_ctxt(vcpu)) { ... }
        ...
        ctxt_sys_reg(hctxt, HCRX_EL2) = read_sysreg_s(SYS_HCRX_EL2);  /* 保存必须先于写 */
        write_sysreg_s(hcrx, SYS_HCRX_EL2);
}
```

并删除 `switch.h:231-233` 的独立 RMW。两个缺陷同时闭环：guest 运行期间 TALLINT=1（trap 生效）；保存值是开锁前的干净值（host 归还无损）。deactivate 侧现有顺序（先清后恢复，`switch.h:278、287`）在保存值干净后天然正确，无需改动。

## 8. 自测

1. 为什么"能谈 NMI 的 CPU 必然执行 HCX 块"？这如何保证缺陷一必然触发？
2. 缺陷二的保存污染为什么只在 nVHE 伤人，VHE 下 host 为何无感？
3. 修复方案里为什么必须把"保存"挪到"写"之前，而不能只把 TALLINT 折进 hcrx？

<details>
<summary>答案</summary>

1. FEAT_NMI 是 v8.8 特性，HCX（HCRX_EL2）自 v8.7 起强制存在，因此 NMI 硬件上 ARM64_HAS_HCX 必然成立，整寄存器回写必然执行并抹掉 TALLINT。
2. VHE 下 host 运行在 EL2，而 HCRX_EL2 只约束 EL1 的执行——锁对 EL2 上的 host 不生效；nVHE 下 host 在 EL1，正是 HCRX 的管辖范围。
3. 只折进 hcrx 而不挪保存的话，第 262 行存进 host_ctxt 的仍是 TALLINT=1 的脏值（保存时锁已开），退出归还后 host 依旧残留锁，缺陷二照旧。
</details>

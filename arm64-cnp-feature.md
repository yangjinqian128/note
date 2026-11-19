# arm64 CNP（Common Not Private）特性解析

> **一句话**：CNP 是 ARMv8.2 的 TLB 条目"合租"机制——`TTBR0_EL1.CnP` 与 `TTBR1_EL1.CnP` 都置 1 时，EL1&0 翻译区的**全局（nG=0）TLB 条目**从 Private（绑定来源 TTBR）改为 Common（不绑定来源），允许**两个半区共用同一条目**，把"同一翻译因来源不同占两份"合并成一份，内核全局映射的 TLB 等效容量翻倍。
> 与 KVM/direct_tlbi 的关系：**正交**——KVM 的刷全是 VMID/IPA 粒度，Common 条目仍带 VMID/ASID 标签，全 VMID 刷必覆盖；CNP 只改 S1 半区共享语义，对 KVM 的 S2 刷零影响。
> 内核：openEuler OLK-6.6。行号取自 `/home/code/kernel` 工作树。

---

## 1. 原理：TLB 条目怎么打标签，CNP 改了什么

TLB 是翻译缓存，每条目带标签：VA（部分）+ **ASID**（哪个进程）+ **来源 TTBR**（0/1）+ **nG**（全局/进程私有）。查询必须全部对上才命中。

**同一个 VA 数字，来自 TTBR0 和 TTBR1 是两个完全不同的翻译**（用户半区 vs 内核半区）。所以默认条目是 Private（P）：

```
TTBR0 walk 缓存的条目 ──只有 TTBR0 查找能命中──
TTBR1 walk 缓存的条目 ──只有 TTBR1 查找能命中──
```

哪怕两者翻译的是**同一个物理页、同一个 VA**（内核半区里映射的用户页别名、低半区内核镜像别名等），也要占**两个 TLB 槽位**——TLB 稀缺资源被成对浪费，逐出压力翻倍，walk 次数上升。

CNP 的解法：CnP 位是软件给硬件的承诺——"我的两个半区里的**全局映射是同一套翻译，可以共用**"。于是这些条目标记从 P 改为 **C（Common）**：

```
Common 条目 ──TTBR0 查找能命中，TTBR1 查找也能命中──
```

同一翻译只占一个槽位 → 全局映射等效 TLB 容量翻倍 → 命中率上升。

**为什么只共享全局映射**：用户进程映射是 nG=1 的（per-ASID，不同进程同 VA 指向不同 PA），本来就不串。只有 nG=0 的全局映射在两个半区里稳定一致，才允许共用。

## 2. 架构细节与约束

| 项 | 内容 |
|---|---|
| 使能条件 | `TTBR0_EL1.CnP == TTBR1_EL1.CnP == 1`，对 EL1&0 翻译区生效 |
| 共享范围 | 仅 nG=0（全局）条目；同 ASID、同 VA |
| 软件承诺 | 两个半区该 VA 的映射必须真的一致（同 PA、同权限） |
| 失效语义 | 条目"忘记"来源 TTBR → 架构规定：**按 VA 的 TLBI 对 Common 条目不论指定哪个半区都会命中**（防漏刷） |
| **KPTI 互斥** | Common 条目让内核 walk 缓存的条目能被用户半区查找命中 → **击穿 KPTI 的 TTBR0/TTBR1 隔离**。所以 CNP 只在关 KPTI 时才可用（大核服务器关 KPTI 提性能，正好开 CNP） |
| kdump 限制 | kdump 内核不开——卡死的 crash kernel CPU 上的 Common 条目语义无法保证 |

## 3. Linux 侧启用路径（OLK-6.6）

**Kconfig**（`arch/arm64/Kconfig:2119`）：

```c
config ARM64_CNP
	bool "Enable support for Common Not Private (CNP) translations"
	default y
	depends on ARM64_PAN || !ARM64_SW_TTBR0_PAN
```

**能力判定** `has_useable_cnp`（`arch/arm64/kernel/cpufeature.c:1641`）四道闸：

```c
if (is_kdump_kernel())				/* ① kdump 不开 */
	return false;
if (cpus_have_const_cap(ARM64_WORKAROUND_NVIDIA_CARMEL_CNP))	/* ② Carmel errata */
	return false;
if (cpus_have_const_cap(ARM64_WORKAROUND_HISILICON_ERRATUM_162100125))	/* ③ 华为 errata */
	return false;
return has_cpuid_feature(entry, scope);		/* ④ 硬件有 CnP */
```

**③ 华为平台关键点**：`HISILICON_ERRATUM_162100125`（`arch/arm64/kernel/cpu_errata.c:117-124`）——**HiSilicon LinxCore 9100 r0p0 的 CNP 硬件 errata**，`supports_cnp()` 命中即禁用。即最新一代核上 CNP 开不起来，老核（Kunpeng 920/930）正常开。测试矩阵要分机型。

**置位点**：`cpu_replace_ttbr1` 在 TTBR1 置 `TTBR_CNP_BIT`（`arch/arm64/include/asm/mmu_context.h:174`，条件 `system_supports_cnp() && pgdp == lm_alias(swapper_pg_dir)`）；`cpu_install_ttbr0` 注释明确"avoid cpu_switch_mm() and its SW-PAN and CNP interactions"（`mmu_context.h:146`）。

> ⚠️ **待核实**：主线 `has_useable_cnp` 还有 `!arm64_kernel_unmapped_at_el0()`（KPTI 互斥）条件，OLK 此版未见——需确认 OLK 对 KPTI+CNP 共存的处理方式（可能是 KPTI 实现差异，也可能是漏回移）。

## 4. 虚拟化接口：HCR_EL2.TTLB

`HCR_EL2.TTLB`（bit 25，`arch/arm64/include/asm/kvm_arm.h:50`）是 CNP 的虚拟化控制：

- **trap EL1 的 TLBI 指令**到 EL2；
- **置位时 `TTBRx_EL1.CnP` 对 EL1 表现为 RES0**——guest 条目被强制 Private。

耦合原因：trap 之后 hypervisor 要**精确模拟 guest 的 TLBI 语义**，而 Common 条目让"按 VA/半区的失效"无法精确还原（条目可能是另一半区的 walk 创建的，trap 到的 VA 判断不了创建来源）→ 架构干脆规定 trap 时 CnP 强制为 0。

OLK 现状：

- 普通 KVM **不置** TTLB（只有 `arch/arm64/kvm/emulate-nested.c:51/174` 的 nested 转发表里出现，供 L0 模拟 HCR_EL2 给 L1）；
- `kvm/sys_regs.c` 对 `ID_AA64MMFR2_EL1.CnP` **无过滤** → guest 可见、guest 可自行开启。

## 5. 与 KVM TLBI / direct_tlbi 的关系

**正确性不破**：Common 条目只是少了一个"来源 TTBR"标签，**ASID、VMID、nG 标签全都在**。KVM 自己发的所有刷都是 VMID/IPA 粒度：

| KVM 的刷 | 粒度 | 对 Common 条目 |
|---|---|---|
| `vmalls12e1`（全刷） | 全 VMID S1+S2 | ✓ 覆盖（带 VMID 标签） |
| `ipas2e1` + `vmalle1`（配套 S1 全刷） | IPA S2 + 全 VMID S1 | ✓ 覆盖 |
| `__kvm_flush_cpu_context` 的 `vmalle1`+`ic iallu` | 本地全 VMID S1 | ✓ 覆盖 |

→ **directed TLBI 的 local 化不改变完备性，CNP 场景不漏**。guest 自己的 TLBI 按架构语义由 guest 发（`HCR_EL2.FB` 未动，按 VA 的 TLBI 对 Common 条目不论半区都命中）。

**要写进文档的前提**：directed TLBI 的完备性论证隐含依赖"**KVM 的刷全部是 VMID/IPA 粒度**"。将来若引入 VA 粒度刷或 TTLB trap 模拟路径，必须重新审视 CNP。

**本质是正交的两个优化**：CNP 省 guest S1 的 TLB 条目（容量优化），direct_tlbi 省 host S2 的刷开销（维护成本优化）——互不冲突、互不影响。

## 6. 验证方法

```bash
# host 是否真开了 CNP
dmesg | grep -i "common not private"
grep -w cnp /proc/cpuinfo | head -1          # feature 位

# 机型区分：9100 r0p0 命中 errata 162100125 → 能力不存在；920/930 正常开
dmesg | grep -i 162100125
```

## 参考

- Arm ARM DDI 0487：Common not Private translations、HCR_EL2.TTLB/TTLBIS/TTLBOS
- 相关笔记：[[kvm-arm64-vm-memory-cow-callstack]]（S2 unmap 广播瓶颈）、direct_tlbi 特性开发记录

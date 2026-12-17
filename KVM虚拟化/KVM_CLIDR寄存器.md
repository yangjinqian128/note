# KVM CLIDR_EL1 寄存器的虚拟化

关于 CLIDR_EL1 寄存器本身的介绍，见 [../ARM架构/cache同名和重名问题.md](../ARM架构/cache同名和重名问题.md)。

## 问题

为什么虚拟机的 CLIDR 寄存器的值需要从 CTR_EL0 推导出来，而不是直接读硬件的值？

原因是物理 CLIDR 会随物理 CPU 变化（大小核异构机），guest 在不同 CPU 间漂移时直接读物理值会看到跳变的缓存拓扑，所以 KVM 从 sanitised CTR 推导出一个稳定值。

## 如何从 CTR_EL0 推导

```c
/*
 * Fabricate a CLIDR_EL1 value instead of using the real value, which can vary
 * by the physical CPU which the vcpu currently resides in.
 */
static u64 reset_clidr(struct kvm_vcpu *vcpu, const struct sys_reg_desc *r)
{
	u64 ctr_el0 = read_sanitised_ftr_reg(SYS_CTR_EL0);
	u64 clidr;
	u8 loc;

	if ((ctr_el0 & CTR_EL0_IDC)) {
		/*
		 * Data cache clean to the PoU is not required so LoUU and LoUIS
		 * will not be set and a unified cache, which will be marked as
		 * LoC, will be added.
		 *
		 * If not DIC, let the unified cache L2 so that an instruction
		 * cache can be added as L1 later.
		 */
		loc = (ctr_el0 & CTR_EL0_DIC) ? 1 : 2;
		clidr = CACHE_TYPE_UNIFIED << CLIDR_CTYPE_SHIFT(loc);
	} else {
		/*
		 * Data cache clean to the PoU is required so let L1 have a data
		 * cache and mark it as LoUU and LoUIS. As L1 has a data cache,
		 * it can be marked as LoC too.
		 */
		loc = 1;
		clidr = 1 << CLIDR_LOUU_SHIFT;
		clidr |= 1 << CLIDR_LOUIS_SHIFT;
		clidr |= CACHE_TYPE_DATA << CLIDR_CTYPE_SHIFT(1);
	}

	/*
	 * Instruction cache invalidation to the PoU is required so let L1 have
	 * an instruction cache. If L1 already has a data cache, it will be
	 * CACHE_TYPE_SEPARATE.
	 */
	if (!(ctr_el0 & CTR_EL0_DIC))
		clidr |= CACHE_TYPE_INST << CLIDR_CTYPE_SHIFT(1);

	clidr |= loc << CLIDR_LOC_SHIFT;

	/*
	 * Add tag cache unified to data cache. Allocation tags and data are
	 * unified in a cache line so that it looks valid even if there is only
	 * one cache line.
	 */
	if (kvm_has_mte(vcpu->kvm))
		clidr |= 2ULL << CLIDR_TTYPE_SHIFT(loc);

	__vcpu_sys_reg(vcpu, r->reg) = clidr;

	return __vcpu_sys_reg(vcpu, r->reg);
}
```

### 输入

CTR_EL0 的 IDC（是否需要 clean to PoU）、DIC（是否需要 invalidate icache to PoU），外加 guest 是否开 MTE。

### 输出

CLIDR_EL1 的字段：

| 字段 | 位 | 含义 | 编码 |
|---|---|---|---|
| Ctype1~7 | [2:0]…[20:18]，每层 3bit | 每层缓存类型 | 1=指令、2=数据、3=分离、4=统一（cacheinfo.h:14-18） |
| LoUU | [29:27] | PoU 层级 | 0 = 不需要 |
| LoUIS | [23:21] | PoU（inner shareable）的层级 | 0 = 不需要 |
| LoC | [26:24] | PoC 缓存层级 | |
| Ttype1~7 | [46:33]，每层 2bit | 该层是否存分配标签 | 2 = 支持 |

### 推导逻辑：IDC × DIC 四条分支

```c
if (ctr_el0 & CTR_EL0_IDC) {
    loc = (ctr_el0 & CTR_EL0_DIC) ? 1 : 2;
    clidr = CACHE_TYPE_UNIFIED << CLIDR_CTYPE_SHIFT(loc);   /* 统一缓存放 loc 层 */
} else {
    loc = 1;
    clidr  = 1 << CLIDR_LOUU_SHIFT;                         /* LoUU=1 */
    clidr |= 1 << CLIDR_LOUIS_SHIFT;                        /* LoUIS=1 */
    clidr |= CACHE_TYPE_DATA << CLIDR_CTYPE_SHIFT(1);       /* L1 是数据缓存 */
}
if (!(ctr_el0 & CTR_EL0_DIC))
    clidr |= CACHE_TYPE_INST << CLIDR_CTYPE_SHIFT(1);       /* L1 补指令缓存 */
clidr |= loc << CLIDR_LOC_SHIFT;                            /* LoC = loc */
```

| IDC | DIC | LoC | LoUU | LoUIS | KVM 构造的 Cache |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 0 | L1 Unified |
| 1 | 0 | 2 | 0 | 0 | L1 I + L2 Unified |
| 0 | 1 | 1 | 1 | 1 | L1 Data |
| 0 | 0 | 1 | 1 | 1 | L1 Separate I/D |

- **IDC=1：LoUU 和 LoUIS 不设置**。IDC=1 时 Guest 不需要显式 Clean D-Cache 到 PoU，因此 KVM 不需要通过 LoUU、LoUIS 告诉 Guest 存在需要维护到 PoU 的 D-Cache 层级。KVM 构造一个 Unified Cache，并通过 LoC 描述它——LoC 描述的是 PoC 相关的 Cache 层级信息，与是否需要显式 Clean 到 PoU 是不同的问题。虚拟拓扑只存在 L1 unified 一层，LoC 是 1。
- **IDC=1、DIC=0：LoC=2**。当 DIC=0 时，Guest 仍然需要显式 Invalidate I-Cache，因此 KVM 希望给 Guest 留出一个 L1 I-Cache。Cache 拓扑是 'L1i - L2 Unified Cache'，所以 LoC 是 2。
- **IDC=0、DIC=1**。Guest 必须显式 Clean D-Cache 到 PoU，因此 L1 Data Cache 必须存在于 PoU 相关层级。
- **IDC=0、DIC=0**。Guest 必须显式 Clean D-Cache 到 PoU，并且需要显式 Invalidate I-Cache 到 PoU，因此 L1 Data Cache 和 L1 Instruction Cache 必须存在于 PoU 相关层级。

### 为什么 IDC=0 时，LoC、LoUU、LoUIS 都是 1？

先看 0 和 1 的含义：

- LoUU / LoUIS 是"干净到 PoU 需要做到哪一层"：
  - 0 是特殊编码，含义是"不需要做 PoU 干净"（架构上只有 IDC=1 时才允许是 0）；
  - 非 0 的值 n = "需要做，且 PoU 在 Ln"。
- LoC 是"缓存层级图里最远到哪一层"（最后一层统一缓存/一致性覆盖深度），永远是层级编号，不能为 0——因为 DMA 等 PoC 维护总得知道维护深度。

所以 LoUU/LoUIS 的 1 回答的是"要不要做、做到哪层"，LoC 的 1 回答的是"这张拓扑图有几层"。它们恰好都等于 1，但理由不同。

关键在于 KVM 编造的层级图里只有 L1 一层：IDC=0 分支把数据缓存放到了 L1（`CACHE_TYPE_DATA << CLIDR_CTYPE_SHIFT(1)`），没有编造任何更深的层。于是：

- 干净到 PoU 的深度 → L1 → LoUU=1、LoUIS=1；
- 一致性覆盖的最后一层 → 也是 L1 → LoC=1。

三个 1 凑在一起，表达的就是一句话："需要做维护，但只需要维护到 L1 这一层"——这是 KVM 能告诉 guest 的最小且真实的信息（真实硬件可能有三层缓存，但 guest 不需要知道，知道"清 L1 就够"即可正确执行维护）。

### 注：Ctype 编码

```text
CPU0                         CPU1
+--------+                   +--------+
| L1 I   |                   | L1 I   |
| L1 D   |                   | L1 D   |
+--------+                   +--------+
    |                            |
+--------+                   +--------+
| L2 U   |                   | L2 U   |
+--------+                   +--------+
     \                          /
      \                        /
       +----------------------+
       |      Shared L3       |
       +----------------------+
                  |
                 PoC
```

| Cache Level | Ctype 编码 | 含义 |
|---|---|---|
| L1 | 011 | Separate I-Cache / D-Cache |
| L2 | 100 | Unified Cache |
| L3 | 100 | Unified Cache |
| L4~L7 | 000 | 没有 Cache |

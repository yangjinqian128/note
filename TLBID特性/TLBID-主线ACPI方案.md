# arm64 TLBI Domains（FEAT_TLBID）学习笔记

> 来源：Kristina Martšenko 的 [RFC v2 00/13] arm64: Add support for TLBI domains
> 日期：2026-11-26 · 状态：RFC（ACPI 表规范未公开，尚未合入主线）
> 本笔记核心内容：从补丁代码反推 ACPI TLBI 表的完整布局与语义。

---

## 1. 背景：这是什么

- FEAT_TLBID（TLB Invalidation Domain）允许把 TLB 失效指令（TLBIP）发给一个**固定"域"**，而不是全系统广播。
- 目标：进程只在一部分 CPU 上跑过时，失效操作只发给这些 CPU 所属的域，减少无效广播，提升性能。
- 域（domain）是一个**硬件概念**：平台通过 ACPI 表描述"域"与 CPU / SMMU / 子域的包含关系；内核把域号直接作为 TLBIP 指令操作数。
- 本系列（RFC v2）共 13 个补丁；不含 KVM 支持（对 guest 仅做隐藏/禁用），KVM 支持由华为 Jinqian Yang 另帖发布。

## 2. TLBI ACPI 表结构（从 06/13 + 07/13 代码反推）

所有结构体 byte-packed（`#pragma pack()`），ACPI 惯例小端。

### 2.1 表头 `struct acpi_table_tlbi`（44 字节）

| 偏移 | 大小 | 字段 | 说明 |
|---|---|---|---|
| 0x00 | 36 | `header` | 标准 ACPI 头（签名 "TLBI"、Length、Revision、Checksum、OEMID…） |
| 0x24 | 4 | `domain_count` | 域数量（必须非 0，且 ≤ 2^16） |
| 0x28 | 4 | `domains_offset` | 首个域记录的**表内绝对偏移** |

### 2.2 域记录 `struct acpi_tlbi_domain`（16 字节，length 链式相连）

| 偏移 | 字段 | 说明 |
|---|---|---|
| 0x00 | `length` | 本记录长度（≥ 16），解析器用它跳到下一个域 |
| 0x04 | `id` | 域号，直接作 TLBIP 操作数；**≤ 16 位**（`> U16_MAX` 拒绝，且对照 `TLBIDIDR_EL1.NIS` 域宽） |
| 0x08 | `descendant_count` | 后代记录条数 |
| 0x0C | `descendants_offset` | 后代列表的**表内绝对偏移** |

### 2.3 后代记录 `struct acpi_tlbi_descendant`（12 字节，长度可变，length 链式相连）

| 偏移 | 字段 | 说明 |
|---|---|---|
| 0x00 | `type` | 0=子域(DOMAIN)、1=CPU、2=SMMU |
| 0x04 | `identifier` | 按 type 不同含义不同（见 2.4） |
| 0x08 | `length` | 本记录长度（≥ 12），解析器 `offset += desc->length` 前进 |

### 2.4 identifier 的语义（按 type 区分）

| type | identifier 含义 | 代码依据 |
|---|---|---|
| DOMAIN(0) | 目标子域记录在**整张表里的偏移** | `tlbi_get_domain(desc->identifier)` → `ACPI_ADD_PTR(tlbi, offset)` |
| CPU(1) | **GICC MADT 里的 ACPI Processor UID**（非 Linux cpu 编号） | `get_cpu_for_acpi_id(desc->identifier)` |
| SMMU(2) | IORT 中的 Identifier | 当前实现只 `break` 忽略，不建位图 |

### 2.5 数据组织方式（重点）

表不是固定数组，而是**两层 offset+length 链表**：

```
TLBI 表（一整块字节）
├─ 标准 ACPI 头 (0x00, 36B)
├─ domain_count    (0x24)
├─ domains_offset  (0x28) ──┐
│                           ▼
│  域记录链（offset += domain->length，走 domain_count 次）
│   domain0 [16B] → domain1 [16B] → domain2 [16B] ...
│      │ descendants_offset
│      ▼
│  该域的后代链（offset += desc->length，走 descendant_count 次）
│   CPU 记录 [12B] → 子域记录 [12B] → CPU 记录 [12B] ...
└─ 子域记录的 identifier = 另一条域记录的"表内绝对偏移"
```

- 域链遍历：`offset = domains_offset`，每读一个 `acpi_tlbi_domain` 后 `offset += domain->length`（`parse_tlbi_table()`）。
- 后代链遍历：从 `descendants_offset` 起，每读一个 `acpi_tlbi_descendant` 后 `offset += desc->length`（`parse_tlbi_domain()`）。
- **子域 = 指针**：type=DOMAIN 的后代不用内嵌数据，只写目标域记录的表内偏移。

## 3. 语义约束（从校验代码反推）

- **域 0 是强制回退域**：必须存在，且必须包含**所有** possible CPU（`validate_tlbi_domains()`），用于广播式失效。
- **域号 ≤ 16 位**：表解析时 `id > U16_MAX` 拒绝；`TLBIDIDR_EL1.NIS`（域 ID 宽度）> 16 拒绝；域号超出硬件支持宽度且域非空也拒绝。
- **子域继承**：递归解析时向父域 cpumask 传入同一 `cpus`，所以**子域里的 CPU 自动算进父域**。
- 解析深度上限 `MAX_HIERARCHY_DEPTH = 10`（防固件死循环）；子域可被重复解析。
- 表是**可选表**：`acpi_get_table_pointer(ACPI_SIG_TLBI, 0)` 找不到就静默跳过，不影响启动。
- 结构体全部 byte-packed，遵循 ACPI 惯例。

## 4. 具体例子（4 个 CPU）

域关系：域 0 含全部 CPU；域 1 含 CPU0/1；域 2 = 子域(域1) + CPU2。

```
0x00  ┌ ACPI 头 (36B)
0x24  │ domain_count   = 3
0x28  │ domains_offset = 0x2C
0x2C  ├ domain[0]: length=16, id=0, descendant_count=4, descendants_offset=0x5C
0x3C  ├ domain[1]: length=16, id=1, descendant_count=2, descendants_offset=0x8C
0x4C  ├ domain[2]: length=16, id=2, descendant_count=2, descendants_offset=0xA4
0x5C  ├ 域0后代: type=CPU, id=0 │ type=CPU, id=1 │ type=CPU, id=2 │ type=CPU, id=3
0x8C  ├ 域1后代: type=CPU, id=0 │ type=CPU, id=1
0xA4  └ 域2后代: type=DOMAIN, id=0x3C ←指向 domain[1]
                type=CPU,   id=2
```

解析结果（每个**顶层**域的 cpumask）：

- 域 0 → {0,1,2,3}
- 域 1 → {0,1}
- 域 2 → 递归子域(域1){0,1} + CPU2 → **{0,1,2}**

注意：域 2 不用重复列 CPU0/1，子域继承自动带上。

## 5. 内核里怎么存（08/13）

ACPI 层解析出的临时结构用完即 `free_tlbi_domains()`；arm64 侧（`arch/arm64/mm/tlbid.c`）保存**转置后**的两份数据：

```c
static u16 *domain_ids;             // 域号，按域大小降序
static unsigned long **cpu_domains; // cpu_domains[cpu] = 该 CPU 所属域的位图
```

表里是"域 → CPU 集合"，内核翻转成"CPU → 域集合"（按 CPU 数从大到小排序，域 0 在最高位）：

| CPU | cpu_domains 位图（降序后） |
|---|---|
| 0 | 域0, 域2, 域1 |
| 1 | 域0, 域2, 域1 |
| 2 | 域0, 域2 |
| 3 | 域0 |

用途：做失效时从位图低位找第一个覆盖目标 CPU 集合的**最小**域 → 广播范围最小、性能最好。

启用开关：静态键 `tlbid_enabled`；nVHE EL2 代码不启用（`system_supports_tlbid()` 排除）。

## 6. 代码里反推不出来的部分

- **SMMU 后代记录的完整语义**：解析器只读 type/identifier/length，`length ≥ 12` 意味着可能有尾部扩展字段（如 StreamID 范围），代码不用，不可知。
- **保留位/保留字段**：结构体未体现，规范里可能有。
- **域层级 vs 硬件语义**（如子域 id 范围是否须重叠、CPU 能否属多域等）只有"域 0 全包含"和"id ≤ NIS"被强制。
- **字节序/对齐/校验和规则**：按 ACPI 惯例推断，代码未显式约束。

## 7. 代码走查要点

- `drivers/acpi/arm64/tlbi.c`：`acpi_tlbi_init()` → `parse_tlbi_table()`（域链 + 校验）→ `parse_tlbi_domain()`（递归后代链）→ `validate_tlbi_domains()`（域 0 全包含等）→ `arm64_tlbid_init()`。
- `arch/arm64/mm/tlbid.c`：`sort_domains_by_size()`（按 cpumask_weight 降序）→ `store_domain_ids()` → `init_cpu_domain_bitmaps()` → `static_branch_enable(&tlbid_enabled)`。

## 8. 参考链接

**本系列（RFC v2）**（linux-arm-kernel 列表）：
- 封面 [RFC v2 00/13]：https://lore.kernel.org/linux-arm-kernel/20261126114936.864256-1-kristina.martsenko@arm.com/
- 06/13 ACPICA 表定义：https://lore.kernel.org/linux-arm-kernel/20261126114936.864256-7-kristina.martsenko@arm.com/
- 07/13 ACPI 解析：https://lore.kernel.org/linux-arm-kernel/20261126114936.864256-8-kristina.martsenko@arm.com/
- 08/13 arm64 域位图：https://lore.kernel.org/linux-arm-kernel/20261126114936.864256-9-kristina.martsenko@arm.com/
- 13/13 文档：https://lore.kernel.org/linux-arm-kernel/20261126114936.864256-14-kristina.martsenko@arm.com/

**其他**：
- RFC v1 封面：https://lore.kernel.org/all/20261001110655.461473-1-kristina.martsenko@arm.com/
- KVM 支持（Jinqian Yang）：https://lore.kernel.org/all/20261030065617.4090073-1-yangjinqian1@huawei.com/
- 全列表归档（lore mainline 视图）：https://lore.kernel.org/all/20261126114936.864256-1-kristina.martsenko@arm.com/

> 注：该系列目前是 RFC，因 ACPI TLBI 表规范尚未公开而无法合入主线；本笔记中的表布局以 06/13 的"initial proposal"为准，规范发布后可能有变。

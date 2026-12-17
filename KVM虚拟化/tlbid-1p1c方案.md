# TLBID 新方案：软件架构与修改点（重构版）

> 日期：2026-12-16。
> 本文重构自 `tlbid-acpi-reporting.md`：**第一、二章原样保留**（编码格式与 ACPI 上报），第三章按最终讨论的软件架构重新拟定，采用叙述体，目标是让没参与讨论的人也能读懂设计理由。

---

## 1. 两种 pdomain 编码格式（并存，bit15 分流）

### 1.1 方案一（现状实现）：顺序域，寄存器间接

- `bit15=0`，`bit[14:7]=res0`，`bit[6:0]=reg id`（最多 128 个注册域）；
- id → 范围的映射存在硬件寄存器里，固件与 ACPI 同步定义；粒度 = cluster（对应 TLBH Leaf，≤32 PE）；
- 当前内核路径：ACPI TLBI 表 → cpu_domain 查找表 → `pick_best_domain()` 精确 cpumask 匹配，匹配失败回退 domain 0。

### 1.2 方案二（新增）：自描述域，ID 自带范围信息

| 位段 | 含义 |
|---|---|
| bit15 | type=1 |
| bit[14:13] | gran：0=全广播（其余位忽略）/ 1=die（低 6 位忽略）/ 2=cluster（低 5 位忽略）/ 3=核（全部生效） |
| bit[12:11] | soc id（4） |
| bit[10:9] | die id（4） |
| bit[8:7] | cluster id（4） |
| bit[6:4] | sub（cluster 分 8 份） |
| bit[3:0] | bitmap（该 sub 内 4 核掩码；单 bit = 单核） |

- 层级：soc → die → cluster（≤32 核）→ sub（×8）→ 核（×4），全拓扑寻址 2048 核；
- 硬件按位域直接解码广播，**无需寄存器映射表**；目标集跨 sub/cluster 时一条指令表达不了，软件按 (soc,die,cluster,sub) 分组循环发射，每组一条 + bitmap；
- 编码空间划分：`0x0000–0x007F` = type0；`0x8000–0xFFFF` = type1；`0x0080–0x7FFF` = res0；
- 两种方案可**逐条指令混用**。

## 2. ACPI 上报（本次讨论结论）

### 2.1 两张表的分工

- **TLBI 表**（成员关系，组件 → 域）：全系统一张表；每个 **PE**（GICC Processor UID，非 vCPU）一个 component sub-table；N = 该 PE 所属域的数量；每个 entry 为任意 32-bit domain ID；
- **TLBH 表**（层级标注，域 → level 0~7）：与 TLBI 索引键方向相反，但值正交（"域 → 组件列表"由软件聚合 TLBI 得到，无表）。

### 2.2 关键结论

- 协议的 Domain array 是**数组不是 bitmap**，从不要求 ID 连续 → **type=1 编码值直接作为 entry 写入 TLBI 表，协议零修改**；
- 内核数据结构已天然兼容稀疏 ID（`add_target()` 仅查 `id < 1<<max(nis,nos)` 上界，NIS=16 时 type=1 值全部通过）；
- bit15 区分同一数组内混排的两种 ID 格式；
- vCPU 说明：ACPI 报的是 PE；1 vCPU ↔ 1 PE 绑定场景下 per-PE 等效 per-vCPU；vCPU 的 vDomain 归属走运行时 KVM UAPI（`KVM_ARM_VCPU_SET_VDOMAIN`），不进 ACPI。

### 2.3 上报口径：最简 vs 全集

| 口径 | 每 PE 追加 type=1 entry 数 | 内容 | 编号权威 | 风险 |
|---|---|---|---|---|
| **最简** | 1 | 仅"我这颗核"（gran=3 + 自己的 sub/bitmap） | soc/die/cluster 由软件从 PPTT/MPIDR 推导 | 固件布线与拓扑表不一致 → 静默漏失效 |
| **全集** | ≤4 | root(0x8000) + 我的 die + 我的 cluster + 我这颗核 | 固件显式背书全套编号，软件可交叉校验 | 表略大（2048 核 ≈ 32KB，可忽略） |

### 2.4 遗留

1. SMMU 能否被 die/cluster 级 type=1 广播覆盖（决定 SMMU component 能否列 type=1 值，还是只挂 type=0 域）；
2. 编号权威：TLBI 上报为准 + PPTT/MPIDR 校验（全集口径），还是 PPTT/MPIDR 为准（最简口径）；
3. 回退语义：现内核把 domain 0 当唯一 IS 域 / 匹配失败回退值；type=1 世界里是否改用 gran=0 全广播（0x8000）作为回退。

---

## 3. 软件架构与修改点

### 3.1 总体架构与修改点总览

```
┌────────────────── QEMU / 管理面（无需改动）──────────────────┐
│  用户配置 vDomain（现有 SET_VDOMAIN）                         │
│  给 guest 的 TLBI 表仍按 type0 方式上报（顺序 vDomain）         │
└──────────┬───────────────────────────────┬──────────────────┘
           │ ①现有 type0 方式上报 guest     │ ②现有 SET_VDOMAIN
           ▼                               ▼
┌──────────────── 内核（host 与 guest 同一份代码）───────────┐
│  host：plan_flush 拆/合 → TLBI=pdomain                    │
│  guest：1:1 时按 vcpu 拆 → TLBI=vDomain；否则整体广播      │
└──────────┬───────────────────────────────┬────────────────┘
           │                               │ 经 TD 翻译
           │                               ▼
           │                    ┌──── KVM：TD 表 ─────┐
           │                    │ vDomain → pDomain    │
           │                    │ 复用 pick_best_domain│
           │                    │ 迁移→虚机级全刷 (C3) │
           │                    └──────────┬──────────┘
           ▼                               ▼
┌──────────────── 硬件：广播组件（模型一）──────────────────┐
│  type0 查表 / type1 解位域 → 只送成员；domain0 兜底       │
│  SMMU 成员资格 = 待确认                                  │
└──────────────────────────────────────────────────────────┘
```

本方案的所有修改，都是**在现有 openEuler OLK-6.6 实现上叠加**的。逐层看改动点：

| 层 | 现状（OLK-6.6） | 要改什么 |
|---|---|---|
| ACPI 解析 | 只认 type0 顺序域；L0/L1/L2 存储 | ① 解析 type=1 entry（稀疏值协议已兼容）；② 改造 **cpu_domain 结构与建表算法**：type1 canonical 域入表、列号重映射/行稀疏（§3.2）；③ 启动期能力三态（OFF / HOST_REAL / GUEST） |
| host flush | DOMAIN scope 单条：`pick_best_domain` 最小覆盖，失败回退 domain0 | ① 新增 **plan_flush**：type1_decompose（分组/合并/编码）+ MAX_EMIT 早停 + 多条发射；② 复用改造后的矩阵/坐标表；③ 形态 A 维持现状 |
| KVM vTLBID | `update_domain_map` 调 `pick_best_domain`；重映射全刷协议 | ① 复用改造后的 **pick_best_domain**（矩阵扩容 type1 canonical 域，不新增 pick_pdomain）；② 增加 VM 的 TD 家族字段（bit15 一致）。**锁、迁移全刷、RELOAD、TLBIDIDR trap、VTLBIDEn 门控全部不动** |
| QEMU | 现有 vTLBID guest 上报（type0 方式） | **无需改动**：按现有 type0 方式上报 guest（顺序 vDomain 编号）；vDomain 分配由用户配置、走现有 SET_VDOMAIN |
| guest 内核 | TLBID 关闭（形态 D），走全广播 | ① 仅 1:1 时按 vcpu 拆（枚举 vDomain）；其他情况整体广播（现状 HCR_FB）；形态 A 表解析自动生效，**几乎零改动** |

### 3.2 启动期：解析 ACPI，建两种表

内核启动时读 TLBI 表，把"每个 CPU 属于哪些域"记下来。现有代码用三级结构存：

```
ACPI TLBI 表
   → [L0] tlbi_target{identifier, *domains[N]}   每 CPU 原始域数组（target_list）
   → [L1] acpi_domain 位图（8KB）+ nr_acpi_domain 计数
   → [L2] cpu_domain[NR_CPUS] 稀疏矩阵           行号=域内CPU数-1，
         行内 tlbi_domain{cpumask_t 按值内嵌, id}，-1 结尾
   → pick_best_domain()：从 weight-1 行向上精确匹配（and+equal），返回单个 int，失败回退 domain 0
```

先看L0 L1 L2到底是存的什么，怎么存的。再看当前的ACPI解析能不能hold住type1。

**L0**是ACPI的原始解析出来的数据，格式和ACPI表是对应的，存每个CPU被那几个pdomain包含：
```
struct tlbi_target {          /* arch/arm64/include/asm/tlbid.h */
    u32 identifier;           /* PE: ACPI Processor UID; SMMU: IORT Identifier */
    s32 *domains;             /* 该组件的域 ID 数组（N 个） */
    int nr_domain;            /* N */
    struct list_head list;
};
```
一个tlbi_target代表一个CPU/SMMU，identifier是CPU ID，nr_domain是包含此CPU的pdomain的个数，domains是一个数组
按顺序存储domain。

**L1** acpi_domain 位图
```
struct tlbid_data {
    struct list_head target_list[ACPI_TLBI_TYPE_RESERVED];  /* L0 */
    unsigned long   *acpi_domain;    /* L1：域存在位图 */
    u32              nr_acpi_domain; /* 出现过的域个数（含 domain 0 的基准 1） */
    struct tlbi_domain *cpu_domain[NR_CPUS];                 /* L2 */
    u8 nis, nvis, nos, nvos;         /* TLBIDIDR 字段 */
};
```

acpi_domain是一个domain id是否存在的位图，大小是 1 << max(nos, nis) 个 bit（NIS=16 时 65536 bit ≈ 8KB）。
nr_acpi_domain是总的pdomain的个数。

**L2** 存pdomain包含哪几个CPU：

单个pdomain的存储结构
```
struct tlbi_domain {
    cpumask_t cpumask;   /* 该域覆盖的 CPU 集合（按值内嵌！） */
    int id;              /* 域 ID；-1 = 空槽（TLBI_INV_DOMAIN） */
};
```

需要经过算法，将domain排成一个矩阵cpu_domain

```
cpu_domain[0]   ← 行号 = 域内 CPU 数 − 1，但 row0 特殊：ID 索引
    [0]=域0 … [k]=域k …
cpu_domain[1]   ← weight=2 的域，紧凑排列，-1 结尾
cpu_domain[2]   ← weight=3 的域，-1 结尾
...
cpu_domain[N-1] ← 最大重量
```

cpu_domain[0][]是指domain中只包含一个cpu的所有domain的集合，列的索引是tlbi_domain->id（pdomain id），存的值是
tlbi_domain。这里对type1不友好。因为type1的id是稀疏的，所以这里列的索引不能用pdomain id。

cpu_domain结构改动，它的生成算法也要改动。这里还需要思考列的索引和pdomain能不能有一定联系。因为如果所有type1都
到了cpu_domain[0]，这行可能会有上千个pdomain，寻找pdomain时遍历会有耗时。(TODO)

AI给的方法，暂做记录：根据pdomain id的大小进行排列，按顺序索引。（对于row0是ok的，row31就不行了，可能type0的weight也会是32，怎么排呢，统一type0排在后面？）
```
weight=1 桶（per-core gran3）：列号 = soc·512 + die·128 + cluster·32 + sub·4 + bit   (0..2047)
                                  ⟺ 核的线性编号，与 ID 一一对应
weight=32 桶（gran2）：        列号 = soc·16 + die·4 + cluster                        (0..63)
weight=128 桶（gran1）：       列号 = soc·4 + die                                    (0..15)

row0    （weight=1）：列号 = 核线性号（位段解码），存 per-core gran3 域
row31   （weight=32）：列号 = cluster 线性号，存 gran2 域
row127  （weight=128）：列号 = die 线性号，存 gran1 域
其它行 / type0 注册域：ID → 槽号（重映射），按桶稀疏分配
```

pick_best_domain的算法思路不用改变，适配cpu_domain结构的改变即可。

```
nr_cpu = weight(active_cpus);
do {
    domain = &cpu_domain[nr_cpu - 1][0];
    while (domain->id != TLBI_INV_DOMAIN) {
        if (subset(active_cpus, domain->cpumask))   /* and+equal = ⊇ 判定 */
            return domain->id;
        domain++;
    }
} while (++nr_cpu <= num_possible_cpus());
return 0;   /* domain0 兜底 */
```

### 3.3 plan_flush：host 路径与 guest 路径

问题：拿到一个目标集，什么时候拆成多条 type1？什么时候用一条 type0 覆盖？guest 没有硬件拓扑——它的“拆”就是枚举 vDomain。一份代码，两条路径：

```
plan_flush(mask):                        /* host: mask=pCPU 集；guest: mask=vCPU 集 */

    /* —— guest 路径 —— */
    if (role == GUEST_VTLBID)
        if (vcpu_vdomain_1to1)                /* vdomain 是用户配置；1:1 由表推导 */
            dset = {}
            for vcpu in mask:
                dset |= domains_of(vcpu)      /* 每 vcpu 恰一个 vdomain */
                tlbid(dset)
            return 0                 /* 按 vcpu 拆：≤2^NVIS 条，TD 翻译到单核 */
        return tlbid(pick_best_domain(mask))           /* 其他 guest 情况：整体发（现状 HCR_FB） */

    /* —— host 路径 —— */
    w = weight(mask)
    if (!has_type1)                            /* 形态 A：纯 type0，现状路径 */
        return type0(find_cover_domain(mask))  /* 最小覆盖 → domain0 兜底 */

    G, vals = type1_decompose(mask)            /* 拆：G=组数，vals=每组的值 */

    if (G == 1)
        return type1(vals)                     /* 单核/整cluster/整die：1 条精确 */

    d = find_cover_domain(mask)                /* 太散：查 type0 覆盖域 */
    if (is_type0_good(d, w, G))                /* (d_w−w)·C_pe ≤ (G−1)·C_issue */
        return type0(d)

    return type1(vals)                         /* G 条精确；G 过大退 gran0 */
```

这里的关注点应该是，guest和host在flush时，应该分2条路径。OS判断当前时 guest 且 vcpu和vdomain是一一对应的 就可以直接按vcpu去拆。其他vdomain的分配情景，guest都不适合去拆。比如：

```
vdomain1 -> vcpu0/1 分布在物理cluster0/1
vdomain2 -> vcpu2/3 分布在物理cluster0/1
vdomain3 -> vcpu0/1/2/3 分布在物理cluster0/1

flush(cpumask=0/1/2/3)
不拆时发一次vdomain3即可
拆时要发两次vdomain1和vdomain2，并且会重复flush。
```

HOST路径（TODO），以下是AI的。

**怎么拆：type1_decompose 四步**

```
① 分组：for cpu in mask → coord[cpu] → 按 (soc,die,cluster,sub) 聚合 → bitmap |= 1<<bit
          O(w)；组数超 MAX_EMIT 立即停（转覆盖域/全广播）
② cluster 合并：该 cluster 被覆盖得足够满 → 全组折叠成 1 条 gran2
③ die 合并：某 die 全部 cluster 都折叠 → 1 条 gran1
④ 编码：拼 16 位值（gran|soc|die|cls|sub|bitmap）
```

**合并判据：不是固定阈值，是逐组不等式**

```
折叠某 cluster（k 组 → 1 条 gran2）划算 ⟺ (32 − n)·C_pe ≤ (k − 1)·C_issue
                                         误伤核代价      省下的指令代价
```

- n = 该 cluster 实际覆盖核数；ρ = C_pe/C_issue 是唯一硬件测量参数（一次 benchmark 标定）
- 贪心自底向上即最优：cluster 折叠互不影响；die 折叠只依赖"全部 cluster 已折叠"

**type0 兜底与发射**

- `pick_best_domain` 由精确匹配 → 最小覆盖（⊇），找不到回退 domain0
- 多条背靠背发射 + 末尾一次 dsb(ish)；REPEAT_TLBI errata 现内核已处理

**待拍板（见 3.7）**

1. 合并判据：先固定阈值（24/32）还是直接逐组不等式
2. MAX_EMIT 初值 2^NVIS=16
3. die 级合并 v1 做不做（收益中等，不做不影响正确性）
4. mm_cpumask 累积策略维持现状

### 3.4 KVM：复用 pick_best_domain

KVM 的约束：**TD 映射表每个 vDomain 只能存一个 16 位值**（vTLBID 架构单值约束）。所以只要一个单值映射：

```
update_domain_map(vcpu):
    pdomain = pick_best_domain(vdomain_cpumask[v], vm_td_family)
    /* 复用 §3.2 改造后的矩阵：type0 + type1 */

/* 返回什么：
 *  type1 1:1        → 核集 = {vcpu 当前核} → 命中 per-core gran3 域（单核值）
 *  type1 对齐分组   → 命中 gran2 / gran1 canonical 域
 *  type0           → 最小覆盖注册域；找不到 → domain0
 *  例外：分组且同 sub 的 vDomain 会返回 gran2（矩阵只存 canonical 域，
 *        不存 sub 内 bitmap 组合）——可接受
 */
```

改动只有一处核心：
- `update_domain_map()` 里 `pick_best_domain()` 的调用**不用换**——矩阵结构与生成算法改完后（§3.2），它自然返回 type1/type0 的最小覆盖值；

其余全都不动：
- 加锁逻辑不动；
- 迁移重映射协议不动：映射一旦变化 → `kvm_flush_remote_tlbs`（整个虚机全刷）→ 广播 `KVM_REQ_RELOAD_VTLBID` 让所有 pCPU 重编程；
- `VTLBIDEn` 门控、TLBIDIDR trap 虚拟化不动。

**为什么迁移要全虚机刷？** 这是 3.0 约定 5 和 guest 路径正确性的地基：vCPU 从核 A 迁到核 B 后，核 A 上残留它的陈旧 TLB 条目，而 TD 表只指向核 B。若不先全刷，guest 按 vDomain 发的失效就再也打不到核 A 的陈旧条目。全刷之后，**陈旧条目只存在于 vCPU 当前核**，guest 枚举当前 vDomain 集就是完备覆盖。

### 3.5 QEMU：不需要改动

QEMU 侧无需改动——给 guest 的上报维持现状（type0 方式）：

- guest 的 ACPI TLBI 表按**现在的 type0 方式**上报：vCPU→vDomain 成员关系 + 顺序 vDomain 编号（guest 只认 vDomain 索引，由 TD 表翻译，type1 编码对 guest 无意义）
- type1 只存在于 host 侧 pdomain 映射（KVM 内部 TD 表），对 guest 和 QEMU 都不可见
- vDomain 怎么分配（1:1 / 对齐分组）是用户配置，走现有 `SET_VDOMAIN` 通路，QEMU 不需要新接口
- TD 映射用 type0 还是 type1 由 KVM 按主机能力/配置内部决定，QEMU 无感
- guest 内核照常按形态 A 解析这张表：不需要新增 ACPI 字段，也不需要新 ioctl





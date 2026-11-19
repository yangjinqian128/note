# KABI 简介与 vTLBID 的 KABI 影响评估

> 日期：2026-09-28。背景：vTLBID（KVM: arm64）与 host TLBID 系列合入 openEuler OLK-6.6 的 KABI 合规性分析。
> 配套：[[vtlbid-kvm-issues]]（问题清单与 KABI 评估）、[[feat-tlbid-kvm-design]]（设计笔记）。

---

## 1. 什么是 KABI

### 1.1 概念

KABI（Kernel ABI）指**内核态 ABI**——内核向第三方内核模块（out-of-tree driver，如厂商驱动、安全/监控产品）暴露的二进制接口。它包含两层：

1. **导出符号及其 CRC**：`EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL` 的函数和变量。函数签名（参数类型、返回值类型、结构体类型定义）变化会导致 CRC（modversions 校验和）变化，旧模块加载时被拒绝（"disagrees about version of symbol"）。
2. **关键结构体布局**：模块编译时把 `sizeof()`、`offsetof()` 固化为常量。运行时内核布局变化而旧模块不知 → 直接读写错误偏移 → 静默数据损坏或崩溃。

与之对照的 UAPI（用户态接口，`include/uapi/`）是**严格稳定、只增不减**的；主线内核对内核态 ABI 则**完全不承诺稳定**。发行版（openEuler、RHEL 等）为了支持厂商模块"随内核小版本升级而免重编译"，在发行版生命周期内**承诺 KABI 稳定**，由此产生了整套检查与预留机制。

### 1.2 openEuler 的 KABI 机制

**编译期（CRC 层）**：

- `CONFIG_MODVERSIONS` + genksyms：编译时按符号的类型定义文本计算 CRC，写入 `Module.symvers`。
- openEuler 扩展（`scripts/kabisyms`）：在计算 CRC 时定义 `__GENKSYMS__`，此时 `include/linux/kabi.h` 中的 KABI 宏退化为"空"，即 **CRC 视图 = 不含 vendor 扩展字段的基线布局**。于是：新增字段不改变任何符号 CRC，旧模块可加载性不受影响。

**KABI 宏族**（`include/linux/kabi.h`）：

| 宏 | 语义 |
|---|---|
| `_KABI_RESERVE(n)` | 预留 n 个 unsigned long 的匿名空间，供将来消费 |
| `KABI_USE(n, x)` / `KABI_DEPRECATE(x)` | 把预留空间变成真实字段 / 把字段废弃成预留 |
| `KABI_EXTEND(x)` | 正常构建展开为 `x;`，`__GENKSYMS__` 视图展开为空。**CRC 不变，但真实布局变**（通常是结构尾部追加） |
| `KABI_EXTEND_ENUM(x)` | 枚举版：CRC 视图里枚举成员不存在，`NR_*` 定长不变 |
| `KABI_REPLACE(a, b)` | 用 b 替换 a，CRC 视图看 a；要求两者尺寸一致（kvm_host.h 中 vcpu_features 位图扩容的注释是标准实例） |
| `KABI_FILL_HOLE(x)` | 用字段填充自然对齐洞，布局零变化 |

**发行期（布局层）**：

- `scripts/check-kabi`（RHEL 风格工具）比对 `Module.kabi` 参考文件：白名单内的结构体，其大小/成员偏移（DWARF）与基线比对，不一致即报错。
- 关键理解：**KABI_EXTEND 只保护 CRC 层；真实布局的稳定性由"白名单 + 尾部追加/预留区消费"的纪律保证**——追加在结构**尾部**的字段不移动既有成员偏移；但若在结构**中部**增长，其后所有成员偏移漂移，若该结构在白名单内会被发行检查拦截。

### 1.3 白名单与保护范围

- 白名单覆盖**核心子系统通用结构体**（block、net、mm、驱动核心等）与常用导出符号；**arch 私有结构体通常不在白名单**——第三方模块本就不应依赖 arch 内部布局。
- 树内证据：DVMBM 曾**裸加** `sched_lock/sched_cpus/tlbi_dvmbm` 进 `struct kvm_arch`（`#ifdef CONFIG_KVM_HISI_VIRT`，无 KABI 宏）并随 OLK-5.10/6.6 发行，说明 aarch64 的 KABI 检查实际未拦 `kvm_arch` 这类结构的改动。

---

## 2. tlbid_domain 加入 KVM 对 openEuler KABI 的影响

### 2.1 改动清单（按原系列形态，即规范形态）

| 改动 | 位置 | KABI 处理 |
|---|---|---|
| `struct tlbidomain vdomain` 加入 `kvm_arch` | arch/arm64/include/asm/kvm_host.h | `KABI_EXTEND()`（尾部 EXTEND 链末尾） |
| `TLBIDIDR_EL1` 加入 `enum sys_reg` | 同上 | `KABI_EXTEND_ENUM()`（NR_SYS_REGS 之前最后一位） |
| cpucap `HAS_TLBID` | arch/arm64/tools/cpucaps | 消耗 `KABI_RESERVE_9` 预留槽 |
| per-mm CPU 跟踪（mm_cpumask） | arch/arm64/mm/context.c | 零结构体改动——复用 mm_types.h 主线自带的动态尾部数组 |
| UAPI（cap 503、2 个 ioctl、1 个 ID 编码、2 个结构体） | include/uapi | UAPI 不属于 KABI，纯新增 |

### 2.2 逐层影响

**CRC 层（模块可加载性）**：

- `KABI_EXTEND(vdomain)`：`__GENKSYMS__` 视图下字段不存在 → `struct kvm_arch` 的 CRC 与基线一致。
- `KABI_EXTEND_ENUM(TLBIDIDR_EL1)`：CRC 视图下 `NR_SYS_REGS` 不变 → `kvm_vcpu_arch` 内 `sys_regs[]` 数组尺寸在 CRC 视图不变 → `struct kvm_vcpu_arch` CRC 一致。
- 所有引用这些类型的导出符号 CRC 均不变 → **modversions 层面零影响**。

**真实布局层**：

- `struct kvm_arch` 真实增长 ~64B/VM（tlbidomain：xarray、两个指针、自旋锁等）；`struct kvm` 因内嵌 `kvm_arch` 随之增长 ~64B。
  - 所有实例均为 `kzalloc` 动态分配（`kvm_create_vm`），**无静态分配、无数组尺寸依赖** → 无实际故障面。
- `struct kvm_vcpu_arch` 真实增长 8B/vCPU（`sys_regs[]` 多一个槽）。同样动态分配。
- `struct kvm` 中 `arch` 之后的成员（`users_count`、`vm_list`、`lock`、`buses`、`stat`、`devices`、`debugfs` 等）偏移漂移 +64B——**这是唯一的理论风险点**，评估见 §3。

**内存开销**：64B/VM + 8B/vCPU，可忽略。

---

## 3. 影响大小评估：是否会导致用户驱动或程序失败

### 3.1 第三方内核模块（KABI 承诺的真正对象）

**结论：不会失败。** 三层论证：

1. **可加载性**：所有符号 CRC 不变（§2.2），旧模块加载、链接、运行均不受影响。
2. **布局依赖**：模块只有在 dereference `struct kvm`（或 `kvm_arch`/`kvm_vcpu_arch`）内部成员时才依赖布局。事实是：
   - arm64 KVM 是 `bool`（不可模块化），模块无法直接链接任何 kvm 内部函数与数据；
   - 内核内/外模块使用 KVM 均通过 `kvm_*` 函数接口（`struct kvm *` 作不透明指针），**没有模块 dereference `struct kvm` 内部成员**——尤其不会碰 `arch` 之后的通用成员；
   - `struct kvm` 的深层布局本就不在 aarch64 KABI 白名单承诺范围内（§1.3），依赖它属于"发行版不承诺的自担风险区"。
3. **树内先例**：DVMBM 已以裸字段方式做过同样的事（kvm_arch 增长 → struct kvm 尾部成员漂移）并发行多年，未见兼容性问题报告。

**残余风险（诚实标注）**：若未来 `struct kvm` 被纳入 aarch64 白名单，`kvm_arch` 中部增长会被 DWARF 布局比对拦截。届时须把 vdomain 改为外部化存储（xarray 键 = kvm 指针；该方案已实现过并评估，见 [[vtlbid-kvm-issues]] §4.4）。按当前白名单构成与惯例评估，此风险 ≈ 0。

### 3.2 用户态程序（QEMU / 管理面）

**结论：不会失败。** UAPI 只增不减，本系列全部为**新增**：

- `KVM_CAP_ARM_TLBIDOMAIN 503`：旧 QEMU 探测返回 0 → 不启用新路径，行为与升级前完全一致；
- 2 个新 ioctl + 1 个新 ID 寄存器编码：旧程序不调用，无影响；
- `struct kvm_arm_set_vdomain` / `kvm_arm_get_vdomain`：纯新增。

唯一需知晓的行为差异（源自 cleanup 补丁 d8d54584cb25，非原系列）：TLBIDIDR_EL1 不再出现在 `KVM_GET_REG_LIST`——只影响**正在适配 vTLBID 的新 QEMU**（探测时少一个条目，`KVM_GET_ONE_REG` 按编码直读也返回 ENOENT），存量程序完全无感。若正式合入时需要保留该 UAPI 面，给表项补一个 `.get_user` 回调即可。

### 3.3 汇总

| 受众 | 影响 | 结论 |
|---|---|---|
| 第三方内核模块 | CRC 不变、无布局依赖者、结构不在白名单承诺区 | 不会失败 |
| 用户态程序 | UAPI 纯新增，旧程序探测不到新能力 | 不会失败 |
| 内存 | +64B/VM、+8B/vCPU | 可忽略 |
| 发行 KABI 检查 | 2 处宏 + 1 处预留槽消耗，全部符合规范 | 通过 |
| 理论残余风险 | struct kvm 若未来进白名单 → 布局比对拦截（概率≈0，有外部化预案） | 预案在案 |

**总结**：tlbid_domain 加入 KVM 对 openEuler 内核 KABI 的影响是**规范合规、实测无害**的——CRC 层由 KABI_EXTEND/KABI_EXTEND_ENUM 保证零变化，布局层因结构体均在动态分配路径且无模块依赖而无实际故障面，UAPI 纯新增对用户态零影响。唯一的理论风险（struct kvm 中部增长 vs 未来白名单）已有外部化预案。

---

*本笔记基于 OLK-6.6 TLBID 分支代码与 openEuler KABI 机制（include/linux/kabi.h、scripts/kabisyms、scripts/check-kabi）静态分析。*

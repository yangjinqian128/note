# KVM/arm64 LS64 指令触发 "ghes_notify_sea failed, err: -2" 问题分析案例

> 一份完整的线上问题定位案例复盘:从报错现象出发,经过三层问题演化、一次带过滤的调试打点、一条 ESR 位域证据链,最终定位到"上游修复的隐含假设在特定环境下不成立"。
>
> 代码基线:openEuler OLK-6.6(`/home/code/kernel`,`ls64-kvm` 分支)/ 主线 v7.4(`/home/code/atomgit/linux`)。

---

## 第 1 章 案例概述

### 1.1 现象

openEuler OLK-6.6 SP3 回合了 FEAT_LS64 相关 patch 后,在虚机(guest)里运行
`tools/testing/selftests/arm64/abi/hwcap` 的 LS64 用例,ST64B 指令处 guest dmesg 报:

```
ACPI: ghes_notify_sea failed, err: -2
```

| 事实 | 内容 |
|---|---|
| 主线 VM 没问题 | 同样跑 selftest,主线内核干净通过 |
| host 裸机没问题 | 不进虚机,直接跑 selftest 也正常 |
| selftest "通过"却报错 | 测试退出码正常,但 dmesg 里出现上面的报错 |

---

## 第 2 章 前置知识

### 2.1 FEAT_LS64 与 LD64B/ST64B 是什么

**它是什么**:ARMv8.7 引入的一组"64 字节单拷贝原子"load/store 指令:

- `LD64B Xt, [Xn]`:一次原子读 64 字节(结果放进 Xt 起的 8 个寄存器);
- `ST64B Xt, [Xn]`:一次原子写 64 字节(取 Xt 起的 8 个寄存器)。

**为什么需要它**:64 字节的原子访问主要面向**设备**(如网卡描述符、加速器队列)。普通 load/store 写 64 字节需要多条指令,不是原子的;LS64 一条指令完成,且要求目标地址 64 字节对齐。

**它有一个严格的限制**:目标内存必须是 **Device 内存或 Normal 非缓存(non-cacheable)内存**(除非 CPU 实现了 FEAT_LS64WB)。如果目标是普通缓存内存(Normal cacheable)——比如一块栈上的缓冲区——**指令本身就会触发一个 Data Abort**,而不是"执行出奇怪结果"。这个限制是架构故意的:原子性和内存属性的组合语义必须在硬件层面被拒绝。

**具体例子**:selftest 里的 `ls64_sigill()` 故意对栈上的一块普通缓冲区执行 LD64B/ST64B,期望拿到一个信号(SIGBUS)并忽略它——测试关心的只是"指令本身能不能被 CPU 接受"(即特性是否真的存在),而不是访问是否成功。

### 2.2 虚拟化下的两级地址翻译

**它是什么**:guest 里的一条访存指令,要经过两次翻译:

```
guest 虚拟地址 VA  ──(stage-1 翻译,guest 内核自己的页表)──▶  中间物理地址 IPA
中间物理地址 IPA  ──(stage-2 翻译,hypervisor 的页表)────▶  真实物理地址 PA
```

**为什么需要两级**:guest 内核以为自己管理着"物理内存",但实际上 guest 的"物理地址"(IPA)还需要 hypervisor 再翻译一次,才能真正访问主机内存。stage-1 页表是 guest 内核自己维护的;stage-2 页表由 KVM 维护。

**关键推论——"谁 fault 谁处理"**:

- stage-1 出错(guest 页表缺页/权限错)→ 异常取到 **guest 自己的 EL1**,guest 内核处理,KVM 根本看不到;
- stage-2 出错(IPA 没映射/权限拒绝)→ 异常由硬件路由到 **EL2**,进 KVM 处理。

本例中"host 裸机没事"就是因为裸机没有 stage-2,fault 在 EL1 就消化了。

### 2.3 Data Abort 与 ESR:异常发生的"现场报告"

**它是什么**:一条访存指令出错,CPU 会"取异常"(exception taken),把现场信息写入一组寄存器,其中最重要的是 **ESR_ELx(exception syndrome register,异常综合征寄存器)**——一份描述"发生了什么"的报告。

**ESR 的关键位域**(以本例实际值举例):

| 位域 | 位 | 含义 | 本例值 |
|---|---|---|---|
| EC | [31:26] | 异常类别 | 0x24 = Data Abort(来自低异常级) |
| IL | [25] | 指令集 | 1 = AArch64 |
| ISV | [24] | 指令综合征是否有效 | 0(LS64 类 trap 无有效 ISS) |
| **WnR** | [6] | **写访问标志** | LD64B=0 / ST64B=1 |
| **DFSC** | [5:0] | 数据 fault 状态码(见附录) | **0x35** = UAoEF |

另外两个地址寄存器:

- **FAR_EL2**:faulting 虚拟地址(guest VA);
- **HPFAR_EL2**:faulting 的 **IPA**。**注意:它只在"stage-2 翻译 fault"时有明确的更新语义**(见 4.5,这是本案的核心陷阱)。

### 2.4 guest 数据访问出错的"三层归属"模型(核心心智模型)

一条 guest 访存出错后,处理权可能落在三个地方——整个案例的所有代码路径都是围绕这个分流展开的:

```
guest 执行访存指令出错
│
├─ ① stage-1 fault(guest 页表问题)
│     → 异常取到 guest EL1,guest 内核自己处理(KVM 不可见)
│
├─ ② stage-2 fault(IPA→PA 的问题)
│     → 硬件路由到 EL2,进 kvm_handle_guest_abort()
│     → KVM 判断:自己修(建映射/模拟 MMIO),还是注入回 guest(③)
│
└─ ③ KVM 注入的"伪异常"
      → KVM 伪造 ESR/FAR/ELR,让 guest"以为自己真的发生了某个 fault"
      → guest 内核按正常 fault 流程处理(最终变成发给进程的信号)
```

**分辨依据**:异常取到哪个 EL + ESR 里的 DFSC。KVM 的全部逻辑可以浓缩成一句话:**拿到 ②,决定"自己修还是变成 ③",而 ③ 的 DFSC 是 KVM 选的。**

### 2.5 KVM 如何"注入"异常给 guest

**它是什么**:KVM 无法"让 guest 真的发生 fault",只能**伪造现场**:

1. 把 guest 当前的 PC 写入 ELR_EL1("回来时从这继续");
2. 把 PC 改成异常向量表的同步异常入口;
3. 把构造好的 ESR 写入 guest 的 ESR_EL1、地址写入 FAR_EL1;
4. guest 被重新调度运行时,就像自己刚取了一次异常一样处理。

**关键点:KVM 注入时可以选择 DFSC**。`kvm_inject_dabt()` 固定构造 DFSC=0x10(外部中止,external abort);本案例后来新加的 `kvm_inject_dabt_excl_atomic()` 注入 DFSC=0x35(UAoEF)。**注入的 DFSC 决定了 guest 怎么消化这个异常——这是本案报错与修复的分水岭。**

### 2.6 guest 内核如何消化异常

**它是什么**:guest 内核收到 Data Abort 后,`do_mem_abort()` 按 DFSC 查一张表 `fault_info[]`(arch/arm64/mm/fault.c),决定处理函数和最终发给进程的信号:

| DFSC | fault_info 表项 | 结果 |
|---|---|---|
| 0x04-0x07 | 缺页处理 | 正常按需分配 |
| 0x21 | alignment fault | SIGBUS |
| **0x35** | "implementation fault (unsupported exclusive)" | **SIGBUS(BUS_OBJERR)**——selftest 忽略它,静默 |
| **0x10** | do_sea | 走 RAS/SEA 路径(见 2.7)→ **打印报错** + SIGBUS |

**为什么 DFSC=0x35 是关键**:guest 内核已经为 0x35 准备好了"发 SIGBUS 给进程"的正确处理;而 0x10 会被当成"硬件平台级错误"走一条完全不同的、会打印告警的路径。

### 2.7 什么是 SEA 与 GHES(报错文案的来源)

**SEA(Synchronous External Abort,同步外部中止)**:DFSC 为 0x10 类的 fault,语义是"内存系统/平台层面出错了"(比如内存 ECC 错误),而不是"进程自己的访问非法"。

**GHES(Generic Hardware Error Source,通用硬件错误源)**:ACPI 规范里固件向 OS 报告硬件错误的标准接口。服务器平台通常配置"固件优先(firmware-first)"的 RAS:硬件错误先由固件处理,固件再通过 GHES 通知 OS。

**guest 为什么打印 `ghes_notify_sea failed, err: -2`**:guest 收到 SEA(0x10)后,`do_sea()` 会尝试通过 GHES 把错误交给"固件优先"机制处理。但 guest 是一个虚机,**没有真正的 GHES 固件**——`ghes_notify_sea()` 找不到任何注册的 GHES 源,返回 `-ENOENT`(即 -2),于是 guest 打印:

```c
pr_warn_ratelimited("ghes_notify_sea failed, err: %d\n", err);  /* acpi.c:409 */
```

**换句话说:这条报错本身是 guest 的"正常防御行为"——真正的异常是"guest 为什么收到的是 SEA(0x10),而不是 0x35"。** 这是本案最重要的判断陷阱(见 6.4)。

---

## 第 3 章 问题分析

LS64 访问普通缓存内存时,架构规定产生 **DFSC=0x35 的 UAoEF**(unsupported Exclusive or atomic access fault,不支持的独占/原子访问)。而**路由到哪个 EL 是"实现定义"(implementation-defined)**的(ARM ARM DDI0487 §C3.2.6)——华为平台在 VHE 虚机上把它路由到 **EL2**,于是 trap 直接进了 host 的 `kvm_handle_guest_abort()`，trap带的DFSC是0x35。

```
#define ESR_ELx_FSC_EXCL_ATOMIC  0x35
```

guest打印 `ghes_notify_sea failed, err: -2`，可以确认guest收到的是SEA(0x10)，而不是预期的0x35。
预期应该是`kvm_handle_guest_abort`对于0x35的DATA Abort异常，会原样注入guest。

在`kvm_handle_guest_abort`多抓一些信息，看看情况。


```
kvm_arch_vcpu_ioctl_run()
  └─ handle_exit(vcpu, ret)                          arm.c
      └─ handle_trap_exceptions()                    handle_exit.c
          └─ arm_exit_handlers[ESR_ELx_EC_DABT_LOW] = kvm_handle_guest_abort(vcpu)
                                                               mmu.c:1766
```

```
kvm_handle_guest_abort(vcpu)
│
├─ fault_status = esr & 0x3C                         1776    (DFSC 0x35 → 0x34)
│
│  ★ DBG1 "LS64DBG enter"(插在 1778 后,**过滤打印**:仅 0x35 /
│     S2 fault 且 ESR[12:11]≠0(LST 位)/ 白名单会拒的奇怪 FSC)
│     打印: esr / fsc(DFSC 全 6bit) / fsc_type / lst / s1ptw / ipa / hfar
│     判读: fsc==0x35 → 假设 B;fsc≠0x35(如 0x0f)→ 假设 A 实锤;
│           正常缺页/MMIO/S1PTW 不打印(启动期不刷屏)
│
├─ [1] HDBSS 短路                                    1781-1789
│      fsc_type==PERM && ISS2.HDBSSF → return 1       (0x35 不进)
│
├─ [2] 仅 FAULT 类: IPA 范围检查                     1791-1805
│      fault_ipa ≥ kvm_ipa_limit → kvm_inject_size_fault()
│      fault_ipa ≥ pgt->ia_bits  → kvm_inject_dabt()【0x10】 ★嫌疑注入点
│                                   (仅当 HPFAR 异常且 fsc_type==FAULT)
│
├─ [3] SEA 判定 kvm_vcpu_abt_issea()                 1806-1820
│      0x10/0x14-0x17/0x18… → kvm_handle_guest_sea / kvm_inject_vabt
│                                                      (0x35 不进)
│
├─ [4] FSC 白名单                                    1825-1835
│      fsc_type ∉ {FAULT,PERM,ACCESS} && !excl_atomic(esr)
│        → kvm_err "Unsupported FSC" → -EFAULT
│        ← 修复前 0x35 死在这;修复后 0x35 放行
│
├─ [4b] ★★ 0011:0x35 提前注入(白名单之后、memslot 判定之前)
│      excl_atomic(esr) → kvm_inject_dabt_excl_atomic(vcpu, hfar) → return 1
│      —— 与 stage-2 状态无关;HPFAR 可能为 0(实测),FAR 用 HFAR
│
├─ gfn / memslot / hva / writable                    1837-1842
│
│  ★ DBG2 "LS64DBG slot"(+3 行,插在 1842 后)
│     打印: gfn / hva / err_hva / writable / write_fault / s1ptw / isv
│     判读: err_hva=1 或 writable=0 → 进 [5] 错误分支
│
├─ [5] 错误分支: err_hva || (write_fault && !writable)     1843
│    │  ★ DBG2 "LS64DBG slot"(分支内部,**仅 0x35 / LST≠0 / S1PTW 时打印**,
│    │     普通 MMIO 错误路径不打印——启动期不刷屏)
│    │     打印: esr / gfn / hva / err_hva / writable / write_fault / s1ptw / isv
│    ├─ is_iabt        → -ENOEXEC → kvm_inject_pabt()  1850-1853
│    ├─ S1PTW=1        → kvm_inject_dabt(hfar)【0x10】 1855-1859 ★嫌疑注入点
│    ├─ hva 错 && CM   → kvm_incr_pc(跳指令)           1871-1875
│    └─ 否则           → io_mem_abort()                1883-1885
│         ├─ ISV=0(LS64 类 trap 通常如此):
│         │    ├─ REC vCPU  → kvm_inject_dabt()【0x10】 ★嫌疑注入点
│         │    ├─ QEMU 置了 RETURN_NISV → exit KVM_EXIT_ARM_NISV
│         │    └─ 否则      → kvm_pr_unimpl + -ENOSYS → QEMU 报错
│         ├─ patch 0005: DFSC∈{0x04-0x0F,0x2A-0x2B} 且 ESR[12:11]≠0
│         │              → exit KVM_EXIT_ARM_LDST64B 给 QEMU
│         └─ 常规 MMIO 模拟
│
├─ [6] virtcca_io_mem_abort()                        1888-1892
│      普通 VM: !vcpu_is_tec → 返回 -EPERM → 不拦截,继续
│
├─ [7] fsc_type==ACCESS → handle_access_fault()       1897-1901
│
└─ [8] user_mem_abort(vcpu, fault_ipa, memslot, hva, fault_status)  1903
     │
     │  ★ DBG3 "LS64DBG user_mem_abort"(插在 1499 前,**过滤打印**:
     │     仅 0x35 / LST 位≠0 的 S2 fault,正常缺页不打印)
     │     打印: esr / excl_atomic / lst
     │     判读: 出现且 excl_atomic=1 → 走注入主干
     │
     ├─ excl_atomic(esr)? → kvm_inject_dabt_excl_atomic(vcpu, hfar)
     │                                                  1499-1502 ← 修复主干
     │    │  ★ DBG4 "LS64DBG inject excl_atomic"(inject_fault.c:186+)
     │    │
     │    └─ kvm_inject_dabt(vcpu, hfar)              inject_fault.c:166
     │        └─ inject_abt64(): 构造 ESR=0x96000010(EXTABT)
     │           写 FAR_EL1 + ESR_EL1
     │            └─ [改写] esr = (esr & ~0x3F) | 0x35 → 写回 ESR_EL1
     │                └─ 交付: __kvm_adjust_pc → kvm_inject_exception
     │                    → enter_exception64()(不覆盖 ESR)
     │                    └─ guest 取异常: ESR_EL1.DFSC=0x35 ✓
     │
     └─ 其余: 正常建/修 S2 映射 → return 1 → guest 重执行
```

在4个点加打印，看看

```
LS64DBG enter:         esr=0x92000035 fsc=0x35 fsc_type=0x34 lst=0 s1ptw=0 ipa=0x0 hfar=0xffffedf44fc0
LS64DBG user_mem_abort: esr=0x92000035 excl_atomic=1 lst=0
LS64DBG enter:         esr=0x92000075 fsc=0x35 fsc_type=0x34 lst=0 s1ptw=0 ipa=0x0 hfar=0xffffedf44fc0
LS64DBG slot:          esr=0x92000075 gfn=0x0 hva=0xfffe77c00000 err_hva=0 writable=0
```

| 行 | ESR | 含义 |
|---|---|---|
| 1、2 | 0x92000035 | **LD64B** 的 trap:DFSC=0x35,**WnR=0(读)** → 白名单放行 → user_mem_abort → 注入 0x35 ✓ |
| 3、4 | 0x92000075 | **ST64B** 的 trap:DFSC=0x35,**WnR=1(写)** → 落入错误分支 → 后续注入了 0x10 ✗ |

在加了'KVM: arm64: Handle DABT caused by LS64* instructions on unsupported memory'之后，理论上**在 `user_mem_abort()` 顶部检测到 0x35 时,把 UAoEF 原样注入回 guest**:

```c
	if (esr_fsc_is_excl_atomic_fault(kvm_vcpu_get_esr(vcpu))) {
		kvm_inject_dabt_excl_atomic(vcpu, kvm_vcpu_get_hfar(vcpu));
		return 1;
	}
```

注入的 DFSC=0x35 → guest 查 `fault_info[0x35]` → SIGBUS → selftest 忽略 → 干净。

但是打印发现LD64B正常，但是ST64B错误，进了slot分支，最后给guest注入了0x10。

为什么会进错误分支？

'err_hva || (write_fault && !writable)' 这个判断中ST64B是写fault，且IPA是不可写的，第二个判断为true。
这里语义有问题，'writable'是看ipa的属性，但是ipa是0x0。

IPA读的是hpfar_el2的值，HPFAR_EL2理论上是存异常操作的物理地址，并且，这里是从硬件读取保存的。

```
static inline bool __get_fault_info(u64 esr, struct kvm_vcpu_fault_info *fault)
{
	u64 hpfar, far;

	far = read_sysreg_el2(SYS_FAR);

	/*
	 * The HPFAR can be invalid if the stage 2 fault did not
	 * happen during a stage 1 page table walk (the ESR_EL2.S1PTW
	 * bit is clear) and one of the two following cases are true:
	 *   1. The fault was due to a permission fault
	 *   2. The processor carries errata 834220
	 *
	 * Therefore, for all non S1PTW faults where we either have a
	 * permission fault or the errata workaround is enabled, we
	 * resolve the IPA using the AT instruction.
	 */
	if (!(esr & ESR_ELx_S1PTW) &&
	    (cpus_have_final_cap(ARM64_WORKAROUND_834220) ||
	     (esr & ESR_ELx_FSC_TYPE) == ESR_ELx_FSC_PERM)) {
		if (!__translate_far_to_hpfar(far, &hpfar))
			return false;
	} else {
		hpfar = read_sysreg(hpfar_el2);
	}

	fault->far_el2 = far;
	fault->hpfar_el2 = hpfar;
	return true;
}

static __always_inline phys_addr_t kvm_vcpu_get_fault_ipa(const struct kvm_vcpu *vcpu)
{
	return ((phys_addr_t)vcpu->arch.fault.hpfar_el2 & HPFAR_MASK) << 8;
}

fault_ipa = kvm_vcpu_get_fault_ipa(vcpu);
```

主线为什么没有问题？

主线同样加打印：

```
[  888.932274] LS64DBG enter: esr=0x92000035 fsc=0x35 lst=0 s1ptw=0 ipa=0x123e99000 hfar=0xffffe0a3e100 raw_hpfar=0x0                                                                                     [  888.932628] LS64DBG user_mem_abort: esr=0x92000035 excl_atomic=1 lst=0                                                           
[  888.932850] LS64DBG inject excl_atomic: addr=0xffffe0a3e100                                                                      
[  888.933065] LS64DBG enter: esr=0x92000075 fsc=0x35 lst=0 s1ptw=0 ipa=0x123e99000 hfar=0xffffe0a3e100 raw_hpfar=0x0               
[  888.933270] LS64DBG user_mem_abort: esr=0x92000075 excl_atomic=1 lst=0                                                           
[  888.933470] LS64DBG inject excl_atomic: addr=0xffffe0a3e100
```

openeuler hpfar等于0， 但是linux主线 hpfar不等于0。

需要对比openeuler和主线的hpfar的整个生命周期。

```
  OLK-6.6(现状,直读 HPFAR → 0)

  [CPU] guest ST64B → UAoEF(DFSC=0x35, WnR=1)取到 EL2
    └─ guest 退出路径(vhe/switch.c __guest_exit / nvhe host.S)
        └─ __populate_fault_info()                        hyp/switch.h:308
            └─ __get_fault_info(esr=0x92000075, &fault)   hyp/fault.h:44
                ├─ fault->far_el2  = read_sysreg_el2(SYS_FAR)
                │                   = 0xffffedf44fc0 (guest VA)✓
                │
                ├─ ★ 分歧点(旧版判定,只特判两种无效场景):
                │   if (!S1PTW && (errata834220 || fsc_type==PERM)) → AT 反推
                │   else → hpfar = read_sysreg(hpfar_el2)   ← 0x35 走这条
                │          └─ 硬件没填 → hpfar = 0x0
                │
                └─ fault->hpfar_el2 = 0x0                  ← 存了 0
    └─ …回到 host → kvm_handle_guest_abort()               mmu.c:1766
        ├─ fault_ipa = kvm_vcpu_get_fault_ipa(vcpu)
        │    = (0x0 & HPFAR_MASK) << 8 = 0x0              ← 用保存的 0 算出 ipa=0
        ├─ 白名单放行(0x35 特判)✓
        ├─ gfn = 0 >> 12 = 0
        ├─ gfn_to_memslot(kvm, 0) → 【只读 slot(flash)】
        ├─ writable=0, write_fault=1 → (write_fault && !writable)=true
        ├─ 错误分支:S1PTW=0 → io_mem_abort → ISV=0 → kvm_inject_dabt
        └─ guest 收到 DFSC=0x10 → do_sea → ghes_notify_sea=-ENOENT → 报错 ✗

  主线 master(含 fb8a3eba9c812 + 26fbdf3692271,AT 反推真实 IPA)

  [CPU] guest ST64B → UAoEF(DFSC=0x35, WnR=1)取到 EL2
    └─ guest 退出路径(vhe/switch.c __guest_exit / nvhe host.S)
        └─ __populate_fault_info()                        hyp/switch.h:463
            └─ __get_fault_info(esr=0x92000075, &fault)   hyp/fault.h:82
                ├─ fault->far_el2  = read_sysreg_el2(SYS_FAR)
                │                   = 0xffffedf44fc0 (guest VA)✓
                ├─ fault->hpfar_el2 = 0                   ← 先清空
                │
                ├─ ★ 分歧点(新版按 ARM ARM R_FKLWR 判定):
                │   __hpfar_valid(0x35)?
                │     translation? no | access-flag? no | S1PTW+PERM? no | addr_sz?
  no
                │   → false → 【不读硬件 HPFAR,改走 AT 反推】
                │
                ├─ __fault_safe_to_translate(0x35)?
                │     sea_ttw/secc_ttw? no | EXTABT+FnV? no → true
                │
                ├─ __translate_far_to_hpfar(FAR, &hpfar)  fault.h:26
                │    └─ AT S1E1R/S1E1A(FAR) → PAR_EL1
                │       └─ PAR_TO_HPFAR → hpfar = 真实 IPA(栈所在 RAM,如 0x40xxxxxx)
                │
                └─ fault->hpfar_el2 = 真实IPA | HPFAR_EL2_NS  ← 存真值+有效性标记
    └─ …回到 host → kvm_handle_guest_abort()               mmu.c:2415
        ├─ fault_ipa = kvm_vcpu_get_fault_ipa(vcpu)
        │    = FIELD_GET(HPFAR_EL2_FIPA, …) << 12 = 真实 IPA ← ipa 正确
        ├─ 白名单放行 ✓
        ├─ gfn = 真实IPA >> 12 → 【可写 RAM slot】
        ├─ writable=1 → 错误分支不成立
        ├─ user_mem_abort → excl_atomic 检查命中
        └─ kvm_inject_dabt_excl_atomic → guest 收到 DFSC=0x35
            → fault_info[0x35] → SIGBUS → ignore_signal → 静默 ✓

  分歧点一览

  同一个 trap(0x35),同一个硬件(HPFAR_EL2=0)
          │
          ├─ OLK:   __get_fault_info 旧版
          │         "只有 PERM/errata 才不可信" → 直读 → fault_ipa = 0
          │         → gfn=0 → 只读 slot → 错误分支 → 注入 0x10 → 报错
          │
          └─ 主线:  __get_fault_info 新版(R_FKLWR)
                    "0x35 不在 HPFAR 有效集合" → AT 反推 → fault_ipa = 真实 IPA
                    → 可写 RAM → user_mem_abort → 注入 0x35 → 静默
```

可以发现，主线会判断__hpfar_valid，只有以下几种情况才会使用HRFAR硬件的值：
 - Translation fault(DFSC 0x03-0x07)
  这类 fault 的本质是 stage-2 页表 walk 失败——没走到一个有效条目。HPFAR_EL2
  这个寄存器存在的意义就是记录"stage-2 翻译失败发生在哪个 IPA",硬件在 walk 失败点必然写入
  faulting IPA,否则 hypervisor 无从知道该给哪个地址建映射。
  - Access flag fault(DFSC 0x08-0x0B)
  walk 本身走完了(条目找到了),只是条目的 AF(访问标志)位是 0。它仍然归属于 stage-2
  翻译流程,架构规定 HPFAR_EL2 记录该 IPA——因为 hypervisor 接下来要按这个 IPA 找到条目、把 AF
  置 1 并重新执行。
  - S1PTW=1 的 Permission fault(DFSC 0x0C-0x0F)
  fault 的真正原因是 guest 的 stage-1 页表 walk 撞上权限问题,但因为 stage-2 使能,异常被报到了
  EL2。这时 stage-2 walk 是成功的——HPFAR_EL2 记录的是"guest 正在 walk 的那张页表页"的
  IPA。架构保证这种情形 HPFAR 被更新,hypervisor 才能定位到 guest 的页表页去处理。
  - Address size fault(DFSC 0x00-0x03,及 -1 的 0x25)
  被翻译的地址超出了配置的 IPA 宽度,walk 无法正常进行。架构仍要求把越界地址(截断后)写入
  HPFAR_EL2,hypervisor 才能报告"哪个地址越界"。
  - erratum 834220 的 CPU 上,translation fault 返回 false
  A57 erratum 会把 stage-1 权限 fault 误报成 stage-2 translation fault——此时 HPFAR
  里的值语义不可信,所以强制走 AT 重walk 去分辨真实归属。


### 3.1 硬件行为:UAoEF 被路由到 EL2

LS64 访问普通缓存内存时,架构规定产生 **DFSC=0x35 的 UAoEF**(unsupported Exclusive or atomic access fault,不支持的独占/原子访问)。而**路由到哪个 EL 是"实现定义"(implementation-defined)**的(ARM ARM DDI0487 §C3.2.6)——华为平台在 VHE 虚机上把它路由到 **EL2**,于是 trap 直接进了 host 的 `kvm_handle_guest_abort()`。

这正是上游修复 commit `2937aeec9dc5d` 的 commit message 所描述的:

> "It's implementation defined whether the target exception level is routed and is possible to implemented as route to EL2 on a VHE VM."

### 3.2 未修复时:白名单拒绝

`kvm_handle_guest_abort()` 拿到 trap 后,先过一道 **FSC 白名单**(mmu.c:1825-1835):KVM 只认识三类 stage-2 fault——翻译 fault(0x04)/权限 fault(0x0C)/访问标志 fault(0x08):

```c
	if (fault_status != ESR_ELx_FSC_FAULT &&
	    fault_status != ESR_ELx_FSC_PERM &&
	    fault_status != ESR_ELx_FSC_ACCESS) {
		kvm_err("Unsupported FSC: ...");
		return -EFAULT;
	}
```

0x35 不在其中 → host dmesg 打印 "Unsupported FSC" → 返回 -EFAULT → vCPU 运行循环以错误退出。

### 3.3 主线修复 2937aeec9dc5d 的思路

主线做了两件事:

1. **白名单接受 0x35**(esr.h 加 `esr_fsc_is_excl_atomic_fault()` 判定);
2. **在 `user_mem_abort()` 顶部检测到 0x35 时,把 UAoEF 原样注入回 guest**:

```c
	if (esr_fsc_is_excl_atomic_fault(kvm_vcpu_get_esr(vcpu))) {
		kvm_inject_dabt_excl_atomic(vcpu, kvm_vcpu_get_hfar(vcpu));
		return 1;
	}
```

注入的 DFSC=0x35 → guest 查 `fault_info[0x35]` → SIGBUS → selftest 忽略 → 干净。

注意两个细节,它们在第 4、5 章会成为伏笔:

- 注入用的地址是 **HFAR**(guest VA),不是 fault_ipa;
- 但注入**之前**必须通过 memslot/hva/writable 判定(走到 `user_mem_abort` 才轮得到它)——这里隐藏了对 HPFAR 可靠性的依赖。

---

## 第 4 章 回合与第二层问题(阶段二)

### 4.1 回合内容

上游 2026-01-19 的系列共 **6 个 patch**(详见附录 commit 表),在 OLK-6.6 上回合为:4 个 revert(清理 2025-05 中间版 MR)+ 6 个 patch 的适配版本,最后再加 1 个环境特有问题修复(0011)。回合要点:OLK-6.6 没有 `kvm_has_feat()`、没有 `__kvm_inject_sea()`,注入函数按 6.6 的 `inject_abt64` + ESR 改写实现。

### 4.2 实测:LD64B 好了,ST64B 仍报错

回合完成、编译零警告、selftest 交叉编译通过——但虚机里一跑,guest dmesg **依然**打印 `ghes_notify_sea failed, err: -2`,和修复前一样。

此时的关键观察是:**报错只出现在 ST64B,LD64B 已经好了**。这个不对称是后来破案的第一条线索。

### 4.3 调试打点设计:过滤优先

`kvm_handle_guest_abort()` 每个 guest 缺页、每次 MMIO 都进——无过滤的打印会把启动日志刷爆(第一次就踩了:S1PTW fault 和 MMIO 各是一次刷屏源)。最终的打点规则:

| 打点 | 位置 | 触发条件(过滤) |
|---|---|---|
| LS64DBG enter | 函数入口 | 0x35 / LST 位≠0 的 S2 fault / 白名单会拒的 FSC |
| LS64DBG slot | 错误分支内部首行 | 分支进入 且 0x35 / LST / S1PTW |
| LS64DBG user_mem_abort | 注入检查前 | 0x35 / LST |
| LS64DBG inject | 注入函数入口 | 无条件(本来只此一用) |

正常缺页与 MMIO 完全静默。

### 4.4 实测数据与 ESR 位域解读

```
LS64DBG enter:         esr=0x92000035 fsc=0x35 fsc_type=0x34 lst=0 s1ptw=0 ipa=0x0 hfar=0xffffedf44fc0
LS64DBG user_mem_abort: esr=0x92000035 excl_atomic=1 lst=0
LS64DBG enter:         esr=0x92000075 fsc=0x35 fsc_type=0x34 lst=0 s1ptw=0 ipa=0x0 hfar=0xffffedf44fc0
LS64DBG slot:          esr=0x92000075 gfn=0x0 hva=0xfffe77c00000 err_hva=0 writable=0 write_fault=1 s1ptw=0 isv=0
```

解码:

| 行 | ESR | 含义 |
|---|---|---|
| 1、2 | 0x92000035 | **LD64B** 的 trap:DFSC=0x35,**WnR=0(读)** → 白名单放行 → user_mem_abort → 注入 0x35 ✓ |
| 3、4 | 0x92000075 | **ST64B** 的 trap:DFSC=0x35,**WnR=1(写)** → 落入错误分支 → 后续注入了 0x10 ✗ |

**两条 trap 一模一样,只有 WnR 一位之差——路径却分道扬镳。**

### 4.5 逐环节走查:ST64B 被带偏的全过程

1. **白名单放行**:fsc_type=0x34 不属于三类,但新增的 excl_atomic 条件命中,放行 ✓(没有它,这里就是阶段一的 "Unsupported FSC")。
2. **HPFAR_EL2 = 0**:`fault_ipa = kvm_vcpu_get_fault_ipa()` 取到 **0**。保存链代码(`hyp/fault.h` 的 `__get_fault_info()`)对 0x35 走的是"直读 HPFAR_EL2"分支,硬件没填,就存了 0。**UAoEF 不是 stage-2 翻译 fault,架构不保证 HPFAR 更新**——`__get_fault_info()` 自己的注释只把 PERM fault 和 erratum 834220 列为"HPFAR 可能无效"的场景,**漏了 0x35 这第三种**。
3. **memslot 解析**:gfn = 0 → 命中 guest 物理 0 处的 memslot——在这个 VM 布局里它是**只读区**(writable=0,hva 有效)。
4. **错误分支判定**:`(write_fault && !writable) = (1 && 1) = true` → 进入"guest 写了只读内存"的错误分支。**语义完全错位**:0x35 与"写只读内存"毫无关系,却被这个判定拦截。
5. **错误分支内部**:S1PTW=0 → 非缓存维护 → `io_mem_abort()` → ISV=0(LS64 trap 无有效 ISS)→ 注入 **DFSC=0x10** 的 external abort。
6. **guest 侧**:0x10 → do_sea → GHES 找不到源(-ENOENT)→ **打印 `ghes_notify_sea failed, err: -2`** → SIGBUS 被 selftest 忽略("测试通过但报错")。

### 4.6 为什么主线没事(以及这件事的表述边界)

主线的测试 VM 在 guest 物理 0 处是**可写 RAM**:同样的 HPFAR=0 → gfn=0 → writable=1 → 跳过错误分支 → user_mem_abort → 注入 0x35 → 干净。

**重要边界**:主线的 HPFAR 是否也为 0,是**推断**而非实测——它和"主线没问题"相容,但并未被验证。为此专门做了一版主线 debug patch(`debug-mainline.patch`),其中 DBG1 增加了 `raw_hpfar`(直接 `read_sysreg(hpfar_el2)`)字段,一次运行即可同时验证"硬件是否填 HPFAR"和"保存链是否忠实"。

---

## 第 5 章 根因与修复(阶段三)

### 5.1 三个因素叠加才触发(缺一不可)

| # | 因素 | 内容 | 性质 |
|---|---|---|---|
| 1 | 硬件不填 HPFAR | 0x35 非 stage-2 属性 fault,架构不保证 HPFAR 更新,实测=0 | 合法实现行为 |
| 2 | VM 布局有只读 slot | guest 物理 0 处是只读 memslot → gfn=0 解析出 writable=0 | 环境配置(与主线测试 VM 不同) |
| 3 | 上游修复放置依赖 memslot 判定 | 注入在 user_mem_abort 内,须先通过 hva/writable 判定 | 上游修复的隐含假设 |

### 5.2 修复 0011:提前注入

`KVM: arm64: Inject UAoEF for LS64* aborts before memslot checks`(ls64-kvm 分支 tip `1d269573807d`):

```c
	/* FSC 白名单之后、srcu/memslot 判定之前 */
	if (esr_fsc_is_excl_atomic_fault(kvm_vcpu_get_esr(vcpu))) {
		kvm_inject_dabt_excl_atomic(vcpu, kvm_vcpu_get_hfar(vcpu));
		return 1;
	}
```

**为什么这样修是对的**:

- 0x35 由**指令本身**产生,与 stage-2 状态(memslot、writable、HPFAR)完全无关——guest 有权收到 UAoEF,无论 memslot 怎样;
- FAR 用 HFAR(guest VA,可靠),彻底绕开不可靠的 HPFAR;
- 三个叠加因素被一次性切断:HPFAR 填不填、slot 只读与否,都不再影响分流;
- user_mem_abort 里的检查保留作后备(与上游一致);对正常缺页/MMIO 零影响(条件只匹配 DFSC==0x35)。

### 5.3 遗留问题与待验证项

1. **主线的 raw_hpfar**:待用 `debug-mainline.patch` 实测,回答"硬件是否给 0、保存链是否忠实"(即"IPA=0 是否符合预期"的最终裁决);
2. **gfn=0 的只读 slot 是什么**:建议确认 QEMU 配置(常见为 edk2 flash/ROM 映射);
3. **方案 B(可选的上游方向改进)**:把 0x35 也纳入 `__get_fault_info()` 的 AT 反推分支(与 PERM fault 同等待遇),让 `fault_ipa` 对所有 0x35 都真实可靠——方案 A(提前注入)保证行为正确,方案 B 保证数据正确,两者可并存。

---

## 第 6 章 方法论总结

### 6.1 分层定位法

一次 guest 异常问题的排查顺序:

1. **判定归属层**:host dmesg 有无 KVM 痕迹(如 "Unsupported FSC")→ 有 = 第 ②/③ 层;无 = guest 内部消化;
2. **抓 ESR**:tracepoint `kvm_guest_fault` 或一行打印,拿到 EC/DFSC/WnR/ISV,对照附录 DFSC 表;
3. **沿调用栈逐分支走查**:把每个 `if` 的判定条件和 ESR 字段一一对应(本案例的调用栈图见附录);
4. **打点要过滤**:只对可疑 fault 打印,否则启动期刷屏(见 4.3 的两个坑);
5. **修复后对照三个表象**:报错消失、打印路径改变、行为符合语义。

### 6.2 "主线没问题"的三种含义(排查时必须区分)

| 含义 | 例子 |
|---|---|
| 代码正确 | 主线有修复,逻辑成立 |
| 恰好没踩中 | 主线 VM 布局不同,同样的脆弱代码没触发(本案!) |
| 环境不同 | 硬件/配置/QEMU 版本差异掩盖了问题 |

**本案教训:主线通过测试 ≠ 代码在所有环境正确。要审查修复的隐含假设,而不是满足于"主线能过"。**

### 6.3 修复的隐含假设审查清单

拿到一个上游修复,回退时问三件事:

1. 它**读**了哪些硬件寄存器?这些寄存器在所有实现下都可靠吗?(本案:HPFAR)
2. 它的**代码放置位置**依赖哪些前置判定?(本案:注入在 user_mem_abort,依赖 memslot 判定通过)
3. 哪些**环境差异**会让这些假设失效?(本案:gfn=0 的 slot 属性)

### 6.4 表象与根因

- **"writable 差异"(主线可写/openEuler 只读)是表象**:它来自 memslot 布局,不是内核代码差异——早期排查一度把方向带偏到 writable 计算上;
- **ghes 报错是表象**:`ghes_notify_sea -ENOENT` 是 guest 没有固件优先 RAS 的**正常结果**;真正的异常是"guest 为什么收到 0x10 而不是 0x35";
- **selftest 通过是表象**:`ignore_signal` 无条件吞 SIGBUS,退出码不可信,必须看 dmesg;
- **LD64B 正常是表象**:它只是 WnR=0 恰好绕开了错误分支,不代表路径正确。

### 6.5 调试打印的过滤设计

| 反模式 | 后果 | 对策 |
|---|---|---|
| 在 abort 入口无过滤打印 | 每个缺页/MMIO 一条,启动刷屏 | 按 ESR 特征过滤(0x35/LST/奇怪 FSC) |
| 把 S1PTW 纳入过滤条件 | 启动建页表时海量打印 | S1PTW 只在错误分支内部有意义 |
| 在错误分支首行无过滤打印 | 每次 MMIO(串口每字符)一条 | 分支内再按特征过滤 |

---

## 第 7 章 附录

### A. 上游系列 commit 表(2026-01-19,hisilicon)

| commit | 标题 | 作用 |
|---|---|---|
| `f174a9ffcd48d` | KVM: arm64: Add exit to userspace on {LD,ST}64B\* outside of memslots | MMIO 场景退出给用户态(KVM_EXIT_ARM_LDST64B=42) |
| `2937aeec9dc5d` | KVM: arm64: Handle DABT caused by LS64\* instructions on unsupported memory | **核心修复**:0x35 注入回 guest |
| `dea58da4b6fed` | arm64: Provide basic EL2 setup for FEAT_{LS64, LS64_V} | HCRX_EL2.EnALS/EnASR |
| `151b92c92a457` | KVM: arm64: Enable FEAT_{LS64, LS64_V} in the supported guest | guest 侧使能 |
| `58ce78667a641` | arm64: Add support for FEAT_{LS64, LS64_V} | HWCAP3_LS64 暴露 |
| `57a96356bb694` | kselftest/arm64: Add HWCAP test for FEAT_LS64 | 触发用例 |

openEuler 回合位于 `ls64-kvm` 分支:4 revert + 6 patch + 0011(环境适配修复),交付在 `/home/code/transit/ls64-backport/`。

### B. 完整调用栈(ls64-kvm,含 0011 修复与打点位置)

```
kvm_arch_vcpu_ioctl_run → handle_exit → handle_trap_exceptions
  └─ arm_exit_handlers[EC=0x24] = kvm_handle_guest_abort()      mmu.c:1766
      ├─ [1] HDBSS 短路(PERM+HDBSSF → return 1)
      ├─ [2] FAULT 类:IPA 范围检查
      ├─ [3] SEA 判定(kvm_vcpu_abt_issea)
      ├─ [4] FSC 白名单(0x35 由 excl_atomic 条件放行)          1825-1835
      ├─ [4b] ★0011:0x35 提前注入(hfar 作 FAR,return 1)        ← 修复主干
      ├─ gfn/hva/writable 判定
      ├─ [5] 错误分支:err_hva || (write_fault && !writable)    1843
      │     ├─ S1PTW → kvm_inject_dabt【0x10】← 嫌疑注入点
      │     └─ io_mem_abort(ISV=0 → REC 注入【0x10】/ NISV 退出 / -ENOSYS)
      ├─ [6] virtcca_io_mem_abort(普通 VM 返回 -EPERM,不拦截)
      ├─ [7] ACCESS 类 → handle_access_fault
      └─ [8] user_mem_abort(0x35 后备注入检查)                  1499-1502
guest: fault_info[DFSC] → 0x35:SIGBUS 静默 / 0x10:do_sea → ghes 报错
```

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

对于什么时候使用HPFAR的值，主线上传了fix：

https://lore.kernel.org/all/20250402201725.2963645-1-oliver.upton@linux.dev/

LS64指令访问normal内存时发生异常，HPFAR_EL2的值是UNKNOWN。这系列patch加了__hpfar_valid，只在协议规范
的HPFAR有效的场景才会使用硬件值，否则就会使用FAR的VA翻译成IPA。
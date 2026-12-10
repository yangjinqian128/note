# KVM ITS 翻译缓存与 GICv4 直排:pending 所有权脱节问题分析

> OLK-6.6 与主线 v7.4-rc1 对比 · 2026-12-09
> 代码基准:OLK-6.6 @ 5a6921970e86(/home/code/kernel);主线 v7.4-rc1-673(/home/code/atomgit/linux)
> 相关笔记:[[GIC_ITS_MSI_深度解析]](ITS 原理)、[[irq_bypass_analysis]](GICv4 直排与 irq_bypass)

---

## 目录

- [第〇章 背景与前置知识](#第〇章-背景与前置知识)
- [第一章 LPI 翻译缓存:为什么存在、如何工作](#第一章-lpi-翻译缓存为什么存在如何工作)
- [第二章 问题:两条注入路径的守卫不对称](#第二章-问题两条注入路径的守卫不对称)
- [第三章 窗口:入口守卫为何挡不住](#第三章-窗口入口守卫为何挡不住)
- [第四章 主线对比与修复方案](#第四章-主线对比与修复方案)
- [第五章 总结与自测](#第五章-总结与自测)

---

## 第〇章 背景与前置知识

### 0.1 从一个"消失的中断"说起

设想这样一个场景:

- 一台 arm64 虚拟机,直通了一块 VFIO 网卡,硬件支持 GICv4,已经建立了**直排(direct injection)**——网卡的中断不经 KVM 软件,由物理 ITS 直接投递进虚拟机。
- 某天虚拟机做热迁移/故障切换(failover),宿主的 QEMU 在切换瞬间通过 `KVM_SIGNAL_MSI` 接口替设备"补发"了一次 MSI 中断。
- ioctl 返回成功(内核报告中断已送达),但虚拟机里的驱动却超时了——**中断"消失"了**。

为什么会这样?答案藏在 KVM 的一条"捷径"里:为了加速 MSI 注入,KVM 缓存了 ITS 的翻译结果,而这条缓存路径在处理"已直排"的中断时,漏掉了一个和姊妹路径一致的判断。要理解这一点,需要先补几块基础。

### 0.2 中断、MSI 与 LPI:基础概念

**中断**是设备通知 CPU"有事情需要处理"的机制。传统上,每个设备占用一条**物理中断线(IRQ line)**,通过拉高/拉低电平(level)或产生边沿(edge)来触发。

**MSI(Message Signaled Interrupt,消息信号中断)**改变了这个模型:设备不再"拉线",而是**往一个特定地址写一次数据**(像寄一封信)。写哪个地址、写什么数据,由系统在设备初始化时配置。这封信被中断控制器收到后,被解释为一个中断请求。

MSI 的好处:

1. 不再需要共享中断线,避免了中断共享带来的"所有设备的中断处理函数都要跑一遍"问题;
2. 一个设备可以分配多个 MSI(PCIe 设备最多 32 个),对应多队列网卡的多个向量。

在 GICv3 体系里,MSI 对应的就是 **LPI(Locality-specific Peripheral Interrupt,局部外设中断)**。LPI 有两个特点:

- **数量巨大**(最大 8192 个),远超传统 SPI(共享外设中断)的编号空间;
- **没有固定的线号**——"哪个设备事件对应哪个 LPI"不是出厂定死的,而是**运行时配置**的。

谁来负责这个运行时配置?这就是下一节的主角:ITS。

### 0.3 ITS:为什么需要一个"翻译服务"

LPI 数量多、映射关系可变,直接沿用"线号 = 中断号"的模型不现实。GICv3 引入了 **ITS(Interrupt Translation Service,中断翻译服务)**,专门做一件事:**把设备侧的 MSI 消息翻译成具体的中断请求**。

ITS 维护三张表(配置在内存中,由软件填写):

| 表 | 作用 | 类比 |
|---|---|---|
| 设备表(Device Table, DTE) | 按设备 ID(devid)找到该设备的中断翻译表 | 快递站按寄件人找到订单本 |
| 中断翻译表(Interrupt Translation Table, ITE) | 按事件 ID(eventid)找到对应的 LPI 号和目标 CPU | 订单本里按单号找到收件人和地址 |
| 集合表(Collection Table, CT) | 把"目标 CPU"映射到具体的处理器 | 地址簿 |

翻译过程(设备写门铃 → 中断):

```
设备写 MSI 门铃地址(携带 devid + eventid 编码在地址和数据里)
      │
      ▼
  物理 ITS 查 DTE[devid] → 找到 ITE 表
      │
      ▼
  ITE[eventid] → { LPI 号, 目标 CPU }
      │
      ▼
  向目标 CPU 的 redistributor 投递该 LPI
```

设备每次写门铃,**ITS 都要完成这整套查表翻译**。这个"每次都要翻译"的成本,在后面理解缓存动机时很重要。

### 0.4 虚拟机里的 ITS:KVM 如何接住 MSI

虚拟机运行时,ITS 由 KVM 软件模拟(称为 **vITS**)。guest 通过写 ITS 命令队列来配置它的 DTE/ITE/CT 表,这些操作都会被 KVM 拦截并解析,维护一套**软件 ITS 模型**。

那么在虚拟化场景下,一次 MSI 中断有哪几条投递路径?这是全篇的"地图",先建立整体认知:

```
                    ┌─────────────────────────────────────────┐
                    │           一次 vLPI 的投递路径            │
                    └─────────────────────────────────────────┘
  路径① guest 自注入:guest 的 ITS INT 命令
        guest 写 GITS_CWRITER → KVM 解析命令 → vgic_its_trigger_msi()

  路径② 宿主软件注入(本文主角):
        (a) QEMU 调 KVM_SIGNAL_MSI ioctl      ┐
        (b) irqfd 路由注入(KVM_IRQ_ROUTING_MSI)┤→ kvm_set_msi()
                                              ┘   → vgic_its_inject_msi()
                                                      ├─ 先查翻译缓存(本文问题所在)
                                                      └─ 未命中则全量解析 → vgic_its_trigger_msi()

  路径③ GICv4 直排:设备写物理 ITS 门铃 → 物理 ITS 直接投递进 vPE,
        全程不经 KVM 软件(见 0.5)
```

路径②的两个入口在源码中的位置:

- `KVM_SIGNAL_MSI` ioctl:OLK 在 `virt/kvm/kvm_main.c:5489`,处理函数 `kvm_send_userspace_msi()` 在 `virt/kvm/irqchip.c:47`(注意:上游主线这个函数叫 `kvm_signal_msi()`,OLK 改了名);
- irqfd:OLK 在 `arch/arm64/kvm/vgic/vgic-irqfd.c:108` 的 `kvm_set_msi()`。

两条入口最终都汇聚到 `vgic_its_inject_msi()`(OLK `vgic-its.c:977`)。

**为什么需要路径②?** 因为虚拟机里不只有直通设备。模拟设备(如 QEMU 模拟的 virtio)产生中断时,需要一条"宿主替设备说句话"的通道;迁移、failover 等场景也要靠它。`KVM_SIGNAL_MSI` 的返回值约定:成功(中断已投递)返回 1,guest 屏蔽了该中断返回 0。

### 0.5 GICv4 直排(direct injection)与 irq->hw

路径②虽然功能齐全,但有一个代价:**每次中断都要进出 KVM**。设备产生中断 → 宿主抢下 CPU → KVM 翻译注入 → 再调度 guest。对高吞吐设备(网卡),这是明显的开销。

GICv4 提供了 **direct injection(直排)**:把虚拟机的 vCPU 当作一个 **vPE(virtual PE)** 映射到物理 redistributor 上,设备直接写**物理 ITS 的门铃**,物理 ITS 翻译后**直接投递进 vPE**——设备中断全程硬件完成,不需要退出 guest。

KVM 侧配合的机制是 **irq_bypass** 框架(详见 [irq_bypass_analysis.md](irq_bypass_analysis.md)):VFIO 作为 producer 注册,`kvm_vgic_v4_set_forwarding()`(OLK `vgic-v4.c:477`)作为 consumer 建立转发,把一个 vLPI 映射到一个物理 LPI(`its_map_vlpi()`),并打上标记:

```c
/* include/kvm/arm_vgic.h — struct vgic_irq 的关键字段 */
bool pending_latch;      /* :181 软件 pending 锁存 */
bool hw;                 /* :186 该虚拟中断是否已绑定物理中断 */
unsigned int host_irq;   /* :190 对应的宿主(物理)中断号 */
```

**`irq->hw == true` 就是这个笔记的核心标志位**:它表示"这个 vLPI 已经直排,它的中断状态由物理 GIC 说了算"。

### 0.6 pending 的所有权:软件锁存与物理 GIC 的两本账

中断有"挂起(pending)"状态:中断产生了、但 CPU 还没来得及处理,它就 pending 着。

对于普通(软件模拟)中断,pending 记在 KVM 的软件状态里,`pending_latch` 就是那个"挂起锁存器":软件注入时把它置 true,guest 侧做 EOI 时再清掉。**KVM 是这本账的唯一记账人**。

对于直排(`hw == true`)中断,情况变了:**物理 GIC 开始记账**。设备门铃 → 物理 ITS → vPE,这套链条上的 pending 状态活在硬件里。软件里那本账(`pending_latch`)不再是权威,直排专属的 vgic_v4 flush/sync 只做 vPE 调度,**不消费 `pending_latch`**。

于是有了本文的核心冲突:**一个已经直排的中断,如果还有人在软件账本上记 pending,这笔账只能走通用 LR 通道——而那条通道对 hw 中断是错的(畸形 LR、双重记账、保存时被硬件状态覆盖),行为不确定**(2.4 展开)。正确的做法是"代记账":通过 `irq_set_irqchip_state(host_irq, IRQCHIP_STATE_PENDING, true)` 让物理 GIC 把 pending 置上。记住这句话,第二章的"守卫"就是干这个的。

---

## 第一章 LPI 翻译缓存:为什么存在、如何工作

### 1.1 为什么需要缓存:KVM_SIGNAL_MSI 的热路径

回到 0.3 的伏笔:一次 MSI 注入,`vgic_its_inject_msi()` 的"全量解析"路径要做什么?

1. 拿 `its_lock` 互斥锁(串行化所有 ITS 操作);
2. 按门铃地址找到对应的 vITS(`vgic_msi_to_its()`);
3. 模拟物理 ITS 的查表:**读 guest 内存**里的 DTE、ITE,逐级找到 LPI 和目标 vCPU(`vgic_its_resolve_lpi()`)。

第 3 步很重:读 guest 内存意味着要走 KVM 的 GPA→HPA 翻译,还要处理缺页。而 QEMU 在模拟大量设备中断时,同一个 devid/eventid 会被**反复注入**。每次都重走全量解析,是纯浪费。

于是 KVM 引入了 **LPI 翻译缓存(translation cache)**:把"最近翻译过的 devid/eventid → LPI"记下来,下次同样的注入直接命中,跳过查表。缓存是**尽力而为(best effort)**的优化——缓存条数有限,满了按 LRU 淘汰;失效了也无所谓,大不了走慢路径重新解析。

### 1.2 OLK-6.6 的实现:链表 LRU + (门铃, devid, eventid)

缓存条目结构(OLK `arch/arm64/kvm/vgic/vgic-its.c:184`):

```c
struct vgic_translation_cache_entry {
	struct list_head	entry;      /* LRU 链表节点 */
	phys_addr_t		db;         /* 门铃地址 */
	u32			devid;
	u32			eventid;
	struct vgic_irq		*irq;   /* 翻译结果:指向 vgic_irq(持有一个引用) */
};
```

要点:

1. **键是 (db, devid, eventid) 三元组**——`db` 是门铃地址,因为一台虚拟机可以有多个 vITS,必须先确认门铃属于哪个 ITS;
2. **值是指针**,直接指向 `struct vgic_irq`,并**额外持有一个 kref 引用**(`vgic_get_irq_kref()`),防止中断对象被提前释放;
3. 组织为**链表 LRU**:命中时移到表头(`vgic_its_check_cache()`,OLK `vgic-its.c:680`),淘汰时取表尾;
4. OLK 还有一个自研扩展 `CONFIG_KVM_ARM_MULTI_LPI_TRANSLATE_CACHE`:按 CPU 把缓存分成多个桶(`lpi_translation_cache[cacheid]`,每个桶一把 `lpi_cache_lock`),减少多核下的锁竞争。主线没有这个扩展。

缓存写入入口 `vgic_its_cache_translation()` 在 `vgic_its_resolve_lpi()` 的**末尾**被调用(OLK `vgic-its.c:887`)。也就是说:**凡是走全量解析的地方,解析成功后都会顺手缓存一笔**。记住这一点,第三章的窗口正是从这里来的。

### 1.3 主线的演进:xarray 重构

主线在 2024 年底(Keisuke Nishimura 的系列,如 `be7e611274224b` "KVM: arm64: vgic-its: Add error handling in vgic_its_cache_translation",2024-12-03)把缓存从"全局链表"重构为**每个 ITS 一个 xarray**(主线 `vgic-its.c:546`):

- 键简化为 **(devid, eventid)**(xarray 挂在 ITS 上,不再需要 db 字段);
- 查找用 **RCU 读锁 + `xa_load()` + `vgic_try_get_irq_ref()`**,不再抢缓存锁;
- 写入需要持有 `its_lock`,并处理并发重复缓存的引用泄漏。

重构动机是修锁竞争与引用计数问题(如 `ad362fe07fecf` "KVM: arm64: vgic-its: Avoid potential UAF in LPI translation cache",2024-01-04,给缓存命中路径补上了 `vgic_put_irq()` 防 UAF)。但**缓存的本职工作没有变**:命中 → 返回 `vgic_irq` 指针,省掉查表。

### 1.4 入口守卫:"不缓存直排中断"

既然直排中断的注入必须走物理 GIC(见 0.6),那缓存里存一个 `hw == true` 的中断就是**有害**的:命中它的人会被引导去做软件 latch。所以缓存入口有一道守卫,**两棵树都有**:

```c
/* vgic_its_cache_translation() 开头
 * OLK: vgic-its.c:727-728    主线: vgic-its.c:578-579
 */
	/* Do not cache a directly injected interrupt */
	if (irq->hw)
		return;
```

设计意图很清晰:**缓存只服务软件注入路径,而软件注入路径不该碰上 hw 中断;万一碰上了(比如翻译发生时中断恰好已直排),干脆不缓存**。

读到这里你可能会问:入口都拦住了,那本文开头说的"缓存路径漏了守卫"还有什么问题?——答案是:**入口守卫拦得住"进来"的,拦不住"先放进缓存、后来才变成 hw"的**。这正是第二、三章要展开的。

---

## 第二章 问题:两条注入路径的守卫不对称

### 2.1 注入总流程:缓存优先、解析兜底

宿主注入入口 `vgic_its_inject_msi()`(OLK `vgic-its.c:977`)的结构:

```c
int vgic_its_inject_msi(struct kvm *kvm, struct kvm_msi *msi)
{
	...
	/* 第一步:先试缓存 */
	if (!vgic_its_inject_cached_translation(kvm, msi))   /* OLK vgic-its.c:982 */
		return 1;          /* 命中,已投递,成功返回 */

	/* 第二步:未命中,走全量解析 */
	its = vgic_msi_to_its(kvm, msi);
	...
	mutex_lock(&its->its_lock);
	ret = vgic_its_trigger_msi(kvm, its, msi->devid, msi->data);
	mutex_unlock(&its->its_lock);
	...
}
```

```
              vgic_its_inject_msi()
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
 inject_cached_translation    vgic_its_trigger_msi
 (命中缓存,无 its_lock)        (拿 its_lock,全量解析)
        │                             │
        ▼                             ▼
 irq->pending_latch = true    if (irq->hw) → 转物理 GIC
        │                     否则 → pending_latch = true
        ▼
 vgic_queue_irq_unlock()
```

> 完整的、带 file:line 的调用栈全景(宿主两个入口的汇聚与分流、set_forwarding 窗口、guest INT 对照)见 [附 B](#附-b问题调用栈全景带-fileline)。

### 2.2 姊妹路径 trigger_msi 的守卫及其起源

`vgic_its_trigger_msi()`(OLK `vgic-its.c:930`)是全量解析路径的终点,它在解析出 `irq` 后**先检查是否直排**:

```c
	/* OLK vgic-its.c:941-946    主线 vgic-its.c:700-705 */
	if (irq->hw)
		return irq_set_irqchip_state(irq->host_irq,
					     IRQCHIP_STATE_PENDING, true);

	raw_spin_lock_irqsave(&irq->irq_lock, flags);
	irq->pending_latch = true;
	vgic_queue_irq_unlock(kvm, irq, flags);
```

`irq_set_irqchip_state(host_irq, IRQCHIP_STATE_PENDING, true)` 就是 0.6 说的"代记账":让物理 GIC 把这个中断置为 pending,后续由直排链路交付。

这道守卫的起源可以追溯到 GICv4 落地的年代:`1b7fe468b0ca6` "KVM: arm/arm64: GICv4: Handle INT command applied to a VLPI"(2017-11-10)。

注意一个关键事实:`vgic_its_trigger_msi()` 有**两个调用者**:

1. 宿主注入路径(上面的 `vgic_its_inject_msi()`,OLK `vgic-its.c:977`);
2. **guest 自己的 ITS INT 命令**(`vgic_its_cmd_handle_int()`,OLK `vgic-its.c:1660`)。

也就是说:**"对一个已直排的 LPI 走软件注入"是被明确定义并支持的行为**——guest 完全可以一边享受着直排,一边自己发 INT 命令(比如软件触发的"自中断")。守卫的存在证明了这种场景的合法性,而守卫的实现定义了它的正确语义:**转发给物理 GIC**。

### 2.3 缺失守卫的 cached 路径(代码事实)

再看缓存路径(OLK `vgic-its.c:952-968`,主线 `vgic-its.c:711-731`):

```c
int vgic_its_inject_cached_translation(struct kvm *kvm, struct kvm_msi *msi)
{
	struct vgic_irq *irq;
	unsigned long flags;
	phys_addr_t db;

	db = (u64)msi->address_hi << 32 | msi->address_lo;
	irq = vgic_its_check_cache(kvm, db, msi->devid, msi->data);
	if (!irq)
		return -EWOULDBLOCK;   /* 未命中,退回慢路径 */

	raw_spin_lock_irqsave(&irq->irq_lock, flags);
	irq->pending_latch = true;        /* ← 无条件软件 latch */
	vgic_queue_irq_unlock(kvm, irq, flags);
	vgic_put_irq(kvm, irq);

	return 0;
}
```

这个函数有**两个调用点**,而且都缺守卫:

1. irqfd 原子快速路径 `kvm_arch_set_irq_inatomic()`(OLK vgic-irqfd.c:163)在中断上下文**直呼**它——这是 irqfd 注入的指定热路径,缓存未命中才回落 workqueue 全量路径;
2. `vgic_its_inject_msi()` 把它当慢路径预检(vgic-its.c:982)。

也就是说:缺守卫的不是旁路,而是 irqfd 注入的**热路径**;有守卫的 `trigger_msi` 反而是回落慢路径。

两棵树都没有 `if (irq->hw)` 判断。对照表:

| | `vgic_its_trigger_msi`(慢路径) | `vgic_its_inject_cached_translation`(缓存路径) |
|---|---|---|
| hw 守卫 | ✅ 有(2017 年至今) | ❌ 无 |
| hw 中断的处理 | 转发物理 GIC | 软件 latch(无人认领) |
| 正常中断的处理 | 软件 latch | 软件 latch(一致) |

**代码事实小结**:同一套注入语义,走哪条路径取决于翻译缓存是否命中——而行为却不同。只要缓存里出现 `hw == true` 的中断,缓存路径就会把它当普通中断处理。

### 2.4 为什么 hw 中断走软件 latch 会出问题(原理)

先回答一个自然的问题:软件注入的 `pending_latch` 是怎么送到 guest 的?交付链是完整的:

```
pending_latch = true
   → vgic_queue_irq_unlock()            (vgic.c:355)  挂 ap_list + kick vCPU
   → kvm_vgic_flush_hwstate()           (vgic.c:1040)
   → vgic_flush_lr_state()              (vgic.c:851)
   → vgic_v3_populate_lr()              (vgic-v3.c:110)
        if (allow_pending && irq_is_pending(irq))   ← irq_is_pending 对边沿中断 = pending_latch
            val |= ICH_LR_PENDING_BIT;
            irq->pending_latch = false;             ← 边沿中断置入 LR 时清 latch
   → LR.vINTID = LPI 号(GICv3 的 LR vINTID 是 24 位,能容纳 8192+ 的 LPI)
   → guest 的虚拟 CPU 接口看到 pending → 中断送达
```

**对普通(hw == false)LPI,这条链完全正常**——走缓存路径继续软件注入,没有任何问题。

但对 **hw == true 的 LPI**,同一条链会出三件事:

1. **走错通道、生成畸形 LR**:`vgic_v3_populate_lr` 对 hw 中断会加 `ICH_LR_HW` 位并填物理中断号 `irq->hwintid`(vgic-v3.c:131-137)。而 GICv4 转发的 vLPI 的 `hwintid` **从未被赋值**(`set_forwarding` 只置 `hw=true, host_irq=virq`,vgic-v4.c:525-527;`hwintid` 只在 SPI 路径 `kvm_vgic_map_irq` 赋值,LPI 对象 kzalloc 出来是 0)→ LR 得到 HW 位 + **pINTID=0** + vINTID=LPI + PENDING 的畸形条目。guest 可能经它收到中断,但 EOI/fold 时 KVM 会把"物理中断 0"当真做状态同步,行为错乱。
2. **双重记账**:物理 ITS 独立维护该 VLPI 的 pending(真实门铃直排),LR 里又给一份——同一中断两条账,可能重复投递。
3. **保存时蒸发**:迁移/ITS 保存路径 `vgic_v3_save_pending_tables`(vgic-v3.c:433-435)对 hw 中断**以硬件状态覆盖软件 latch**(`vgic_v4_get_vlpi_state`);物理 ITS 当时若没有这笔 pending,注入在保存时丢失。

对照 `trigger_msi` 的守卫语义(2.2):软件触发 hw 中断的**唯一正确通道**是 `irq_set_irqchip_state(host_irq, PENDING, true)`——直接让物理 ITS 记账。缓存路径绕开它,不是"软件注入照常工作",而是"软件注入走了错误通道"。

**个人推断(非代码事实)**:上游设计上认为入口守卫(1.4)已保证"缓存里没有 hw 中断",所以缓存路径不需要守卫。这个推理链在下一章会被打破。

---

## 第三章 窗口:入口守卫为何挡不住

### 3.1 set_forwarding 的执行顺序:先缓存、后置 hw

入口守卫检查的是**写入缓存那一刻**的 `irq->hw`。那么有没有可能:写入时 `hw == false`(守卫放行),写入之后 `hw` 变成了 true,而缓存条目还在?

看建立直排的函数 `kvm_vgic_v4_set_forwarding()`(OLK `vgic-v4.c:477`,主线 `vgic-v4.c:430`)——它是 irq_bypass 的 consumer 回调,VFIO 注册 producer 时触发:

```
kvm_vgic_v4_set_forwarding()
 │
 ├─ 1. vgic_its_resolve_lpi()          ← 全量解析 devid/eventid → vLPI
 │       └─ 末尾调 vgic_its_cache_translation()   (OLK vgic-its.c:887 / 主线 :661)
 │              └─ 此刻 irq->hw == false,入口守卫放行 → ★ 翻译被缓存 ★
 │
 ├─ 2. its_map_vlpi(virq, &map)        ← 向物理 ITS 建立 vLPI→物理 LPI 映射
 │
 └─ 3. irq->hw = true                  (OLK vgic-v4.c:525 / 主线 :489)
        └─ 之后没有任何缓存失效操作
```

**代码事实**:第一步的缓存发生在 `hw` 置位**之前**,且第三步之后函数里没有"把这个 irq 从缓存摘掉"的代码。

两个容易混淆的点,澄清如下:

1. **"先映射、后置 hw"是必须的、正确的设计**:`its_map_vlpi()` 是物理 ITS 侧的硬件操作(在 irq-gic-v3-its.c 中建立 VLPI 映射),`irq->hw = true` 是 KVM 软件模型(`struct vgic_irq`)的记账标志。标志必须在映射成功之后置位——否则映射失败时虚拟中断会挂着 `hw == true` 却没有硬件背书,软件注入被禁用、直排又不存在,中断彻底断流。问题不在 ②③ 的顺序,而在 ① 的缓存发生在两者之前、且 ③ 之后没有摘除。
2. **该时序每次首次建立直排都会发生**:入口是 VFIO 注册 irq_bypass producer(直通设备初始化、热迁移目的端恢复、guest 重配 MSI 后重新注册)→ `kvm_arch_irq_bypass_add_producer()`(arm.c:3547)→ `set_forwarding()`。对该 (devid, eventid) 的第一次调用,resolve 时刻 `hw` 必然为 false → 翻译必然入缓存;随后同一调用内 `hw` 被置 true,陈旧条目正是这次调用自己留下的。后续重复注册时入口守卫能挡住"新缓存",但挡不住已存在的陈旧条目。

另外,窗口比"set_forwarding 自己的 resolve"更宽:**任何在转发建立之前调用过 `vgic_its_resolve_lpi()` 的路径**(guest 的 ITS INT 命令、ITS 表保存/恢复、宿主慢路径注入——vgic-its.c:887 无条件缓存)都会留下该翻译的缓存条目,转发建立后全部变成陈旧 hw 条目。

### 3.2 两类窗口

**(a) 结构性陈旧条目(确定性产生,不是竞态)**

首次为某个 devid/eventid 建立直排时,上面的顺序**必然**执行:翻译先入缓存,随后 hw 置位。于是从转发建立那一刻起,缓存里**稳定地**存在一个 `hw == true` 的条目,一直持续到该条目被 LRU 淘汰、或缓存被整体失效(ITS 关闭/启用、GITS_BASER 变更等)为止。这不是一个转瞬即逝的竞态,而是一个**持久状态**。

**(b) 竞态窗口(小)**

另一个更窄的窗口:缓存查找与 `set_forwarding` 并发。`vgic_its_check_cache()` 命中后、`irq->hw` 被置位前的瞬间,注入方已经拿到了 irq 指针。不过这个窗口与 (a) 相比是次要的——(a) 已经把问题变成了"命中即可触发"。

### 3.3 命中条件:宿主软件注入何时发生在 hw 直排期间

有陈旧条目还不够,还得有人**用软件路径注入这个 (db, devid, eventid)** 才会踩中。诚实地讲,这需要特定时机:

- **稳态直排下不会发生**:设备门铃直接敲物理 ITS,不经过 `vgic_its_inject_msi()`,自然也不会查缓存;
- **触发集中在 bypass 生命周期的边缘**:
  - 转发**建立与拆除前后**(VFIO producer 注册/注销的窗口);
  - **热迁移**:目的端恢复 ITS 表 → VFIO 重新建转发 → 迁移收尾/failover 期间的补发注入;
  - **guest 复位/重配置**、QEMU 主动向 irqfd eventfd 写入的注入;
- 这类场景的合法性由 2.2 的事实背书:`trigger_msi` 的 hw 守卫自 2017 年就存在,说明"对 hw LPI 走软件注入"本就是内核承诺支持的场景。VMM 何时注入由用户态决定,**内核不可控**——内核能做的只有保证两条路径行为一致。

**为什么生产环境几乎观察不到(三点,层层收窄):**

1. **路径不相交**:`set_forwarding` 的触发链是 irq_bypass producer 注册(OLK 里只有 VFIO pci/ubus、vhost-vdpa、网卡直通驱动在调 `irq_bypass_register_producer`,如 vfio_pci_intrs.c:521)+ KVM irqfd consumer 匹配。**QEMU 模拟设备(virtio 等)没有 producer**——它们用 irqfd 也只是 consumer,不会走到 `kvm_arch_irq_bypass_add_producer`。所以占 KVM_SIGNAL_MSI 绝大多数的模拟设备注入,命中的缓存条目 hw 永远是 false,软件注入完全正常。陈旧 hw 条目**只可能**来自直通设备的转发建立。
2. **撞车条件苛刻**:同一个 (devid, eventid) 既要被 set_forwarding 置过 hw(直通设备),又要有宿主软件注入(模拟设备共用同一翻译,或直通设备 irqfd 在 bypass 生命周期边缘被触发)。两者通常互斥:一个翻译要么归直通设备(走物理门铃),要么归模拟设备(走软件注入)。撞车只出现在 failover/迁移过渡等边界配置。
3. **症状静默**:即使撞上,后果也是"不确定"(可能送达/重复/保存时丢),无崩溃、无 WARN——"没出问题"可能只是"没被观察到"。trigger_msi 守卫 2017 年就存在、缓存路径缺失从缓存诞生(2019)至今无人报告,正是触发面窄 + 症状静默的结果。这不改变它是真实的不一致。

**注入向量的精确化(重要修正):**

KVM_SIGNAL_MSI 这条 QEMU ioctl 路径**基本出局**——用它的是模拟设备(翻译永不置 hw),置 hw 的是直通设备(不用它)。真正可能与陈旧 hw 条目撞车的是**直通设备自己的 irqfd**:

```
VFIO 注册 producer(vfio_pci_intrs.c:521)
  → set_forwarding:resolve→缓存 → its_map_vlpi → hw=true   ★ 陈旧条目已生成
        │
        │  its_vlpi_map 内部:its_send_discard + its_send_vmapti
        │  = ITS 把该 event 从宿主 LPI 映射切换为 vPE 映射(门铃地址不变,
        │    重路由发生在 hw=true 之前)→ 之后设备新 MSI 直达 vPE
        │
        ▼
  hw=true 之后,能撞上陈旧条目的注入只剩:
  ① vmapti 完成前已发出、hw 置位后才送达宿主 handler 的在途 MSI:
        vfio_msihandler(vfio_pci_intrs.c:379,无条件 signal eventfd)
        → eventfd → irqfd_wakeup → kvm_arch_set_irq_inatomic(vgic-irqfd.c:163)
        → vgic_its_inject_cached_translation → 缓存命中 → hw=true 走软件 latch ★
  ② 用户态恰好写 eventfd
```

拆除向 `unset_forwarding` 先 `hw = false` 再 `its_unmap_vlpi`,设备回到宿主路径时 hw 已清除,**无窗口**。OLK 的 stop 回调是 `kvm_arm_halt_guest`(arm.c:3573),进一步压窄过渡。窗口为微秒级,严重级坐实为**低~中下沿**;结论见 4.4 决策记录(建议不修)。

### 3.4 后果与影响评估

| 维度 | 判断 |
|---|---|
| 直接后果 | 行为不确定:可能经畸形 LR(HW 位 + pINTID=0)送达、可能与 ITS 直排重复投递、迁移保存时被硬件状态覆盖而丢失;ioctl 仍报成功 |
| 排查难度 | 高——无报错、无 WARN,表现为偶发的中断重复/丢失/设备超时 |
| 安全影响 | 无内存安全、无越权(不是 CVE 级漏洞) |
| 触发条件 | GICv4 直排 + 翻译缓存陈旧条目 + 宿主侧软件注入(bypass 生命周期边缘) |
| 严重级 | **低~中**,属于正确性/加固问题 |

---

## 第四章 主线对比与修复方案

### 4.1 主线现状:同样缺失,未修复

主线 v7.4-rc1(2026-11-10)的缓存路径与 OLK-6.6 同构,同样没有 hw 守卫。该函数的提交历史里只有两笔:

- `ad362fe07fecf`(2024-01-04)"Avoid potential UAF in LPI translation cache"——补 `vgic_put_irq()` 防引用泄漏;
- `a47dee5513cd7`"Allow in-atomic injection of SPIs"——注入路径重构。

**没有任何一笔是补 hw 守卫的**。上游目前依赖的仍是 1.4 的入口守卫,而 3.1 的窗口在两棵树中同样存在(主线 `vgic-v4.c:459` 的 resolve 同样在 `:489` 的 hw 置位之前)。**"主线已修复"的说法不成立**——准确说法是:主线的防护策略(入口守卫)与 OLK 相同,且该策略存在已知盲区。

两棵树关键位置对照:

| 位置 | OLK-6.6 | 主线 v7.4-rc1 |
|---|---|---|
| cached 路径(无守卫) | vgic-its.c:952, latch :964 | vgic-its.c:711, latch :723 |
| trigger_msi 守卫 | vgic-its.c:941 | vgic-its.c:700 |
| 缓存入口守卫 | vgic-its.c:727-728 | vgic-its.c:578-579 |
| resolve_lpi 末尾缓存 | vgic-its.c:887 | vgic-its.c:661 |
| set_forwarding:resolve→hw | vgic-v4.c:477/500/525 | vgic-v4.c:430/459/489 |
| guest INT 命令→trigger_msi | vgic-its.c:1660 | vgic-its.c:1463 |
| 缓存实现 | 链表 LRU + 分桶扩展 | xarray + RCU |

### 4.2 修复方案 A:inject 端加守卫(推荐)

与 `trigger_msi` 完全同构,在 `vgic_its_inject_cached_translation()` 里命中缓存后先判断 `irq->hw`:

```c
	irq = vgic_its_check_cache(kvm, db, msi->devid, msi->data);
	if (!irq)
		return -EWOULDBLOCK;

	/* 与 vgic_its_trigger_msi() 保持一致:直排中断转发给物理 GIC */
	if (irq->hw) {
		ret = irq_set_irqchip_state(irq->host_irq,
					    IRQCHIP_STATE_PENDING, true);
		vgic_put_irq(kvm, irq);      /* 命中缓存拿到的引用,两条分支都要放 */
		return ret;
	}

	raw_spin_lock_irqsave(&irq->irq_lock, flags);
	...
```

注意点:

1. 缓存命中返回的 irq **带引用**,`hw` 分支必须 `vgic_put_irq()`(对照 `ad362fe07fecf` 的教训);
2. 返回值语义:非 hw 路径维持 0/-EWOULDBLOCK;hw 路径跟随 `trigger_msi` 返回 `irq_set_irqchip_state()` 的错误码(或成功 0),`vgic_its_inject_msi()` 的"非 0 即失败"判断自然兼容;
3. 对非 hw 路径**零行为变化**,风险极低。

### 4.3 修复方案 B:入口治本(可选加固)

在 `kvm_vgic_v4_set_forwarding()` 置 `irq->hw = true` 之后,主动把该 irq 从翻译缓存中摘除(或失效该 ITS 的整块缓存)。优点是从根上保证"缓存里永远没有 hw 中断"这一不变式;缺点是改动面大(缓存实现两棵树不同,需要各自的摘除接口),作为加固项而非必选。

**建议**:以方案 A 为主(消除路径间的不一致),方案 B 视后续是否需要收紧不变式再定。

### 4.4 决策记录:建议不修(2026-12-09)

经全链路核实后,**结论改为"不修,记录在案"**。理由与修正:

1. **窗口远小于初判**:
   - 转发前后设备写的门铃是同一个物理 ITS translater,转发只是 ITS 内部把该 event 从宿主 LPI 映射切换为 vPE 映射(`its_vlpi_map` 里的 `its_send_discard` + `its_send_vmapti`)——发生在 `hw = true` **之前**。hw 置位后设备新 MSI 直达 vPE,宿主中断不再产生;
   - 建立向唯一窗口 = vmapti 完成前已发出、hw 置位后才送达宿主 handler 的在途 MSI(微秒级);拆除向 `unset_forwarding` 先 `hw = false` 再 unmap,**无窗口**;
   - 剩余触发:用户态在窗口期恰好写 eventfd(可控但少见)。
2. **踩中后大概率仍送达**:在途 MSI 场景软件注入是唯一投递途径,畸形 LR 的 vINTID+PENDING 通常仍送达;MSI 边沿语义 + 驱动超时重试兜底。
3. **修复并非零风险**:照搬 trigger_msi 守卫到原子路径,`irq_set_irqchip_state → its_send_vint` 在 ITS 命令队列满时**自旋最多 1s**(`its_wait_for_range_completion`,irq-gic-v3-its.c:1530,轮询非睡眠)——hardirq 里自旋是延迟炸弹。为 7 年零报告、微秒窗口、自愈性强的竞态动 irqfd 原子热路径,风险收益不成比例。
4. **若将来要修**:唯一安全修法是一行——原子路径 `if (irq->hw) return -EWOULDBLOCK;`(把 hw 注入推迟给带守卫的 workqueue 慢路径),不是照搬守卫。
5. **遗留风险(记录在案)**:不变式"缓存里无 hw 中断"依赖两处分散约定(入口守卫 + set_forwarding 时序);未来改动缓存或转发时序时需重审本笔记。pINTID=0 的硬件行为是 IMP DEF,未验证无害。

---

## 第五章 总结与自测

### 5.1 三层结论

**代码事实:**

- `vgic_its_inject_cached_translation()` 无条件置 `pending_latch`,缺少 `trigger_msi` 有的 `irq->hw` 守卫(两棵树一致);
- 缓存入口有"不缓存直排中断"守卫(两棵树一致);
- `set_forwarding()` 先解析(并缓存)后置 hw,且置位后无缓存失效(两棵树一致)。

**原理:**

- 软件注入的交付链是 latch → ap_list → LR(GICv3 的 LR vINTID 为 24 位,能装 LPI);对 hw=false 的 LPI 这条链完全正常;
- 对 hw=true 的 LPI,这条链走错通道:LR 带 HW 位但 pINTID=0(hwintid 从未赋值),且物理 ITS 独立记账 → 重复/错乱;迁移保存时软件 latch 被 `vgic_v4_get_vlpi_state` 覆盖 → 丢失;内核定义的 hw 注入语义是 `irq_set_irqchip_state`(trigger_msi 守卫,2017 年起);
- 入口守卫只防"缓存时已 hw",防不住"缓存后变 hw"。

**推断(已标注):**

- 上游依赖入口守卫、认为缓存路径无需守卫,因此主线至今未修;
- 触发需要宿主侧软件注入,发生在 bypass 生命周期边缘;稳态直排下不触发。严重级低~中。

### 5.2 自测题

1. 为什么 KVM 要维护 LPI 翻译缓存?缓存命中省掉了哪些开销?
2. 软件注入的交付链(latch → ap_list → LR)对 hw=false 的 LPI 为什么正常?对 hw=true 的 LPI,这条链会出哪三件事?(提示:LR 的 HW 位/pINTID、双重记账、save 覆盖)
3. `vgic_its_trigger_msi()` 的两个调用者分别是谁?守卫 `irq_set_irqchip_state(..., PENDING, true)` 表达了什么语义?
4. 入口守卫在缓存写入时检查 `irq->hw`,为什么仍然存在窗口?结合 `kvm_vgic_v4_set_forwarding()` 的执行顺序说明。
5. 为什么说这是"结构性陈旧条目"而不是纯竞态?命中它的条件是什么?
6. 修复时为什么 `vgic_put_irq()` 两条分支都不能漏?(提示:回看 `ad362fe07fecf`)

### 附:本文引用的关键 commit

| commit | 日期 | 内容 |
|---|---|---|
| `1b7fe468b0ca6` | 2017-11-10 | GICv4 系列:trigger_msi 的 hw 守卫起源 |
| `ad362fe07fecf` | 2024-01-04 | 缓存命中路径补 `vgic_put_irq()`,防 UAF |
| `be7e611274224b` | 2024-12-03 | 主线缓存 xarray 重构系列之一 |

### 附 B:问题调用栈全景(带 file:line)

> 行号规则:栈主体标注 OLK-6.6;每张图末尾给主线 v7.4-rc1 的对应行号。所有符号均已对照源码核实。

**图 B-1:宿主注入两条入口与缓存函数的两处调用点(问题全景)**

```
① QEMU 模拟设备:KVM_SIGNAL_MSI ioctl      ② 直通设备 irqfd:eventfd 被写
        │                                  (vfio_msihandler / QEMU 写 eventfd)
        ▼                                  ▼
virt/kvm/kvm_main.c:5489             virt/kvm/eventfd.c:209
  case KVM_SIGNAL_MSI                  irqfd_wakeup()
        │                                  │ :229 原子快速路径(中断上下文)
        ▼                                  ▼
virt/kvm/irqchip.c:47                vgic-irqfd.c:144
  kvm_send_userspace_msi()             kvm_arch_set_irq_inatomic()
        │ :61 kvm_set_msi()                │ :163 MSI 分支:直呼缓存函数
        ▼                                  │
vgic-irqfd.c:108  kvm_set_msi()            │
        │ :120                             │
        ▼                                  ▼
vgic-its.c:977                     vgic-its.c:952
  vgic_its_inject_msi()             vgic_its_inject_cached_translation()
        │                                  │
        │ :982 先试缓存                     ├─ :959 vgic_its_check_cache() 命中
        │  (未命中再走慢路径 ↓)             │      (链表 LRU,拿到 irq 引用)
        ▼                                  ▼
vgic-its.c:930                     :964  irq->pending_latch = true  ✗ 无 hw 守卫
  vgic_its_trigger_msi()            :967  vgic_put_irq()
        │                                  ▼
        ├─ :941 if (irq->hw)          return 0("已投递")
        │     → irq_set_irqchip_state()
        │       (转发物理 GIC) ✅ 有守卫
        └─ :946 pending_latch = true

※ irqfd 快速路径缓存未命中(-EWOULDBLOCK)时回落 workqueue:
  irqfd_inject(eventfd.c:51) → kvm_set_irq(irqchip.c:70/:83/:88)
  → kvm_set_msi(vgic-irqfd.c:108) → 回到左侧 vgic_its_inject_msi
```

关键事实:**缓存函数有两个调用点**——irqfd 原子快速路径**直呼**它(vgic-irqfd.c:163),`vgic_its_inject_msi` 把它当慢路径预检(vgic-its.c:982)。缺守卫的不是旁路,而是 irqfd 注入的**指定热路径**;有守卫的 trigger_msi 反而是回落慢路径。

主线对应行号:KVM_SIGNAL_MSI `kvm_main.c:5374`(函数名 `kvm_signal_msi`);kvm_set_msi `vgic-irqfd.c:104`;inject_msi / cached 优先 / check_cache(xarray)/ latch:vgic-its.c:736 / :741 / :546 / :723;trigger_msi 守卫 :700。

**图 B-2:窗口制造者——set_forwarding 先缓存、后置 hw**

```
VFIO 注册 MSI 的 irq_bypass producer
(直通设备初始化 / 热迁移目的端恢复)
        │
        ▼
virt/kvm/eventfd.c:303  irq_bypass_register_consumer(&irqfd->consumer, ...)
        │  匹配到 producer → 回调
        ▼
arch/arm64/kvm/arm.c:3547  kvm_arch_irq_bypass_add_producer()
        │ :3553
        ▼
vgic-v4.c:477  kvm_vgic_v4_set_forwarding()
        │
        ├─ ① :500  vgic_its_resolve_lpi()   ← 拿 its_lock 全量解析 devid/eventid
        │      └─ :887  vgic_its_cache_translation()
        │             └─ :728  if (irq->hw) return;
        │                    ↑ 此刻 hw == false → 守卫放行 → ★ 翻译入缓存 ★
        │
        ├─ ②  its_map_vlpi(virq, &map)     ← 物理 ITS 建立 vLPI→物理 LPI 映射
        │
        └─ ③ :525  irq->hw = true          ← 置位后无任何缓存摘除
                                                  ↓
              缓存里留下一个 hw==true 的陈旧条目(直到 LRU 淘汰/缓存整体失效)
```

主线对应行号:consumer 注册 `virt/kvm/eventfd.c:496`;kvm_arch_irq_bypass_add_producer `arm.c:3196`;set_forwarding / resolve / hw=true:vgic-v4.c:430 / :459 / :489;resolve 末尾缓存 vgic-its.c:661,入口守卫 :578-579。

**图 B-3:对照——guest INT 命令(姊妹路径,有守卫)**

```
guest 写 GITS_CWRITER(vITS MMIO trap)
        │
        ▼
vgic-its.c:1821  vgic_mmio_write_its_cwriter()
        │
        ▼
vgic-its.c:1667  vgic_its_handle_command()   ← 注意:单数,两棵树同名
        │ :1699
        ▼
vgic-its.c:1654  vgic_its_cmd_handle_int()
        │ :1660
        ▼
vgic-its.c:930   vgic_its_trigger_msi()
        │
        ├─ :941  if (irq->hw) → irq_set_irqchip_state(host_irq, PENDING, true)
        │                           ✅ 正确语义:代物理 GIC 记账
        └─ :946  pending_latch = true(仅普通中断)
```

主线对应行号:cwriter :1624,handle_command :1470,cmd_handle_int :1457/:1502,trigger_msi 守卫 :700。

**图 B-4:同一个 hw LPI 的两条宿主注入路径,两种结局**

```
                    devid=X, eventid=Y(已直排,hw==true)
                              │
        ┌─────────────────────┴──────────────────────┐
        ▼ 翻译缓存命中                                  ▼ 缓存未命中/被淘汰
  inject_cached_translation()                  vgic_its_trigger_msi()
        │                                            │
  pending_latch = true                        irq_set_irqchip_state()
  → 经 ap_list 进 LR:                          (记在物理 GIC 账本)
    vINTID=LPI + HW 位 + pINTID=0                     │
    (畸形条目)                                        ▼
        │                                       物理 ITS 置 pending
        ▼                                            │
  ① 可能经 LR 送达(通道错误)                         ▼
  ② 与 ITS 直排重复投递                          vPE 正常收到中断 ✅
  ③ 迁移保存时被硬件状态覆盖 → 丢失
        ▼
  ★ 行为不确定,ioctl 仍报成功 ★
```

图 B-1 的一个 OLK 特例:启用了 `CONFIG_VIRT_PLAT_DEV`(shadow 设备)时,`kvm_set_msi()` 里还会先走 `kvm_arch_set_irq_bypass()` 的 shadow_dev 旁路(vgic-irqfd.c:120 附近),与本文主线无关,不展开。

### 附 C:QEMU 侧何时调用 KVM_SIGNAL_MSI

> 依据 /home/code/qemu(与本仓库并存的 QEMU 源码树),行号均已核实。

**QEMU 侧链路:**

```
guest 里 QEMU 模拟设备产生 MSI:写 vITS translater 门铃地址
(如 msix_notify() 写 MSI-X 表项;地址 = vITS 基址 + GITS_TRANSLATER(0x40))
        │  落入 QEMU 的 iomem_its_translation MMIO 区域
        ▼
hw/intc/arm_gicv3_its_common.c:77  gicv3_its_trans_write()
        │  offset == 0x0040 && size ∈ {2,4};devid ← attrs.requester_id;eventid ← 写入值
        ▼
hw/intc/arm_gicv3_its_kvm.c:44  kvm_its_send_msi()
        │  (arm-its-kvm 设备的 send_msi 回调,arm_gicv3_its_kvm.c:253 注册)
        │  组 kvm_msi:{ address = translater GPA + 0x40, data = eventid,
        │              flags |= KVM_MSI_VALID_DEVID, devid }
        ▼
KVM_SIGNAL_MSI ioctl → 内核 vgic_its_inject_msi
```

**调用时机**:前提是虚拟机用 KVM 内嵌 ITS(`kvm_arm_its_realize` 里 `kvm_create_device(KVM_DEV_TYPE_ARM_VGIC_ITS)`,QEMU 只保留 translater 转发壳)。之后 guest 里**每个 QEMU 模拟设备**(virtio-*、e1000、nvme 等)每次产生 MSI,QEMU 都发一次该 ioctl。

**不走该 ioctl 的两类路径**:VFIO 直通设备(物理门铃直排,或 irqfd → 内核 `kvm_set_msi` vgic-irqfd.c:108);guest 自己的 ITS INT 命令(GITS_CWRITER → 内核命令队列处理,即图 B-3)。

**与本文问题的关联**:QEMU 这个转发壳无状态、高频、不关心翻译是否已直排;`address` 恒为 translater GPA+0x40(arm_gicv3_its_kvm.c:54),所以缓存三元组的 `db` 恒匹配。但**可达性上这条路径基本出局**:纯模拟设备的翻译永远不会被 `set_forwarding` 置 hw(它们没有 irq_bypass producer),命中的缓存条目 hw 恒为 false,软件注入完全正常。真正可能与陈旧 hw 条目撞车的是直通设备自己的 irqfd 过渡窗口(见 3.3"注入向量的精确化");KVM_SIGNAL_MSI 要撞车,需要模拟设备与直通设备共用同一 (devid, eventid) 翻译的罕见 failover 配置。

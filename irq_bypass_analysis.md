# irq_bypass 分析笔记

> 目标：把 `virt/lib/irqbypass.c` 这个"婚介所"及其两端的完整生态（KVM irqfd / VFIO / vhost-vdpa / GICv4 硬件）从机制到性能讲透。读者定位：正在系统学习 KVM 中断虚拟化的工程师，不假设有源码背景。
> 代码基线：OLK-6.6（pre-fault）；对照主线 v7.2+（xarray 版本，atomgit 仓库）。

## 目录

- **第〇章**：前置知识（中断演进 / GIC 与 LPI / ITS / eventfd 与 irqfd / VFIO 直通 / irq_bypass 六段式总览）✓
- **第一章**：完整的 MSI 中断路径（默认"长途路径" vs 硬件直投岔路）✓
- **第二章**：irqbypass 管理器：数据结构、配对协议与锁（含主线 xarray 系列）✓
- **第三章**：消费方 —— KVM irqfd 与 arch 回调（`kvm_arch_irq_bypass_*`）✓
- **第四章**：生产方 —— vfio-pci / vfio-ubus / vhost-vdpa ✓
- **第五章**：连接/断开时序与生命周期 ✓
- **第六章**：性能瓶颈与优化（全局 mutex 争用 → xarray → 能力 gate → 沙箱场景）✓

---

# 第〇章 前置知识

读懂本笔记需要五个基础概念。如果你已经熟悉，可以跳过本章；但本章最后一节（0.6）建议读一遍——它用一套模板把全文要讲的 irq_bypass 先建立整体认知。

## 0.1 中断投递的演进：从一根线到一次内存写

**传统方式：INTx 电平线。** 老式 PCI 设备通过物理引脚（INTA#~INTD#）拉电平来报告中断。问题：多设备共享一根线——中断来了，CPU 不知道是谁干的，要逐个查设备；线少设备多时冲突严重。

**MSI（Message Signaled Interrupts，消息信号中断，PCI 2.2 引入）。** 设备不再拉电平线，而是发起一次**内存写事务**：往约定地址写 4 字节。中断控制器拦截这次写，就知道"设备 X 的中断 Y 来了"。类比：INTx 是宿舍楼的公共电铃（有人按了，不知道是谁），MSI 是直接打电话（自报家门）。省掉了共享线的查询开销，还天然支持每设备多条中断。

**MSI-X（PCI 3.0 引入）。** 每个向量（vector，即一条独立中断）有各自的地址+数据，存在设备 BAR 空间的一张表里；向量数上限提升到 2048。现代网卡、virtio 设备普遍用 MSI-X。

**arm64 的独特之处**（后面 0.3 展开）：x86 的 MSI 用**写入的数据**携带中断号（vector），arm64 的 MSI 用**被写的地址**编码设备身份，数据写什么无所谓。这个差异是理解 ITS 的关键。

## 0.2 arm64 的中断控制器 GIC 与 LPI

**GIC**（Generic Interrupt Controller，通用中断控制器）是 arm64 平台的中断控制器，负责接收外设中断并送给 CPU。GICv3 把中断分成四类，按编号划分：

| 类型 | 编号 | 含义 |
|---|---|---|
| SGI | 0-15 | 软件生成中断（核间通信，IPI） |
| PPI | 16-31 | 每 CPU 私有（如本地定时器） |
| SPI | 32-1019 | 共享外设中断（传统外设中断） |
| **LPI** | **8192 起** | **为 MSI 设计的新型中断** |

**LPI（Locality-specific Peripheral Interrupt）是理解全文的第一个关键概念。** 它有两个特点：

1. 数量巨大（编号从 8192 开始），专为"设备直接写内存报中断"的 MSI 模型设计；
2. **没有专属硬件寄存器**——传统中断的配置和 pending 状态都放在 GIC 寄存器里，LPI 的配置和状态放在**内存表**里。

因为 LPI 的状态在内存表里，就需要一个"翻译"机构，把"谁写的、写的哪个地址"翻译成"哪个 LPI、送给哪个 CPU"。这个机构就是 ITS。

## 0.3 ITS：从"门铃地址"到中断的翻译器

**ITS**（Interrupt Translation Service，中断翻译服务）是 GICv3 中处理 LPI 的组件，维护几张翻译表：

- **Device Table（设备表）**：每个设备分配一个 DeviceID；
- **ITT（Interrupt Translation Table，中断翻译表）**：把 `(DeviceID, EventID)` 翻译成 LPI 编号 + 目标 CPU（Collection）；
- **Collection Table**：目标 CPU 的集合。

**GITS_TRANSLATER** 是 ITS 提供的一页特殊 MMIO 窗口，是设备"报中断"的入口。工作过程：

```
设备向 GITS_TRANSLATER 窗口写 4 字节（值不重要）
        ↓
ITS 根据【被写的地址】解码出 (DeviceID, EventID)
        ↓
查 ITT → 得到 LPI 编号和目标 CPU
        ↓
LPI pending → GIC 投递给目标 CPU
```

类比：GITS_TRANSLATER 是一排信箱，每个 (设备, 事件) 组合一个专属信箱。设备往自己的信箱投一张纸，邮局（ITS）看信箱编号就知道是谁寄的、寄给谁——纸上的内容反而无所谓。信箱的地址就是"门铃地址"（doorbell），"投纸"这个动作就是一次门铃写。

> 对比 x86：x86 的 MSI 地址是固定的（APIC 的 MSI 窗口），中断号藏在写入的数据里；arm64 反过来，数据无所谓，地址编码身份。这也是为什么后文会看到 VFIO 要"重写设备的 MSI 地址"。

## 0.4 虚拟化视角：vLPI、vITS、eventfd、irqfd

**vLPI 与 vITS。** 虚拟化后，guest 眼里也有自己的 GIC 和 ITS。guest 的 ITS 是 KVM 用软件模拟的，叫 **vITS**；guest 的 ITS 命令（MAPD/MAPTI 等）会 trap 进 KVM，由 KVM 在软件数据结构里维护。guest 分配到的 LPI 就是 **vLPI**（虚拟 LPI）。

**eventfd** 是内核的通用事件通知对象，表现为一个 fd：对它 `write` 一次即"发信号"，读端会被唤醒。在 KVM 场景里，它是 VMM（QEMU）与内核各组件之间的"中断电报"。

**irqfd** 是 KVM 的机制：把一个 eventfd 与 guest 的一条中断线（gsi）绑定（`KVM_IRQFD` ioctl）。之后只要 eventfd 被信号，**KVM 直接向 guest 注入中断，不需要唤醒 QEMU**——中断通道因此少了一跳用户态往返。virtio、直通设备的中断都靠它。

两者的关系：eventfd 是"电报"，irqfd 是"电报直连到 guest 中断线的订阅"。同一个 eventfd 可以被多方使用——这正是后文 irq_bypass 配对的物质基础。

## 0.5 直通（VFIO）是什么

**模拟设备 vs 直通设备。** 默认的虚拟设备（如 virtio-net）是软件模拟的：guest 驱动的每个寄存器访问都要 trap 出来，中断是 KVM"伪造"注入的。**直通（passthrough）** 则是把一块真实物理设备整个交给 guest：guest 驱动直接操作真硬件，性能接近裸机。

**VFIO**（Virtual Function I/O）是内核的用户态驱动框架，QEMU 通过它把设备"摘"给 guest。直通设备的中断默认会送到宿主内核，VFIO 的处理方式是：

1. 宿主注册设备中断的处理函数（中断来了先到宿主）；
2. VFIO 把中断"转写"成一次 eventfd 信号；
3. QEMU 提前把该 eventfd 注册成 irqfd，KVM 收到信号直接注入 guest。

这条路径每一跳都要宿主软件参与——就是第一章要讲的"长途路径"，也就是 irq_bypass 要优化的对象。

## 0.6 核心概念总览：irq_bypass 是什么？（六段式）

### 它是什么？

内核里的一个**配对管理器**，形象地说是"婚介所"：中断**生产者**（producer，能产生中断的一方，如直通设备的中断源）和中断**消费者**（consumer，能接收/转发中断的一方，如 KVM）各自注册，凭共同 token 配对。管理器本身只有几百行代码，没有任何硬件魔法——真正的功能都在配对成功后双方的回调里。

### 为什么需要它？

直通设备的中断走长途路径太慢（每跳都是软件开销）。x86 和 arm64 各自有硬件方案让中断"直投"进 guest（x86 的 posted interrupt / arm64 的 GICv4 转发），但硬件直投有个共同的前置条件：**设备侧和 KVM 侧的软件状态必须绑定在一起**——设备要知道中断投给谁，KVM 要知道这条中断已转由硬件投递。两边独立初始化、顺序不定，而且"启用直投 ↔ 退回软件注入"的切换瞬间不能丢中断。两套硬件完全不同，但"配对 + 切换协议"这个问题一模一样——于是抽出了这个与硬件无关的通用层。

### 它是怎么工作的？

两张表 + 一把全局锁：producers 表和 consumers 表，注册时按 token 查对方表，命中则连接。连接协议固定为四步：**stop（先让两边静默）→ add（连接，arch 回调编程硬件）→ start（恢复）**；注销时镜像执行。细节在第二章。

### 举一个具体例子

QEMU 把同一个 eventfd 注册成 KVM irqfd（consumer），又把它交给 VFIO 当直通设备的 MSI trigger（producer）。两边 token（都是这个 eventfd 的指针）相等 → 配对成功 → KVM 侧回调在物理 ITS 里建立 GICv4 直投映射 → 此后设备中断由硬件直接送进 guest，宿主软件零参与。

### 它与其他知识有什么关系？

- 依赖：eventfd / irqfd / VFIO 直通 / GICv4（arm64）或 APICv posted interrupt（x86）；
- 与 sdev 的 INT/VSYNC 旁路的区别：sdev 那条"bypass"**不走这个管理器**（见 1.3 旁注），是另一套机制，只是名字都带 bypass；
- 与 x86 posted interrupt 的关系：同一个管理器、同一套协议，arch 回调内容完全无关。

### 在源码中如何体现？

| 组件 | 文件 |
|---|---|
| 管理器核心 | `virt/lib/irqbypass.c`（OLK-6.6 全文 266 行） |
| 数据结构与 API | `include/linux/irqbypass.h` |
| 消费方（KVM irqfd） | `virt/kvm/eventfd.c` + `arch/arm64/kvm/arm.c`（arch 回调） |
| 生产方 | `drivers/vfio/pci/vfio_pci_intrs.c`、`drivers/vfio/ubus/vfio_ub_intrs.c`、`drivers/vhost/vdpa.c` |

---

# 第一章 完整的 MSI 中断路径

## 1.1 两种"guest 触发中断"——先分清物理路径

"guest 触发一个设备中断"实际上有两种完全不同的物理实现，取决于设备类型（概念回顾见 0.4/0.5）：

| | 虚拟设备（virtio / emulated） | 直通设备（VFIO passthrough） |
|---|---|---|
| guest CPU 写的是 | **vITS 的 GITS_TRANSLATER**（GPA，会 trap） | **设备 BAR 里的 doorbell 寄存器**（直通 MMIO，直达硬件） |
| 谁写物理 ITS doorbell | 没有——guest 的写直接 trap 进 KVM | **设备硬件**（一次总线写事务） |
| 翻译/注入 | `vgic_its_inject_msi` 全程软件 | 物理 ITS 硬件翻译 |
| 宿主软件参与 | 每次中断都要（trap → 翻译 → 注入） | 默认路径要；GICv4 直投路径为零 |

irq_bypass 的主场是**直通设备**，本文只讲这一支。虚拟设备路径（含 sdev 的 INT/VSYNC 旁路）见 `shadow_device.md`。

## 1.2 配置期：中断号是怎么"长"出来的

**第一步：guest 给设备分配 vLPI。**

guest 内核枚举到直通 PCI 设备后，向 vITS 发 `MAPD` / `MAPTI` 命令（ITS 命令语义回顾：MAPD 向 vITS 注册一个设备，MAPTI 为某个 EventID 建立"事件 → vLPI → 目标 vCPU"的翻译项）。这些命令 trap 进 KVM，vgic 在软件数据结构里记录映射（its_devices / ites / vgic_irq）。翻译细节见 `GIC_ITS_MSI_深度解析.md`。

**第二步：guest 算 doorbell 地址，写进设备的 MSI-X 表。**

guest 用 vITS 的 GITS_TRANSLATER 基址 + `(DevID, EventID)` 偏移算出一个地址，写入设备 MSI-X 表（表在 BAR 内存，直通写直达硬件）。**arm64 的关键特性：message data 无意义，写 0 即可**——LPI 号不藏在数据里，由 ITS 的翻译表决定（与 x86 的 data 携带 vector 完全不同，见 0.1/0.3）。

**第三步：VFIO 在使能瞬间接管，重写设备上的 MSI 配置。**

guest 将 vector unmask（纯设备寄存器写，直达硬件）时，VMM 走到 `VFIO_DEVICE_SET_IRQS`，`vfio_msi_set_vector_signal()`（`drivers/vfio/pci/vfio_pci_intrs.c`）：

1. `request_irq()` 向物理 ITS 申请**物理 LPI**（物理 ITS 的 MAPTI 把 `(DevID, EventID)` 映射到物理 LPI）；
2. `get_cached_msi_msg()` + `pci_write_msi_msg()` **用物理 ITS 的 doorbell 地址重写设备上的 MSI 配置**——代码注释原文："refresh the on-device message data before enabling in case it had been cleared or corrupted (e.g. due to backdoor resets)"；
3. 同时注册 irq_bypass **producer**（token = trigger eventfd）——这是第四章的内容，此处只埋个伏笔。

为什么必须重写？guest 写进 MSI-X 表的是"暂定稿"——guest 算出的 doorbell 指向 **vITS**（虚拟的），而物理设备的门铃写会落在物理总线上，必须指向**物理 ITS** 的 GITS_TRANSLATER 才有意义。所以 guest 写的是"暂定稿"，**生效的是 VFIO 重写的这一版**。

## 1.3 运行期：一次中断的完整旅程

先认识两个术语：**vPE**（virtual processing element，虚拟处理单元）是 guest vCPU 在物理 ITS/GICv4 里的硬件代表——GICv4 把"vLPI 的 pending 状态"直接记在 vPE 上，vCPU 运行时即 resident。**ITE**（Interrupt Translation Entry，中断翻译表项）是 ITT 里的一条 `(DevID, EventID) → LPI` 翻译项，即 0.3 节"信箱"的物理实现。

```
① guest CPU 写设备 BAR doorbell（MMIO 直通，S2 直达硬件，零 trap）
        │
        ▼
② 设备处理完请求，发一次 4 字节总线写 → 目标地址 = VFIO 导入的
   物理 ITS GITS_TRANSLATER doorbell
   ★ 这次写是【设备】发起的，guest CPU 不参与；
     guest 的"触发"是①，真正的"拉中断"在这里
        │
        ▼
③ 物理 ITS 拦截（TRANSLATER 就是 ITS 的 MMIO 窗口），
   从【地址】解码出 (DeviceID, EventID) —— 是地址，不是数据！
   查物理 ITE：
        │
        ├── 岔路 A：ITE → 物理 LPI（无 GICv4 映射 = 默认"长途路径"）
        │     物理 LPI pending → GIC 送给宿主 vCPU
        │     → vfio_msihandler()（drivers/vfio/pci/vfio_pci_intrs.c）
        │     → eventfd_signal
        │     → 唤醒 VMM 线程 → KVM_IRQFD → irqfd_wakeup()（virt/kvm/eventfd.c）
        │     → kvm_arch_set_irq_inatomic()（arch/arm64/kvm/vgic/vgic-irqfd.c）
        │     → vgic ITS 翻译（devid/eventid → vLPI）→ 找目标 vCPU
        │     → 软件置 vLPI pending → 踢 vCPU → guest 收到
        │
        └── 岔路 B：ITE → VLPI 映射（GICv4，its_map_vlpi 已建立）
              硬件直接把【目标 vPE 的 vLPI】置 pending：
                · vPE resident（vCPU 正在跑）→ 中断直接进 guest，零软件参与
                · 非 resident → doorbell 中断唤醒宿主，KVM 只做换入换出
```

两个本质：

1. **触发 = 一次普通的 MMIO 存储写**。guest 写设备 BAR（设备听），设备写 ITS doorbell（ITS 听）——中断的产生不在 guest CPU 手里，而在 ITS 对**地址**的解码里；
2. **整条链唯一的岔路口是第③步查 ITE 之后**：ITE 指向物理 LPI 还是 VLPI 映射。irq_bypass 管理器做的事，就是**决定这条链上会不会存在岔路 B**。

旁注（OLK 特有）：长途路径在 OLK 上还有 sdev 旁路——`kvm_arch_set_irq_inatomic()` 里先尝试 `shadow_dev_virq_bypass_inject()`（`arch/arm64/kvm/vgic/shadow_dev.c:22`），对 sdev 设备直接 `irq_set_irqchip_state()` 打物理 INT/VSYNC。它不走 irq_bypass 管理器，且自身使能也依赖 GICv4（`sdev_enable = has_gicv4 && virt_msi_bypass`，`shadow_dev.c:320`）。详见 `shadow_device.md`。

## 1.4 回程：EOI 与 deactivation

去程讲完，回程一句话：guest 处理完中断写 EOI（End of Interrupt，`ICC_EOIR1`，LPI 无独立 EOI 寄存器，走 priority drop）。转发映射建立后，**deactivation（中断"消解"）也由 ITS 硬件代劳**，不需要回宿主软件。

这正是 `virt/lib/irqbypass.c` 头注释里的那句话：

> "ARM IRQ Forwarding allows forwarded physical interrupts to be **directly deactivated by the guest**."

去程（pending）与回程（deactivation）都被硬件包了，宿主软件在岔路 B 上才真正做到零参与——即 `vgic-v4.c` 头注释里 "delivering of this VLPI to the guest directly, **without software intervention. Well, almost.**" 的 "almost"（doorbell、flush/sync 等维护路径）。

## 1.5 本章小结

- 中断的产生 = 设备对 ITS doorbell 的一次总线写；ITS 从地址解码 (DevID, EventID)；
- 默认路径（岔路 A）每一跳都是宿主软件开销；GICv4 直投（岔路 B）让 pending + deactivation 都在硬件完成；
- 岔路 B 的存在性 = irq_bypass 管理器存在的全部意义；
- **软件注入路径永远是兜底**：`vgic-v4.c` 头注释最后一段的 DISCARD/MAPTI 例子说明，直投是可选的加速，不是必需品——这是"非 GICv4 主机上砍掉注册功能无损"的理论基础。

## 自测题

1. VFIO 为什么必须重写设备上的 MSI 配置，而不能让 guest 写的直接生效？如果 guest 写的 doorbell 地址生效了，③会发生什么？
2. 长途路径的每一跳分别对应哪些内核函数？
3. 岔路 B 建立后，"几乎零软件"里剩下的软件工作是什么（doorbell 场景）？
4. 用一句话说清：为什么 x86（posted interrupt）和 arm64（GICv4）硬件完全不同，却能共享同一个 irq_bypass 管理器？

---

# 第二章 irqbypass 管理器：数据结构、配对协议与锁

## 2.1 数据结构：两代对比

OLK-6.6 是**旧版**（list + token），主线 v7.2 起是**新版**（eventfd + xarray）。字段级差异：

| | OLK-6.6 旧版 | 主线 v7.2+ 新版 |
|---|---|---|
| 匹配键 | `void *token`（语义模糊，实际塞 eventfd_ctx） | `struct eventfd_ctx *eventfd`（类型明确） |
| 表 | 两条 `LIST_HEAD` | 两个 `DEFINE_XARRAY`（index = eventfd 指针值） |
| 绑定记录 | 无（连接关系只在链表里隐含） | 显式：`producer->consumer` / `consumer->producer` |
| API | `register_*(struct *)`，token 由调用方填 | `register_producer(p, eventfd, irq)` / `register_consumer(c, eventfd)`，**token 归管理器** |
| 锁 | `mutex_lock/unlock` 手写 | `guard(mutex)` |
| 模块引用 | `try_module_get(THIS_MODULE)` | 已删除（无意义） |

回调字段两代一致：producer 有 `add_consumer/del_consumer`（可选）+ `stop/start`（可选）；consumer 有 `add_producer/del_producer`（**必选**，注册时校验）+ `stop/start`（可选）。

头文件的 "Theory of operation" 段落就是整个子系统的规格书（两代措辞几乎一样），三个要点：

1. 生产者/消费者**独立注册**，谁后注册谁触发配对；
2. 配对成功时先调双方 `stop`，再 `add_*` 连接，最后 `start` 收尾；注销时用 `del_*` 镜像一遍；
3. **token 必须唯一，只支持 1:1 配对**，不支持 1:N。

## 2.2 核心实现（OLK-6.6 版，`virt/lib/irqbypass.c`，全文仅 266 行）

全局状态就三样（`:25-27`）：

```c
static LIST_HEAD(producers);
static LIST_HEAD(consumers);
static DEFINE_MUTEX(lock);
```

**`__connect()`（`:30-55`）—— 全子系统最重要的一个函数**：

```c
static int __connect(struct irq_bypass_producer *prod,
		     struct irq_bypass_consumer *cons)
{
	int ret = 0;

	if (prod->stop)
		prod->stop(prod);          /* 先让两边静默 */
	if (cons->stop)
		cons->stop(cons);

	if (prod->add_consumer)
		ret = prod->add_consumer(prod, cons);   /* 生产方可选 */

	if (!ret) {
		ret = cons->add_producer(cons, prod);  /* 消费方必选，真正的活儿在这 */
		if (ret && prod->del_consumer)
			prod->del_consumer(prod, cons);  /* 失败回滚 */
	}

	if (cons->start)                          /* 注意：失败也执行 start！ */
		cons->start(cons);
	if (prod->start)
		prod->start(prod);

	return ret;
}
```

要点：

- **`stop` 的语义**：切换投递方式（软件注入 ↔ 硬件直投）的瞬间不能让中断漏掉或重投——KVM 侧 `stop` = 暂停 guest，VFIO 侧停掉硬件中断源。如果没有这一步，连接建立的过程中可能有一发中断既没被旧路径接住、也没被新路径投递；
- **`add_producer` 是唯一"干实事"的回调**（arm64 上就是 `its_map_vlpi`）；
- **`start` 无条件执行**：OLK 曾合过 "do not start cons/prod when failed connect"（`a979a6aa009f`）随后被 revert（`e44b49f623c7`）——即当前语义是"即使 connect 失败，stop/start 也要成对执行"，这是保证静默/恢复配对正确的关键不变式（stop 过了就必须 start 回来，否则 guest 永远停在暂停态）；
- 失败路径依赖 OLK 的 jump-label 重构（`8262fe85b4ed`/`bbfdafa860bb`）才做到无 goto 的干净回滚。

**`register_producer()`（`:84-126`）**：校验 token 非空 → 持锁 → 判重（同 token 已存在则 `-EBUSY`）→ 遍历 consumers 找 token 匹配 → 命中则 `__connect`（失败回滚）→ 插入链表 → 解锁。`register_consumer()`（`:179-222`）镜像，多一条 `add_producer/del_producer` 必选校验。`unregister_*`（`:135`/`:231`）持锁找配对 → `__disconnect`（`del_producer` 必调）→ 摘链。

**关键性能特性：`__connect` 的全部回调都在全局 mutex 持有下执行**——包括 KVM 侧 `stop`（对全 VM vCPU 发 `KVM_REQ_SLEEP`）。这把锁的临界区远比"查表+插表"要长，这是第六章瓶颈的直接来源。

## 2.3 主线 8-patch 系列（v7.2，Sean Christopherson，2025-05-16）

OLK 里说的"xarray 系列"就是主线这套（不是 OLK 自研）。8 个 commit：

| commit（主线） | 内容 |
|---|---|
| `fa079a0616edb` | 删除无意义的 THIS_MODULE get/put |
| `07fbc83c01520` | 删除多余 might_sleep |
| `2b521d86ee80a` | **token 归管理器**：API 改为传 eventfd（+producer 传 irq） |
| `add57f493e089` | 显式跟踪绑定：`prod->consumer` / `cons->producer` |
| `5d7dbdce388b4` | unregister 按记录的绑定配对断开，不再全表扫描 |
| `46a4bfd0ae480` | `guard(mutex)` 替代手写加解锁 |
| `8394b32faecd9` | **链表换 xarray**，index = eventfd 指针 |
| `23b54381cee29` | producer 注册时传入 Linux IRQ 号 |

新版 `register_consumer` 全文（主线，其余函数同构）：

```c
int irq_bypass_register_consumer(struct irq_bypass_consumer *consumer,
				 struct eventfd_ctx *eventfd)
{
	unsigned long index = (unsigned long)eventfd;
	struct irq_bypass_producer *producer;
	int ret;

	if (WARN_ON_ONCE(consumer->eventfd))
		return -EINVAL;
	if (!consumer->add_producer || !consumer->del_producer)
		return -EINVAL;

	guard(mutex)(&lock);

	ret = xa_insert(&consumers, index, consumer, GFP_KERNEL);
	if (ret)
		return ret;

	producer = xa_load(&producers, index);
	if (producer) {
		ret = __connect(producer, consumer);
		if (ret) {
			WARN_ON_ONCE(xa_erase(&consumers, index) != consumer);
			return ret;
		}
	}

	consumer->eventfd = eventfd;
	return 0;
}
```

设计收益：判重从 O(n) 链表遍历变成 `xa_insert` 自带；查配对从遍历变 `xa_load`；连接关系显式记录，注销不再需要全表扫描找配对。

**合入状态**：主线 v7.2；openEuler-24.03-LTS_SP1（`07ee9f7c3796`）和 SP3（`e12fdabe36cb`）已完整合入（5.10 LTS 线）；**OLK-6.6 / pre-fault 没有**——backport 时 `vfio_ub_intrs.c` 是 OLK 特有文件，需手工适配。

## 2.4 锁与性能特性小结

- **全局单锁**：两代版本都是 `DEFINE_MUTEX(lock)`——xarray 只消灭 O(n) 遍历，**不消灭串行化**；
- 每次注册/注销各一次持锁；connect 的 arch 回调也在锁内；
- 这解释了第六章的实测现象：xarray 大幅优化后，关 config 仍有 7~8ms 收益。

---

# 第三章 消费方：KVM irqfd 与 arch 回调

## 3.1 irqfd 注册路径（`virt/kvm/eventfd.c`）

`kvm_irqfd_assign()`（`:313`）的关键步骤：

1. `kvm_arch_intc_initialized()`（`:322`）——arm64 即 vgic 已初始化，保证路由可查；
2. `kvm_arch_irqfd_allowed()`（`:325`）——arch 准入检查（OLK 加了 weak 钩子，x86 在 `arch/x86/kvm/irq.c:161` 有实现）；
3. `irqfd_update()`（`:264`，在 `:422` 调用）——把 gsi 翻译成 kernel routing entry 缓存进 `irqfd->irq_entry`（OLK 还有 `kire_arch_cached_data_update` 给 sdev 预热缓存）；
4. **consumer 注册段（`:437-448`）**：

```c
#ifdef CONFIG_HAVE_KVM_IRQ_BYPASS
	if (kvm_arch_has_irq_bypass()) {
		irqfd->consumer.token = (void *)irqfd->eventfd;
		irqfd->consumer.add_producer = kvm_arch_irq_bypass_add_producer;
		irqfd->consumer.del_producer = kvm_arch_irq_bypass_del_producer;
		irqfd->consumer.stop = kvm_arch_irq_bypass_stop;
		irqfd->consumer.start = kvm_arch_irq_bypass_start;
		ret = irq_bypass_register_consumer(&irqfd->consumer);
		if (ret)
			pr_info("irq bypass consumer (token %p) registration fails: %d\n",
				irqfd->consumer.token, ret);
	}
#endif
```

**token = irqfd 的 eventfd_ctx**——这就是 1.2 节第三步的呼应：QEMU 把同一个 eventfd 既注册成 irqfd 又交给 VFIO 当 MSI trigger，两边 token 天然相等。

## 3.2 `kvm_arch_has_irq_bypass()`：三版对比与历史

| 平台 | 实现 | 语义 |
|---|---|---|
| 弱默认 | `return true`（eventfd.c 历史） | 管理器 2015 年引入时的默认 |
| x86（OLK） | `enable_apicv && irq_remapping_cap(IRQ_POSTING_CAP)`（`arch/x86/kvm/x86.c:13450`） | 有 posted interrupt 硬件能力才注册 |
| x86（主线） | `enable_device_posted_irqs`（`x86.c:234`，`hardware_setup` 时 `&= enable_apicv && irq_remapping_cap`） | 同上，2025 年演进版 |
| **arm64（OLK）** | **`return true`（`arch/arm64/kvm/arm.c:2861`）** | **无条件，纯开销的根源** |
| arm64（我们的 patch） | `return kvm_vgic_global_state.has_gicv4` | 有 GICv4 硬件才注册 |

先解释两个术语：**APICv** 是 Intel 的虚拟中断加速（让中断直接在 VM-entry 时注入），**posted interrupt** 是它的一个子特性——硬件把设备中断写进目标 vCPU 的 PIR（posted interrupt request）并投递通知向量，vCPU 在 guest 里运行时中断随 VM-entry 自动合入。**IRQ remapping posting capability** 指 VT-d 的中断重映射表项支持 posted 格式（IRTE 里带 PIR 描述符）。这些都不具备时，x86 的 bypass consumer 注册毫无意义。

历史：`14717e2031862`（2016，Alex Williamson，x86 接入时就带条件）→ `2412405b3141c`（2017，Eric Auger，arm64 接入时直接 true）→ `5f9e1698141a7`（2025，Paolo，搬进 `kvm_host.h` 时原样保留）。arm64 的 `true` 是 2017 年的历史欠账——没有 GICv4 时注册静默无害（不报错不影响功能），上游又没有 100 并发微VM 的场景，所以 8 年没人改。

## 3.3 arm64 的四个 arch 回调（`arch/arm64/kvm/arm.c:2866-2899`）

```c
int kvm_arch_irq_bypass_add_producer(struct irq_bypass_consumer *cons,
				     struct irq_bypass_producer *prod)
{
	struct kvm_kernel_irqfd *irqfd =
		container_of(cons, struct kvm_kernel_irqfd, consumer);

	return kvm_vgic_v4_set_forwarding(irqfd->kvm, prod->irq,
					  &irqfd->irq_entry);
}

void kvm_arch_irq_bypass_del_producer(...)  → kvm_vgic_v4_unset_forwarding(...)
void kvm_arch_irq_bypass_stop(cons)         → kvm_arm_halt_guest(irqfd->kvm)
void kvm_arch_irq_bypass_start(cons)        → kvm_arm_resume_guest(irqfd->kvm)
```

- `stop/start` 就是 v4 ITS save/restore 的配套：`kvm_arm_halt_guest()`（`arm.c:983`）= 对全 VM vCPU 置 `pause` 标志 + `kvm_make_all_cpus_request(KVM_REQ_SLEEP)`。为什么 connect 要暂停 guest？切换投递方式时 vgic 的软件视图（vgic_irq 结构）要变成"转发态"（`irq->hw = true`），这期间不能让 guest 继续处理这条中断，否则新旧状态可能重叠；
- **主线差异**：主线版 `add_producer` 开头多了 MSI 类型 guard（commit `a0d7e2fc61ab5` "KVM: arm64: vgic-v4: Only attempt vLPI mapping for actual MSIs"）——"The only thing we have a chance of directly-injecting is LPIs"，非 MSI 路由直接 return 0。**OLK-6.6 没有这个 guard**；
- **注意 OLK 版不设置 `irqfd->producer`**（对比 x86 版 `x86.c:13462` 会设），所以 OLK 的 routing 更新路径（见 3.5）在 arm64 上实际不生效。

## 3.4 `set_forwarding` 内部（`vgic-v4.c:471`）

```c
int kvm_vgic_v4_set_forwarding(struct kvm *kvm, int virq,
			       struct kvm_kernel_irq_routing_entry *irq_entry)
{
	...
	if (!vgic_supports_direct_msis(kvm))    /* ← 第一道闸：GICv4 能力 */
		return 0;

	its = vgic_get_its(kvm, irq_entry);      /* routing entry 反查 vITS（与 MSI 注入同路） */
	if (IS_ERR(its))
		return 0;

	mutex_lock(&its->its_lock);
	ret = vgic_its_resolve_lpi(kvm, its, irq_entry->msi.devid,
				   irq_entry->msi.data, &irq);   /* DevID/EventID → vgic_irq */
	...
	map = (struct its_vlpi_map) {
		.vm   = &kvm->arch.vgic.its_vm,
		.vpe  = &irq->target_vcpu->...its_vpe,
		.vintid = irq->intid,
		...
	};
	ret = its_map_vlpi(virq, &map);         /* 物理 ITS：ITE → VLPI 映射，岔路 B 建立 */
	...
	irq->hw = true;                          /* vgic 从此按"转发中断"维护 */
	irq->host_irq = virq;
	...
}
```

为什么这个函数"与 MSI 注入同路"？因为直投本质上就是"把注入路径提前硬件化"：软件注入时 KVM 要走一遍 `devid/eventid → vgic_irq → 置 pending` 的翻译；直投则把同一个翻译结果固化进物理 ITS 的映射表，以后由硬件替 KVM 走这段路。

两道闸都是**静默返回 0**（成功）：`vgic_supports_direct_msis()` = `has_gicv4_1 || (has_gicv4 && vgic_has_its(kvm))`（`vgic-mmio-v3.c:51`）；`has_gicv4` 在 vgic 探测时一次性置位（`vgic-v3.c:662`：`if (info->has_v4) has_gicv4 = gicv4_enable`）。**这就是"非 GICv4 主机上 connect 假成功"的代码位置**。

## 3.5 routing 变更（`kvm_irq_routing_update`，`eventfd.c:~640-660`）

```c
	irqfd_update(kvm, irqfd);
#ifdef CONFIG_HAVE_KVM_IRQ_BYPASS
	if (irqfd->producer &&
	    kvm_arch_irqfd_route_changed(&old, &irqfd->irq_entry)) {
		int ret = kvm_arch_update_irqfd_routing(
				irqfd->kvm, irqfd->producer->irq, irqfd->gsi, 1);
		WARN_ON(ret);
	}
#endif
```

转发建立后，guest 改 GSI 路由（如换目标 vCPU）必须同步更新物理映射，否则**直投会投错目标**。两个钩子在 OLK 是 weak 空桩（`eventfd.c:297-309`），且 OLK arm64 不设 `irqfd->producer` → 整个更新路径在 OLK arm64 上是**空转的正确性缺口**。主线已补齐：`4bf3693d36af9` "Unmap vLPIs affected by changes to GSI routing information" + `1fbe6861a6d9` "Explicitly treat routing entry type changes as changes"（arm64 实现在 `arch/arm64/kvm/arm.c`；x86 版 `7a9f08149d30` 已在 OLK-6.6）。后续主线又把两个钩子 fold 成一个（`77bb184ab8801`）。

## 3.6 x86 对照（`arch/x86/kvm/x86.c:13455`）

`add_producer` 做三件事：记录 `irqfd->producer = prod` → `kvm_arch_start_assignment()` → `pi_update_irte(kvm, prod->irq, irqfd->gsi, 1)`（把 IRTE 切到 posted 格式）。`del_producer` 镜像回退。**同一套管理器协议，arch 回调内容完全无关**——这就是第一章自测题 4 的答案落点。

---

# 第四章 生产方：vfio-pci / vfio-ubus / vhost-vdpa

## 4.1 vfio-pci MSI（`drivers/vfio/pci/vfio_pci_intrs.c:~495-535`）

`vfio_msi_set_vector_signal()`（`VFIO_DEVICE_SET_IRQS` 入口）：

1. `request_irq(irq, vfio_msihandler, ...)` —— 宿主中断处理（长途路径的第一跳）；
2. `get_cached_msi_msg()` + `pci_write_msi_msg()` —— 用物理 doorbell 重写设备 MSI 配置（1.2 节第三步）；
3. 注册 producer：

```c
	ctx->producer.token = trigger;       /* eventfd_ctx */
	ctx->producer.irq = irq;
	ret = irq_bypass_register_producer(&ctx->producer);
	if (unlikely(ret)) {
		dev_info(&pdev->dev,
		"irq bypass producer (token %p) registration fails: %d\n",
		ctx->producer.token, ret);
		ctx->producer.token = NULL;    /* 容错：失败只日志，继续跑 */
	}
```

主线新版 API 变为 `irq_bypass_register_producer(&ctx->producer, trigger, irq)`（token 不再由调用方填）。

## 4.2 vfio-ubus（OLK 特有，`drivers/vfio/ubus/vfio_ub_intrs.c:~90-140`）

与 vfio-pci 同构：`request_irq` → `producer.token = trigger; producer.irq = irq_vec;` → 注册 → 失败仅 `ub_info` 日志。**这是 backport xarray 系列时唯一没有上游参照、必须手工适配的文件**。

## 4.3 vhost-vdpa（`drivers/vhost/vdpa.c:185-210`）

```c
static void vhost_vdpa_setup_vq_irq(struct vhost_vdpa *v, u16 qid)
{
	...
	if (!ops->get_vq_irq)          /* 只有带物理 irq 的 vdpa parent（sdev/vp_vdpa）才走 */
		return;
	irq = ops->get_vq_irq(vdpa, qid);
	if (irq < 0)
		return;
	if (!vq->call_ctx.ctx)
		return;
	vq->call_ctx.producer.irq = irq;
	ret = irq_bypass_register_producer(&vq->call_ctx.producer);
	if (unlikely(ret))
		dev_info(...);            /* 失败仅日志 */
}
```

token 在 `VHOST_SET_VRING_CALL` 处理时设置（`vdpa.c:~904`）：`vq->call_ctx.producer.token = vq->call_ctx.ctx`——即 vring call 的 eventfd，QEMU 正是拿它注册了 irqfd，token 匹配。**这是沙箱场景每 vq 一次的 producer 注册**（sdev vdpa parent 提供 `get_vq_irq` 时）。

## 4.4 共同点

- **没有任何生产方设置 `add_consumer/del_consumer`**——connect 的功能性工作全部落在 consumer（KVM）侧的 `add_producer` 里，producer 侧回调只有可选的 stop/start；
- **注册失败全部静默容忍**（日志继续）——所以"假连接""注册失败"在这个子系统里是常态，无人察觉；
- 注册时机都是运行时配置事件（MSI 使能 / vring 设置），晚于 irqfd 注册——决定了配对总是发生在 producer 注册时（第五章）。

---

# 第五章 连接/断开时序与生命周期

## 5.1 典型顺序（QEMU 侧）

```
设备 realize
  └─ kvm_irqchip_add_msi_route() + kvm_irqfd_assign()   ← consumer 先注册
        （持锁：判重 → 查无 producer → 插入 consumers 表）
guest 使能 MSI / vring 启动
  └─ ioctl(VFIO_DEVICE_SET_IRQS) / VHOST_SET_VRING_CALL ← producer 后注册
        （持锁：判重 → 查 consumers 命中 → __connect → 插入 producers 表）
```

**配对永远发生在 producer 注册那一刻**。两个推论：

1. 注册顺序无所谓——若 producer 先注册，就等 consumer 注册时配对，代码完全对称；
2. "跳过 consumer 注册"的优化**必须在注册时刻决定**，无法事后补救（这是第六章讨论方案取舍时的关键约束）。

## 5.2 connect 瞬间（全程持全局 mutex）

```
mutex_lock(&lock)
  prod->stop / cons->stop      → KVM: kvm_arm_halt_guest
                                  （全 vCPU 置 pause + KVM_REQ_SLEEP）
  prod->add_consumer           → （无，所有生产方都没设）
  cons->add_producer           → kvm_vgic_v4_set_forwarding
                                  → its_map_vlpi（硬件建立 VLPI 映射，岔路 B 打通）
                                  → irq->hw = true
  cons->start / prod->start    → KVM: kvm_arm_resume_guest
                                  ★ 即使 add_producer 失败也执行（revert e44b49f623c7 的语义）
mutex_unlock(&lock)
```

## 5.3 连接之后的运行时

- **去程**：设备中断 → 第一章岔路 B（resident 直投 / 非 resident doorbell）；
- **维护路径**：vPE 换入换出时 `vgic-v4.c` 的 flush/sync（`kvm_vgic_v4_flush_hwstate/sync_hwstate`）、doorbell 亲和迁移；
- **guest 的 ITS 命令要 hooks 到物理 ITS**（`vgic-v4.c` 头注释 43-56 行）：INT/CLEAR → `irq_set_irqchip_state`（物理 ITS 命令）；DISCARD → unmap；MOVI → VMOVI 改目标 vPE——**正是 sdev INT/VSYNC 旁路复用的同一套回调**。

## 5.4 拆除（顺序敏感）

```
guest 关 MSI / vring 停
  └─ VFIO/VHOST 注销 producer
        mutex_lock → __disconnect（stop 两边 → del_producer
        → kvm_vgic_v4_unset_forwarding → its_unmap_vlpi → irq->hw = false
        → start 两边）→ 摘链 → unlock
        此时中断退回岔路 A（软件注入）
  └─ kvm_irqfd_deassign 注销 consumer（持锁 → 无配对 → 摘链）
```

顺序由 QEMU 的 teardown 流程保证（producer 先死，consumer 后死）；顺序反了也不致命（配对不成立则各自摘链），但会造成短暂窗口内直投映射存在而触发源已注销——实现上由 stop 静默机制兜底。

## 5.5 非 GICv4 主机上的"假连接"

`set_forwarding` 第一道闸 `vgic_supports_direct_msis()` 为 false → **返回 0（成功）** → `__connect` 返回 0 → producer/consumer 照常入表、照常记录"已连接"——但硬件上什么都没发生。每 vq 一次 connect 的真实成本：全局 mutex + 全 vCPU halt/resume kick + 空转的 v4 调用。这就是第六章要消灭的纯开销。

---

# 第六章 性能瓶颈与优化（沙箱场景）

## 6.1 瓶颈：每次注册都撞全局锁

100 并发微VM 启动时，每台 VM 产生：

- **consumer 注册**：每 irqfd 一次（virtio 设备 MSI-X 多向量，每 VM 约 8~20 次）——`mutex_lock` + 链表判重遍历 + 插表；
- **producer 注册**：每 vq 一次（vhost-vdpa/ubus，`get_vq_irq` 存在时）——`mutex_lock` + 判重 + 查 consumer + **空转 connect**（5.5 节：halt/resume + set_forwarding 白跑）；
- **注销**：又是两轮持锁。

几百次全局锁竞争 + 每次 connect 的 halt/resume kick，就是沙箱启动慢的直接原因。

## 6.2 实测与两项既有优化

- **xarray 系列**（第二章 2.3）：消灭 O(n) 遍历，**但 mutex 还在**——"大大优化了性能"；
- **关 config（`CONFIG_HAVE_KVM_IRQ_BYPASS=n`）**：砍掉 consumer 侧全部注册 + 空转 connect，**C100N100 avg 7~8ms 收益**；
- 两个事实的对比说明：**锁内优化（xarray）与砍注册（config-off）是正交的两笔收益**，都要拿。

注意 config-off 只砍 consumer 侧：producer 侧仍注册（`IRQ_BYPASS_MANAGER` 被 arm64 KVM / vfio-pci / vhost 强制 select，`arch/arm64/kvm/Kconfig:41`），只是查不到 consumer、不再 connect。所以 7~8ms 是 consumer 侧 + connect 空转的收益。

## 6.3 优化一：能力 gate（已产出主线 patch）

把 arm64 的 `kvm_arch_has_irq_bypass()` 从恒 true 改成按硬件能力：

```c
static inline bool kvm_arch_has_irq_bypass(void)
{
	return kvm_vgic_global_state.has_gicv4;
}
```

依据（三层）：

1. arm64 上 consumer 注册的唯一功能落点是 `set_forwarding`，其第一道闸就是 `vgic_supports_direct_msis()`（根在 `has_gicv4`）——没能力 = 注册纯开销；
2. sdev 旁路不走管理器，且自身使能 `sdev_enable = has_gicv4 && virt_msi_bypass`（`shadow_dev.c:320`）——同样依赖 GICv4，不受 gate 影响；
3. x86 从 2016 年起就是能力 gate（`14717e2031862` → 主线 `enable_device_posted_irqs`）。

产出：主线 patch（atomgit 仓库分支 `kvm-arm64-irqbypass-gicv4`，commit `27814cfe050bd`，patch 文件 `0001-KVM-arm64-Register-irq_bypass-consumers-only-with-GI.patch`）。**非 GICv4 主机（Kunpeng 920 等）上完全复现 config-off 的 7~8ms，功能严格无损**。

**边界：GICv4.1 主机（Kunpeng 930）上 gate 为 true**——那里 bypass 是负载路径（sdev/直通 its_map_vlpi 真在干活），不能照砍。

## 6.4 优化二（930 场景）：运行时开关

| 方案 | 实现 | 工作量 | 适用 |
|---|---|---|---|
| 宿主级模块参数 | `irqbypass.disabled=1`，register/unregister 入口静默 return 0 | ~20 行 | 沙箱专用池，零 VMM 改动 |
| per-VM cap | `kvm_arch_has_irq_bypass(kvm)` 加 kvm 参数 + 新增 `KVM_CAP_ARM_IRQ_BYPASS`，VMM 对沙箱 VM 关闭 | 内核 ~40 行 + VMM 改动 | 混部宿主 |

两种都必须先验证 **sdev I/O 无回归**（930 上直投是性能特性）。

## 6.5 顺手要带回来的主线修复

| commit | 内容 | 性质 |
|---|---|---|
| xarray 8-patch 系列 | 锁内 O(1)（2.3 节） | 性能兜底 |
| `a0d7e2fc61ab5` | add_producer 加 MSI 类型 guard | 减少空转 + 正确性 |
| `4bf3693d36af9` + `1fbe6861a6d9` | arm64 实现 `kvm_arch_update_irqfd_routing`（routing 变更时重映射/撤销 vLPI） | **OLK 的正确性缺口** |
| （`7a9f08149d30` x86 版 routing 修复） | —— | 已在 OLK-6.6 |

## 6.6 验证方法清单

1. `dmesg | grep GICv4`——vgic 探测打印 "GICv4 support enabled/disabled"，一眼确认测试机硬件；
2. kprobe 挂 `kvm_vgic_v4_set_forwarding`——非 v4 主机应只见返回 0；统计 `irq_bypass_register_consumer` 调用次数；
3. lockstat/bpftrace 统计 `irqbypass` 全局 mutex 的等待时间（consumer vs producer 拆分）；
4. C100N100 复测（gate 后预期 ≈ config-off 的 7~8ms）；
5. 930 + sdev 场景：netperf/fio 验证 I/O 无回归。

## 6.7 一句话总纲

> irq_bypass 是一个"协议无关、硬件无关"的配对层；它的全部价值在 `__connect` 里 consumer 的 `add_producer` 回调（arm64 = `its_map_vlpi`）。没有 GICv4，这个回调从第一行开始就是摆设——**所以性能优化的第一性原则不是"把锁做得更快"，而是"没能力就别注册"**；xarray 只是给"有能力"的场景兜底。

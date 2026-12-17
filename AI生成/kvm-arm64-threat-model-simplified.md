# KVM/arm64 虚拟化精简模型（12 元素 / 4 条工作流 · 学习版）

> **这份笔记的用法**：把 KVM/arm64 虚拟化浓缩成 **12 个元素**和 **4 条工作流**，供逐条学习。建议路径：**先认元素（§2）→ 看总图（§1）→ 一条一条学流（§3，每条流有类比、分步讲解、小图）→ 最后回看威胁（§5）**。想查单条流内部每个函数帧，翻配套的调用栈笔记（§6）。
> **基准**：`ls64-kvm` @ `55df8fdbbfca`，VHE（host 内核在 EL2），GICv3。

---

## 0. 一句话先记住四件事

KVM 虚拟化 = 让 guest 以为自己独占一台机器，实际与其它 VM 共享。要做四件事：

| 流 | 一句话 | 类比 |
|---|---|---|
| **① 陷出/重入流** | guest 什么时候停下来、怎么再跑起来 | 车在路上，交警（hyp）管现场，交管中心（KVM 循环）管大事 |
| **② 内存翻译流** | guest 只能访问自己内存的"通行证"制度 | Stage-2 页表 = 访客通行证清单，缺页 = 补发一张 |
| **③ 中断流** | 让 guest 知道"有事情发生了" | 物业登记册（软件）→ 快递柜（硬件 LR）→ 业主取件 |
| **④ 设备直通流** | 设备绕开 CPU 直接和 guest 内存打交道 | 送货员（设备）刷卡（SMMU）送货，按门铃（MSI）通知 |

---

## 1. 总图（12 元素 + 4 流）

```mermaid
flowchart TD
    Guest[外部实体：guestOS<br/>EL1+EL0]
    QEMU[外部实体：QEMU 进程<br/>host EL0]
    Dev[外部实体：物理设备<br/>PCIe/DMA/MSI]

    KVM(处理过程：KVM 公共层<br/>ioctl/memslot/irqfd)
    LOOP(处理过程：KVM 循环<br/>run loop/陷出处理/缺页)
    VGIC(处理过程：vGIC/vITS 模拟<br/>状态机/ITS 命令)
    HYP(处理过程：hyp<br/>世界切换/TLBI/LR)
    VFIO(处理过程：VFIO 驱动<br/>IOMMU/SMMU 域)
    GICHW(处理过程：GIC/ITS<br/>硬件)

    S2[(数据存储：S2 页表)]
    VCPU[(数据存储：vCPU 状态)]
    VGICST[(数据存储：vGIC 中断状态)]

    subgraph DOM_GUEST[Guest 域（不可信）]
        Guest
    end
    subgraph DOM_USER[Host 用户态（VMM）]
        QEMU
    end
    subgraph DOM_KERN[Host EL2 内核（KVM）]
        KVM
        LOOP
        VGIC
        HYP
        VFIO
        S2
        VCPU
        VGICST
    end
    subgraph DOM_HW[硬件域]
        GICHW
        Dev
    end

    %% ① 陷出/重入流
    Guest <-->|"① trap ⇄ eret 重入"| HYP
    HYP <-->|"① 未处理退出 ⇄ vcpu run 重入"| LOOP
    LOOP <-->|"① fault/ctxt/requests 读写"| VCPU
    LOOP -->|"① MMIO 等退出回报"| QEMU
    QEMU -.->|"① MMIO 回填/再入"| LOOP
    KVM -->|"① 请求位/KICK"| LOOP

    %% ② 内存翻译流
    QEMU -->|"② memslot 配置"| KVM
    LOOP -->|"② 缺页映射/权限更新"| S2
    HYP -->|"② VTTBR/VTCR 装载 + TLBI"| S2
    S2 -.->|"② 硬件 walker 翻译（隐含）"| Guest

    %% ③ 中断流
    QEMU -->|"③ irqfd/MSI 注入请求"| KVM
    LOOP -->|"③ 注入/ITS 命令"| VGIC
    Guest -.->|"③ ITS/LPI 表读写"| VGIC
    VGIC <-->|"③ 状态机"| VGICST
    VGIC -->|"③ LR 装载"| HYP
    HYP -->|"③ LR/VMCR 世界切换"| GICHW
    GICHW -->|"③ doorbell/maintenance"| HYP
    GICHW -.->|"③ GICv4 直投"| VGIC

    %% ④ 设备直通流
    KVM -->|"④ VFIO fd 挂载"| VFIO
    QEMU -->|"④ VFIO 映射（map/pin）"| VFIO
    Dev -->|"④ DMA（IOVA）"| VFIO
    VFIO -->|"④ 翻译后访存"| Guest
    Dev -->|"④ MSI 门铃（汇入 ③）"| GICHW
```

---

## 2. 先认元素（12 个）

**外部实体**（系统之外的参与者）：
- **guestOS**：跑在 EL1/EL0 的不可信租户。它的一切行为都可能有问题，所有威胁的源头。
- **QEMU 进程**：VMM（虚拟机管理器），host 用户态。它配置一切（内存、中断路由），但按"可能被攻破"对待。
- **物理设备**：DMA 读写 + 发 MSI 的硬件，同样不可信。

**处理过程**（干活的）：
- **KVM 公共层**：QEMU 进内核的入口——ioctl 参数校验、memslot 管理、irqfd/ioeventfd。
- **KVM 循环**：vCPU 的运行循环 + 陷出处理 + 缺页处理——KVM 的"大脑"。
- **vGIC/vITS 模拟**：用软件实现 GICv3 中断状态机和 ITS 命令语义——"大脑"里的"中断部门"。
- **hyp**：世界切换临界区——进出 guest 的开关门、TLBI 指令、LR 装载，guest 陷出的第一落点。
- **VFIO 驱动**：直通设备的管理者——IOVA→PA 翻译、pin 页、SMMU 域。
- **GIC/ITS 硬件**：物理中断分发器，经 hyp 与软件交互。

**数据存储**（放状态的）：
- **S2 页表**：guest 地址→物理地址的翻译规则。**内核写、硬件只读**——这是"通行证清单"。
- **vCPU 状态**：mode/requests/fault/ctxt——hyp 写现场（fault），循环读处理。
- **vGIC 中断状态**：每个中断的 pending/active/优先级/目标 vCPU——软件账本。

---

## 3. 四条工作流逐一学习

### 流 ① 陷出/重入流 —— 控制：guest 什么时候停下来，怎么再跑起来

**这条流回答的问题**：guest 正在跑，突然需要 hypervisor 介入（缺页、执行特权指令、收到物理中断）——**谁叫停它？现场放哪？处理完怎么继续？**

```mermaid
flowchart LR
    G((guestOS)) -->|"1. 遇到要介入的事"| H((hyp))
    H -->|"2. 简单事就地处理"| G
    H -->|"3. 大事交现场"| L((KVM 循环))
    L <-->|"现场放这里"| V[(vCPU 状态)]
    L -->|"4. MMIO 等交 QEMU"| Q[QEMU]
    Q -.->|"回填"| L
    L -->|"5. 处理完交还 CPU"| H
    H -->|"eret"| G
```

**五步**：

1. **硬件叫停**：guest 执行缺页访存 / 特权指令 / 收到物理中断 → 硬件自动暂停 guest，把"为什么停"写进寄存器（ESR_EL2 等），跳到 hyp。
2. **hyp 现场过滤**：高频简单的事（guest 读中断接口寄存器等）在 hyp 就地处理，**直接放行重入**——guest 甚至不知道自己停过。
3. **大事移交**：hyp 处理不了，把现场抄进 `vCPU 状态`（fault），返回 KVM 循环。
4. **循环分派处理**：按原因分类——缺页→走流②、MMIO→找 QEMU、PSCI→改别的 vCPU 状态（拉 vCPU 的故事见故事集）。
5. **交还 CPU**：处理完，KVM 循环把 CPU 还给 hyp → hyp 恢复 guest 现场 → eret → guest 接着刚才的指令继续跑。

**一句话记忆**：**hyp 是交警（小事现场处理），KVM 循环是交管中心（大事立案处理），vCPU 状态是事故记录本。**

---

### 流 ② 内存翻译流 —— 隔离：guest 只能访问自己的内存

**这条流回答的问题**：guest 说"我要访问地址 X"——**凭什么相信它访问的是自己的内存？翻译规则谁写、谁查、谁维护？**

```mermaid
flowchart LR
    G((guestOS)) -.->|"1. 每次访存都查证"| S2[(S2 页表)]
    G -->|"3. 查不到 → 缺页"| L((KVM 循环))
    L -->|"4. 查地图拿页 → 写翻译规则"| S2
    H((hyp)) -->|"5. 装载页表指针 + 失效"| S2
    Q[QEMU] -->|"0. 配置内存地图"| L
```

**六步**：

1. **硬件查证**：guest 每次访存，硬件自动拿 `S2 页表` 查："这个地址翻到哪块物理内存？允许读/写/执行吗？"——查得到且允许就直接放行（绝大多数情况，这就是虚拟化开销小的原因）。
2. （隐含）hyp 在世界切换时把"用哪张表、什么格式"写进寄存器（VTTBR/VTCR）。
3. **缺页**：查不到 → 硬件叫停 guest（进流①）→ KVM 循环接到缺页。
4. **补发通行证**：KVM 查内存地图（memslot：guest 地址 ↔ QEMU 进程内存）→ 找到宿主物理页 → 把翻译规则写进 `S2 页表`。
5. **重跑**：guest 重执行刚才的指令 → 这次查得到 → 继续跑。
6. **反向维护**：宿主要回收内存时，先删 S2 条目 + 刷 TLB（让 guest 再查就缺页），才敢动物理页——顺序反了就是跨 VM 泄露。

**一句话记忆**：**S2 页表是通行证清单，硬件是门卫（只读不写），KVM 循环是发证机关，缺页就是"补办一张"。**

---

### 流 ③ 中断流 —— 事件：让 guest 知道"有事发生了"

**这条流回答的问题**：QEMU/设备要通知 guest——**中断请求怎么变成 guest 感知到的"来电"？软件和硬件两本账怎么保持一致？**

```mermaid
flowchart LR
    Q[QEMU 或设备] -->|"1. 注入请求"| K((KVM 公共层))
    K -->|"2. 转交"| L((KVM 循环))
    L -->|"3. 交给中断部门"| V((vGIC 模拟))
    V <-->|"4. 软件账本"| VS[(vGIC 中断状态)]
    V -->|"5. 进 guest 前写硬件"| H((hyp))
    H -->|"LR 寄存器"| GIC[(GIC 硬件)]
    GIC -->|"guest 读 IAR 感知"| G((guestOS))
```

**六步**：

1. **请求到达**：QEMU 模拟的设备（经 irqfd）或 guest 自己（经 MSI/ITS 命令）发出"我要打扰 guest"。
2. **转交**：KVM 公共层把请求位/注入请求交给 KVM 循环。
3. **软件记账**：vGIC 模拟校验（中断号合法？目标是谁？）→ 更新 `vGIC 中断状态`（pending）+ 选目标 vCPU。
4. **叫醒目标**：目标在睡觉（WFI）→ 叫醒；在跑 → 踢一脚让它退出。
5. **交给硬件**：vCPU 下次进 guest 前，把软件账本算好的中断写进硬件寄存器（LR）——**软件账本 → 硬件快递柜**。
6. **guest 取件 + 对账**：guest 运行时读 IAR 拿到中断 → 处理 → EOI；guest 退出时 KVM 把硬件状态折回软件账本（fold），两本账一致。

**一句话记忆**：**vGIC 状态是物业登记册（软件），LR 是快递柜（硬件），guest 是业主；进出 guest 各对一次账。**

---

### 流 ④ 设备直通流 —— I/O：设备绕开 CPU 和 guest 内存打交道

**这条流回答的问题**：直通设备怎么直接读写 guest 内存？**谁保证它只能碰自己该碰的页？它干完活怎么通知 guest？**

```mermaid
flowchart LR
    Q[QEMU] -->|"1. 许配设备 + 建翻译表 + 钉页"| V((VFIO 驱动))
    D((物理设备)) -->|"2. DMA 事务"| V
    V -->|"3. 翻译后访存"| G((guestOS 内存))
    D -->|"4. MSI 门铃"| GIC[(GIC 硬件)]
    GIC -->|"汇入流③"| G
```

**四步**：

1. **准备（一次性）**：QEMU 把设备许配给 VM（fd 挂载），建立设备的翻译表（IOVA→物理页），并把页**钉住**（pin，防止宿主回收）。
2. **DMA 纯硬件**：设备发起 DMA → SMMU 硬件按翻译表翻地址 → 数据直接落进 guest 内存——**全程 CPU 和 KVM 不参与**。
3. **通知**：设备干完活发 MSI → 走流③的注入链，guest 收到中断去处理数据。
4. **撤销（顺序不能反）**：先删翻译表（设备再也不能翻到这个页）→ 再解除钉页——反了的话，设备可能写到已释放的页。

**一句话记忆**：**设备是送货员，SMMU 翻译表是门禁卡，pin 是"货没送完不许收房"，MSI 是按门铃。**

---

## 4. 信任边界（谁不信任谁）

| 边界 | 不信任谁 | 靠什么守 |
|---|---|---|
| Guest ↔ Host | guestOS | trap 配置 + S2 翻译 + hyp 过滤 + 分派白名单（流①②） |
| QEMU ↔ KVM | QEMU（按被攻破对待） | mm 归属检查 + 参数校验（各流配置段） |
| VM ↔ VM | 互不信任 | S2 + VMID + TLB 失效完整性（流②） |
| guest 表 ↔ KVM 解析器 | guest 写自己的 ITS 表 | 可见性检查 + 失败安全（流③） |
| 设备 ↔ 内存/中断 | 物理设备 | IOMMU 域 + pin + 撤销顺序（流④） |

---

## 5. 每条流的关键威胁（学完流再回来看）

| 流 | 最该记住的威胁 | 一句话 |
|---|---|---|
| ① | 请求位无消费者（D4） | 循环可能永远停不下来 |
| ② | TLB 失效不完整（I1）/ S2 映射越界（E1） | 本模型最高价值不变量——"通行证制度"本身 |
| ③ | ITS 命令无节流（D1）/ 表篡改（T1） | guest 的输入面最大处 |
| ④ | VFIO fd 任意挂载（E2） | 许配环节的信任假设 |

完整 22 项威胁见完整模型笔记；本模型刻意简化掉的（vhost、coalesced、PVM 等）见 §0 精简说明（完整模型笔记的对应章节）。

---

## 6. 学习顺序建议与配套笔记

1. **先学流①**——它是地基：流②③④ 的"叫停"和"继续"都走它；
2. 再学流②（隔离本体）→ 流③（事件）→ 流④（设备）；
3. 想深入单条流内部：每步对应的函数帧查 [kvm-arm64-flow-callstacks.md](kvm-arm64-flow-callstacks.md)；
4. 想看每条流的完整事件故事（带状态变化时间线）：[kvm-arm64-flow-stories.md](kvm-arm64-flow-stories.md)；
5. 正式威胁分析结论以 [kvm-arm64-stride-threat-model.md](kvm-arm64-stride-threat-model.md) 为准。

> **精简说明**（从完整模型删了什么）：Guest RAM/ITS 表并入 guestOS；memslot/kvm_io_bus 并入 KVM 公共层；TLB/硬件 walker 隐含；SMMU 并入 VFIO 驱动；vhost/Host MM/PVM/coalesced 删除（其威胁在本模型不可见）。数据流从 18 条合并到 4 条，合并后单条流内部的校验点粒度消失——需要时回完整模型查。

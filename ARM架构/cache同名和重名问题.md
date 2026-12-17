
cache的物理结构
---------------

![alt text](images/image.png)


Cache 并不是一块简单的 SRAM 存储空间，而是由大量 Cache Line 组成，并通过 Set、Way、Tag 等结构组织起来的存储阵列。

- Set：一组可以存放某个地址对应 Cache Line 的位置。
- Way：Set 中的一个存储位置。
- Cache Line：实际存放缓存数据的基本单位。

![alt text](images/image-1.png)

这个 Cache 有：
- 64 个 Set
- 每个 Set 有 8 个 Way
- 每个 Way 存储一个 Cache Line
- 每个 Cache Line 有 64 Bytes

一个cacheline包含什么数据：

![alt text](images/image-2.png)

如何根据地址找到cacheline：

![alt text](images/image-3.png)

实际访问流程：
1. Index 选择一个 Set。
2. 读取这个 Set 中 8 个 Way 的 Tag。
3. 将请求地址的 Tag 与 8 个 Tag 进行比较。
4. 找到匹配的 Way。
5. 根据 Offset 取出需要的数据。

cache的同名问题
--------------

同名问题是指1个VA映射到2个不同的PA上。

假设 Cache 使用 VIVT：
1. 进程 A 访问 VA 0x1000，缓存 PA 0x5000 的数据。
2. CPU 切换到进程 B。
3. 进程 B 访问 VA 0x1000。
4. Cache 可能直接命中进程 A 留下的数据。


解决方案：
1. CPU通过VA2访问时，刷新一遍cache
2. 使用ASID标注不同进程，VA+ASID进行PA的查询


cache重名问题
--------------

重名问题是指2个不同的VA映射到了相同的PA上。

假设 Cache 使用虚拟地址进行索引和标记（VIVT）。
1. CPU 通过 VA1 访问 PA 0x5000。
2. Cache 将数据缓存到 VA1 对应的位置。
3. CPU 又通过 VA2 访问同一个 PA。
4. Cache 可能认为这是另一个缓存对象，再缓存一份。

解决方案：
1、PIPT：Physically Indexed, Physically Tagged。

- Index 使用 PA。
- Tag 使用 PA。

无论通过哪个 VA 访问，只要最终 PA 相同，就会定位到相同的 Cache Set 和 Tag。
VA1 -> PA 0x5000 -> Cache
VA2 -> PA 0x5000 -> Cache
                     |
                     v
                同一个 Cache Line


因此不会因为 VA 不同而产生两份 Cache 副本。

2、使用 VIPT
VIPT：Virtually Indexed, Physically Tagged。

- Index 使用 VA。
- Tag 使用 PA。

缺点是需要先完成地址转换，才能进行 Cache 查找，可能增加访问延迟。

![alt text](images/image-4.png)

这里不同的VA得到了相同的index，因为Cache Index 不一定使用 VA 的高位地址，它可以只使用 VA 的页内偏移（Page Offset）部分。如果 VA1 和 VA2 映射到同一个 PA，那么它们的 Page Offset 必然相同。

3、软件维护 Cache 一致性
如果硬件不能保证不同 VA 的别名映射进入同一个 Set，那么就需要软件额外处理。

例如：
- 限制不同 VA 的映射关系。
- 映射建立或修改时执行必要的 Cache Maintenance。
- 对存在别名的内存采用特定映射策略。
Linux 在某些架构和特殊内存映射场景中，需要处理 Cache Aliasing 问题。


CTR_EL0和CLIDR_EL1
-----------------

首先，介绍2个概念，PoU和PoC。
- PoU Point of Unification：对于某个 PE，指令访问和数据访问能够保证观察到同一份内存副本的点。
- PoC Point of Coherency：系统中所有能够观察该内存位置的相关观察者，在 PoC 处能够观察到一致的内存副本。

CTR_EL0：判断是否需要显式维护 Cache

| Bit | 字段 | 含义 |
|---|---|---|
| [31] | RES1 | 保留位，固定为 1 |
| [30] | RES0 | 保留位 |
| [29] | DIC | 是否需要显式 I-Cache invalidate |
| [28] | IDC | 是否需要显式 D-Cache clean |
| [27:24] | CWG | Cache Writeback Granule |
| [23:20] | ERG | Exclusive Reservation Granule |
| [19:16] | DminLine | 最小 D-Cache Line 大小 |
| [15:14] | L1Ip | L1 I-Cache 索引策略 |
| [3:0] | IminLine | 最小 I-Cache Line 大小 |

重点看下DIC和IDC
- IDC Instruction to Data Coherency 相关的 D-Cache 维护要求。0代表需要显式将 D-Cache Clean 到 PoU。
- DIC Data to Instruction Coherency 相关的 I-  维护要求。0代表需要显式将 I-Cache Invalidate 到 PoU。

什么意思？举个例子，假设CPU修改一段代码：

```
*(u32 *)addr = new_instruction;
```

新指令首先可能进入 D-Cache。

如果 D-Cache 中的数据还没有传播到 PoU，那么 I-Cache 侧可能仍然看不到新指令。

所以 IDC=0 时，需要显式执行：

```
dc cvau, x0
```

即使 D-Cache 已经把新指令同步到 PoU，I-Cache 里面也可能还保留着旧指令。

所以 DIC=0 时，需要执行：

```
ic ivau, x0
```

| IDC | DIC | 自修改代码需要的显式维护 |
|---|---|---|
| 0 | 0 | D-Cache Clean + I-Cache Invalidate |
| 0 | 1 | D-Cache Clean |
| 1 | 0 | I-Cache Invalidate |
| 1 | 1 | 两者都不需要 |

CLIDR_EL1：描述 Cache 层级

它主要回答两个问题：
1. 系统实现了哪些级别的 Cache？
2. Cache 层级中，哪些级别涉及 Unification 和 Coherency？

| 字段 | 含义 |
|---|---|
| Ctype1~Ctype7 | 各级 Cache 的类型 |
| LoUIS | Level of Unification Inner Shareable |
| LoC | Level of Coherency |
| LoUU | Level of Unification Uniprocessor |
| ICB | Inner Cache Boundary（较新架构） |

这3个字段尤为重要：
- LoUU：表示单处理器范围内，为了维护到 PoU，需要涉及到的 Cache 层级。
- LoUIS：表示 Inner Shareable 范围内，为了维护到 PoU，需要涉及到的 Cache 层级。
- LoC：表示为了维护到 PoC，需要涉及到的 Cache 层级。

举个例子：

假设一个系统：
- L1：每个 CPU 私有。
- L2：每个 CPU 私有。
- L3：多个 CPU 共享。

那么可能出现：

- LoUU = 2。
- LoUIS = 3。
- LoC = 3。

这里的数字表示 Cache Level，而不是 Cache 容量或数量。注意，这只是一个帮助理解的示例，实际数值由处理器实现决定。

CSSELR_EL1、CCSIDR_EL1：获取 Cache 几何参数

它们解决一个问题：软件如何知道每一级 Cache 有多少 Set、多少 Way，以及 Cache Line 有多大？

CSSELR 是 Cache Size Selection Register。CCSIDR 是 Current Cache Size ID Register。他们配合使用：

```
// 选择 L1 Data Cache
msr     csselr_el1, x0
l
// 确保选择生效
isb

// 读取对应 Cache 信息
mrs     x1, ccsidr_el1
```



参考：
1. https://wangzhou.github.io/CPU中cache和MMU的基本逻辑/
2. https://github.com/wangzhou/notes/blob/master/ARM/ARM64%E4%B8%ADcache%E7%9A%84%E5%90%8C%E5%90%8D%E9%87%8D%E5%90%8D%E9%97%AE%E9%A2%98

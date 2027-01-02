---
categories: [network]
layout: single
title: "Linux 收包与发包全链路：ring、NAPI、softirq、backlog"
date: 2026-12-09 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 13
tags: [linux, networking, kernel]
---

> 上一篇讲了一张网卡在内核里是什么、怎么判断它是否健康。这一篇回答专栏开头留下的那个问题：一个包从网卡进入主机、最终到达进程，以及一个包从进程发出、最终离开网卡，中间到底经过了哪些环节。理解了这条路径，你才能把“丢包”归因到具体的某一段，而不是笼统地说“网络有问题”。

## 1. 先看两张总图

### 1.1 收包路径

```text
网卡 PHY（物理信号）
   |
   | DMA：网卡把帧直接写进内存
   v
RX ring buffer（驱动预分配的描述符环形队列）
   |
   | 硬件中断（IRQ）
   v
驱动：关闭本队列中断，把队列挂进 NAPI 调度
   |
   | softirq（NET_RX_SOFTIRQ）
   v
net_rx_action()：按预算轮询 NAPI，取出 skb
   |
   | 需要跨 CPU 时，先进入目标 CPU 的 backlog
   v
协议栈入口 __netif_receive_skb_core()
   |
   v
路由判断（本机 or 转发）→ Netfilter → TCP/UDP
   |
   v
Socket 接收队列 → 进程 read() / recv()
```

### 1.2 发包路径

```text
进程 write() / send()
   |
   v
Socket → TCP/UDP（分段、加头、窗口与拥塞控制）
   |
   v
路由 / 邻居（选择出口网卡，解析下一跳 MAC）
   |
   v
Netfilter / conntrack
   |
   v
qdisc（排队、调度、整形，这里是限速和尾丢弃的发生地）
   |
   v
驱动 ndo_start_xmit：从 TX ring 取描述符，挂上 skb
   |
   v
TX ring buffer → 网卡 DMA 读走 → 物理链路
   |
   v
发送完成中断（可能聚合）回收描述符
```

两条路径合起来，就是专栏主线“从网卡到 Socket”的完整展开。

## 2. 收包路径逐步拆解

### 2.1 网卡 → DMA → ring buffer

网卡收到帧后，不通过 CPU 一个字节一个字节地搬，而是用 DMA 直接把帧写进主机内存。驱动提前在内核里分配好一块块内存，用“描述符”登记地址，这些描述符组成一个环形队列，就是 **RX ring buffer**。

ring 的作用是吸收突发：网卡可以在 CPU 还没来得及处理时，先把若干帧暂存在 ring 里。ring 越大，能吸收的突发越强，但内存占用和潜在延迟也越高。

看 ring 大小：

```bash
ethtool -g eth0
```

它会给出 RX/TX 的当前值和硬件最大值。如果 ring 太小，突发来临时网卡没地方写，帧只能被丢弃——这类丢弃往往体现在 `ethtool -S` 的 `rx_fifo_errors` 或 `rx_missed_errors` 上。调整 ring 用 `ethtool -G`，但要注意：**调大 ring 不是免费的**，它增加内存占用，并且在高负载下可能增加缓冲延迟，应先观测后调整。

### 2.2 中断 → NAPI

经典模型是“每来一个包，网卡发一次中断”。包量一大，中断会淹没 CPU。NAPI 把模型改成“**第一个中断触发，之后暂时关中断、改用轮询**”：

1. 第一个包到达，触发硬件中断。
2. 中断处理函数里，驱动关闭该队列的中断，并把队列挂进 NAPI 调度列表。
3. CPU 在 softirq 上下文里轮询这个队列，一次取出多个包。
4. 取完后，重新打开中断。

NAPI 的意义是：在高吞吐时用轮询摊销中断开销，在低流量时又能及时响应。它同时改变了两个关键语义：**包不再“一个中断一个包”**，以及**softirq 里处理多少包受预算控制**。

与 NAPI 配合的还有“中断合并”（interrupt coalescing）：驱动可以故意攒够 N 个包、或等够 T 微秒再发一次中断。`ethtool -c eth0` 能看这些参数。合并越激进，中断次数越少、吞吐越高，但单个包的处理延迟越大；合并越保守，延迟越低，但中断开销越大。这是“吞吐 vs 延迟”最典型的一处权衡，也是下一篇调优要反复遇到的主题。

### 2.3 softirq 与 `netdev_budget`

中断返回后，内核会处理 pending 的 softirq。收包对应的 softirq 是 `NET_RX_SOFTIRQ`，入口是 `net_rx_action()`。

`net_rx_action()` 不会无限轮询，它受预算约束：

```bash
cat /proc/sys/net/core/netdev_budget       # 默认 300
cat /proc/sys/net/core/netdev_budget_usecs # 默认 2000（微秒）
```

- `netdev_budget`：一轮 softirq 最多处理多少个包。
- `netdev_budget_usecs`：一轮 softirq 最多用多少时间。

预算用完了，剩下的包留给下一轮 softirq 再处理。这保证了软中断不会永远霸占 CPU，但也意味着：**当预算不够时，包会积压甚至被丢，而不是被立即处理完。**

预算被耗尽的证据在 `/proc/net/softnet_stat` 的第三列 `time_squeeze`（下面会细讲）。

### 2.4 backlog 与 `ksoftirqd`

softirq 默认在“中断返回时”就地执行。但如果软中断工作量太大，内核会把它们交给每 CPU 的 `ksoftirqd` 内核线程处理，避免软中断无限占用用户进程的时间片。用 `ps` 能看到：

```text
ksoftirqd/0
ksoftirqd/1
...
```

`backlog` 是另一个容易混淆的概念。它指的是每 CPU 的“输入队列”（`softnet_data` 里的 `input_pkt_queue`）。当包在 CPU A 上被接收、但按流应该由 CPU B 处理（例如启用了 RPS/流控，或多队列把中断投到了不同 CPU）时，包会先被放进 CPU B 的 backlog，等 CPU B 的 softirq 来处理。

backlog 有长度上限：

```bash
cat /proc/sys/net/core/netdev_max_backlog   # 默认 1000
```

当 backlog 满时，新到的包直接被丢弃，这个丢弃会计入 `/proc/net/softnet_stat` 的第二列 `dropped`。注意：**这类丢弃发生在内核软中断层，网卡和驱动通常是“无辜”的**，因此 `ethtool -S` 里往往看不到对应增长。

### 2.5 协议栈入口与分发

包经过 NAPI 轮询、backlog 调度后，到达协议栈入口 `__netif_receive_skb_core()`。这里按以太网类型分发：`ARP` 进邻居子系统，`IPv4/IPv6` 进协议处理。`tcpdump` 依赖的 AF_PACKET 抓包点也在这条路径上——这也是为什么抓包能看到包、但包仍可能“抓到了却没被应用收到”，因为抓包点和后续协议栈处理不是一回事。

`tcpdump` 抓包点位于协议栈入口附近，它看到的是“进入分发前”的帧；而协议栈之后还可能因为路由、Netfilter、Socket 队列满等原因丢弃。所以“抓到了 SYN 但没有后续响应”这类现象，不能只看抓包，还要对照后面几层的计数器。

随后是路由判断——本机包继续上送到 TCP/UDP，转发包则转去出口。再往上就是第一篇总纲里讲过的 Netfilter、conntrack、Socket 接收队列。

## 3. 发包路径逐步拆解

### 3.1 Socket → 协议栈

进程 `write()` 之后，数据进入 Socket 缓冲。TCP/UDP 完成分段、加头、窗口和拥塞控制后，内核用目的地址查路由，确定出口网卡和下一跳，再查邻居表把下一跳 IP 解析成 MAC。这一步回答的是上一篇之后自然延伸的问题：“包从哪张网卡出去、目的地 MAC 是谁”。

### 3.2 qdisc：排队与限速的位置

选定出口后，包进入该网卡的 **qdisc（排队规则）**。qdisc 是内核流量控制层，它决定包按什么顺序发、要不要限速、队列满的时候丢不丢。

默认的 qdisc 通常是 `mq` + `pfifo_fast`（多队列）或 `fq_codel`（部分发行版），队列长度上限和 `txqueuelen`（`ip link` 里的 `qlen 1000`）相关。

qdisc 是发包方向最重要的丢包点之一：**队列满时，新包会在 qdisc 这里被尾丢弃**。观察 qdisc 丢弃：

```bash
tc -s qdisc show dev eth0
```

其中的 `dropped` 就是队列丢弃累计值。

### 3.3 驱动 → TX ring → 网卡

qdisc 决定放行后，调用驱动的 `ndo_start_xmit`。驱动从 **TX ring buffer** 里取一个空闲描述符，把 skb 挂上去，通知网卡“有新数据可发”。网卡通过 DMA 从内存读走帧，变成物理信号发出去。

发送完成后，网卡通过“发送完成中断”（通常被聚合，避免每个包都中断一次）通知驱动，驱动回收对应的描述符，供下一个包使用。多队列网卡会把发送队列和 CPU 对应起来，这是下一篇 XPS 的基础。

TX ring 太小时，驱动可能频繁进入“没有可用描述符”的 `NETDEV_TX_BUSY` 状态，表现为发送队列暂停（`ip -s link` 或 `ethtool -S` 中的相关计数增长）。这和 RX ring 偏小导致收包丢弃，是同一类“队列容量”问题的两个方向。

这里顺带引出下一个概念 BQL（Byte Queue Limits）：它动态限制“驱动里还没有真正发出去的字节数”，在保证吞吐的同时降低缓冲延迟。BQL 属于发送侧的高级机制，下一篇讲 offload 与多队列时会再接触。现在只需要记住：**发送侧同样有排队和积压，积压过多会变成延迟或丢弃，而不仅限于接收侧。**

## 4. 四个关键概念辨析

| 概念 | 是什么 | 在哪里看 | 什么时候需要关注 |
|---|---|---|---|
| ring buffer | 驱动预分配的描述符环形队列，吸收突发 | `ethtool -g eth0` | 突发丢包、吞吐上不去时检查是否过小 |
| `netdev_budget` | 一轮收包 softirq 的处理预算（包数/时间） | `/proc/sys/net/core/netdev_budget*` | `time_squeeze` 增长时说明预算不够 |
| backlog | 每 CPU 的输入队列，跨 CPU 调度用 | `/proc/sys/net/core/netdev_max_backlog` | backlog 溢出时 `softnet_stat` 的 dropped 增长 |
| `ksoftirqd` | 每 CPU 内核线程，承接过重的软中断 | `ps -ef | grep ksoftirqd` | 某 CPU 软中断占比高、用户进程被饿死时 |

这四个概念组合起来，回答一个问题：**在高吞吐下，内核如何在不饿死用户进程的前提下，尽可能快地处理包；以及当它处理不过来时，包会在哪里被丢掉。**

## 5. 三层丢包观测地图

丢包发生的位置不同，证据也不同。把观测命令按层归类，是这篇最重要的产出。

### 5.1 硬件 / 网卡层：`ethtool -S`

```bash
ethtool -S eth0
```

重点看这些（名字随驱动变化）：

- `rx_crc_errors` / `rx_frame_errors` / `rx_length_errors`：物理层帧错误，通常是线缆、接口或电磁干扰。
- `rx_fifo_errors` / `rx_missed_errors`：网卡内部 FIFO/ring 溢出，帧到了但没地方放。

这层证据说明“**包在网卡这一关就没了**”。

### 5.2 设备统计层：`ip -s link`

```bash
ip -s link show eth0
```

典型输出：

```text
RX:  bytes  packets errors  dropped overrun mcast
     9876543210 12345678 0     123     0       0
TX:  bytes  packets errors  dropped carrier collsns
     8765432109 11111111 0     0       0       0
```

它给出 `net_device` 的通用统计：

- `errors`：各类收发错误。
- `dropped`：设备层丢弃。
- `overrun`：接收侧溢出，持续增长通常指向 ring 不够或驱动处理不过来。
- `carrier`（TX 侧）：发送时遇到链路丢失的次数。

它是通用视角，和 `ethtool -S` 有重叠但粒度不同。两者要一起看：`ip -s link` 是“内核通用对象”的账，`ethtool -S` 是“驱动/硬件”的账。

### 5.3 软中断 / backlog 层：`/proc/net/softnet_stat`

```bash
cat /proc/net/softnet_stat
```

每一行对应一个 CPU，前三个十六进制列最重要：

```text
0d3e1a2b 00000000 00000001 00000000 00000000 00000000 ...
```

- 第 1 列：该 CPU 处理过的包总数。
- 第 2 列 `dropped`：backlog 溢出导致的丢弃。**只要它增长，就要查 `netdev_max_backlog`、RPS 配置和 CPU 负载分布。**
- 第 3 列 `time_squeeze`：softirq 在预算内没处理完。它增长说明 `netdev_budget`/`netdev_budget_usecs` 偏小，或单 CPU 上软中断过重。

这两列是“网卡没跑满、驱动计数也没涨，但包就是丢了”的关键证据。

### 5.4 协议栈层：`/proc/net/snmp` 与 `/proc/net/netstat`

```bash
cat /proc/net/snmp
cat /proc/net/netstat
```

IP 部分看 `InDiscards`（入站被丢弃）、`InHdrErrors`（头错误）、`InNoRoutes`（无路由）；UDP 部分看 `InErrors`、`RcvbufErrors`、`SndbufErrors`；TCP 的更多细节在 `/proc/net/netstat`，如 `ListenDrops`、`ListenOverflows`（半连接/全连接队列相关，第五模块会展开）。

这层证据说明“**包进了协议栈，但在某条规则或队列里被丢掉了**”。

### 5.5 出方向：qdisc

```bash
tc -s qdisc show dev eth0
```

`dropped` 增长说明发送侧在排队层发生了尾丢弃，通常和 `txqueuelen`、限速、发送队列竞争有关。

把这五层拼成一张地图：

| 层 | 看哪里 | 关键计数 | 说明 |
|---|---|---|---|
| 硬件/PHY | `ethtool -S` | `rx_crc_errors`、`rx_frame_errors` | 物理层帧错误 |
| 网卡/ring | `ethtool -S` | `rx_fifo_errors`、`rx_missed_errors` | FIFO/ring 溢出 |
| 设备对象 | `ip -s link` | `rx_overruns`、`rx_dropped` | 通用设备统计 |
| 软中断/backlog | `/proc/net/softnet_stat` | 第 2 列 dropped、第 3 列 time_squeeze | backlog 溢出、预算耗尽 |
| 协议栈 | `/proc/net/snmp`、`/proc/net/netstat` | `InDiscards`、`InNoRoutes`、`ListenOverflows` | 协议层丢弃 |
| 发送排队 | `tc -s qdisc` | `dropped` | qdisc 尾丢弃 |

## 6. 为什么“网卡没跑满但丢包”

这是生产环境最典型的困惑之一：看吞吐，网卡远没到线速；看丢包，却持续在丢。结合上面的分层，原因通常在这几处：

- **单队列 + 单 CPU 打满**：所有包都压在一个 RX 队列上，对应的一个 CPU 软中断占满，NAPI 轮询来不及，backlog 溢出。网卡总带宽没用满，但“处理这些包的这一条路”已经堵死。
- **预算被耗尽**：`netdev_budget` 偏小，一轮 softirq 处理不完，包积压后被丢弃（`time_squeeze` 增长）。
- **backlog 上限太小**：突发流量瞬间超过 `netdev_max_backlog`，即使后面 CPU 有空闲，包也已经在队列入口被丢。
- **发送侧 qdisc 尾丢弃**：发送队列满，`txqueuelen` 或限速策略导致丢包，和接收能力无关。

判断这类问题，不要先调参数，而是先看 `/proc/net/softnet_stat` 的 `dropped`/`time_squeeze` 是否增长，再看单 CPU 使用率是否打满。只有把“丢在哪一层”钉死，调整才有方向。

### 6.1 一个判断实例

假设一台 16 核主机上，单队列网卡持续丢包，但 `ethtool -S` 和 `ip -s link` 都基本干净：

1. `cat /proc/net/softnet_stat`：发现 CPU 0 的第 2 列 `dropped` 在涨，其它 CPU 几乎不动。
2. `mpstat -P ALL` 或 `top`：发现 CPU 0 的 `si`（软中断）接近 100%，其余 CPU 空闲。
3. 结论：不是带宽不够，而是“所有包都压在了 CPU 0 的软中断上”，backlog 溢出导致丢弃。

这个场景的正确方向不是调大 `netdev_max_backlog` 了事，而是想办法把包分摊到多个 CPU——这正是下一篇 RSS/RPS 的主题。先定位到“软中断单点”，后面的调整才有意义。

### 6.2 从计数到行动

把上面这个判断实例抽象成一条可复用的路径：

1. 确认“确实在丢”：`ip -s link` 或应用层重传计数。
2. 逐层翻计数：`ethtool -S` → `ip -s link` → `softnet_stat` → `snmp`，找到第一个“持续增长”的丢弃计数。
3. 对照该层的机制找根因：例如 `softnet_stat` 的 dropped 增长，就去看是不是单 CPU 软中断打满、backlog 溢出。
4. 只对有证据的参数做小步调整，并观察是否回落、有没有新副作用。

这条路径把“盲目调 sysctl”变成“先有证据、再有动作”。很多 `netdev_budget`、`netdev_max_backlog` 被调大的案例，真正的根因其实是单队列绑死在了一个 CPU 上，应该从 RSS/中断亲和下手，而不是堆大队列容量。

## 7. 在 netns 实验室里验证软件路径

第一季的 netns/veth 环境可以验证其中的“软件部分”：

```bash
# 进入 ns1，向 ns2 打流量
sudo ip netns exec ns1 ping -f -c 100000 10.0.0.2

# 在另一个终端观察计数
sudo ip netns exec ns1 cat /proc/net/softnet_stat
sudo ip -n ns1 -s link show veth1
sudo ip netns exec ns1 tc -s qdisc show dev veth1
```

你能看到 `ip -s link` 的收发计数和 qdisc 的 dropped。

如果想观察丢包随流量实时变化，可以边打流量边用 `watch` 反复读计数：

```bash
sudo watch -n 1 'ip netns exec ns1 cat /proc/net/softnet_stat; ip -n ns1 -s link show veth1'
```

计数在流量期间增长、流量停止后不再增长，才说明它们和这次压测相关；否则可能是历史累计值，不能拿来下结论。这是所有计数器观测的基本纪律：**看增量，而不是看绝对值。**需要再次强调边界：**veth 没有真实 PHY、DMA 和硬件中断**，所以它绕过了“网卡 → DMA → ring → 中断”这一段；`softnet_stat`、qdisc 这些纯软件路径可以观察，但 `ethtool -S` 里物理层的 `rx_crc_errors`、`rx_fifo_errors` 这类证据，必须回到真实网卡上看。

## 8. 常见故障现象与根因对应

| 现象 | 最可能的根因 |
|---|---|
| `ethtool -S` 中 `rx_crc_errors` 增长 | 物理层：线缆、接口接触或电磁干扰 |
| `ethtool -S` 中 `rx_fifo_errors` 增长 | 网卡 FIFO/ring 溢出，ring 偏小或处理不及时 |
| `softnet_stat` 第 2 列 dropped 增长 | backlog 溢出：`netdev_max_backlog` 偏小或 RPS/单 CPU 拥堵 |
| `softnet_stat` 第 3 列 time_squeeze 增长 | softirq 预算耗尽：`netdev_budget*` 偏小或软中断过重 |
| `ip -s link` 的 `rx_overruns` 增长 | ring 不够或驱动处理速度跟不上 |
| `/proc/net/snmp` 的 `InDiscards` 增长 | 协议栈层面丢弃，需结合路由/规则进一步定位 |
| `tc -s qdisc` 的 dropped 增长 | 发送队列尾丢弃：`txqueuelen`、限速或发送竞争 |

## 9. 版本与发行版差异

- `netdev_budget` 默认值历史上是 300，`netdev_max_backlog` 默认 1000，不同内核版本可能有微调，调参前先看当前系统的实际值。
- 默认 qdisc 不同发行版不同：较老的 RHEL/CentOS 常用 `pfifo_fast`，新发行版（如 Fedora、Ubuntu 新版）倾向 `fq_codel`，这会影响发送侧的排队和延迟表现。
- `softnet_stat` 的列数随内核版本增加，但前三列（processed/dropped/time_squeeze）的含义长期稳定，作为跨版本观测基准最可靠。
- 多队列、RSS、NAPI 的具体实现依赖驱动，`virtio_net`、`mlx5`、`ixgbe` 的计数器和行为不完全一致，生产调优要先确认驱动和网卡型号。

最后补充一个和下一篇直接相关的观测点：`/proc/interrupts` 列出了每个网卡队列的中断号落在哪个 CPU 上，`/proc/irq/<irq>/smp_affinity` 则控制中断亲和。多队列网卡软中断是否分散，看这两个文件最直接。下一篇讲 RSS/RPS 时，它们就是“包为什么都压在 CPU 0”的第一手证据。

一句话生产结论：**丢包排障的本质是“按层找证据”**。先把 `ethtool -S`、`ip -s link`、`softnet_stat`、`snmp` 这四张表摊开对照，确定丢在哪一层，再谈调什么参数；顺序反了，调参就只是碰运气。

## 10. 你现在应该能回答

1. 收包时，一个包从网卡到进程依次经过哪些环节？发包呢？
2. ring buffer 解决什么问题？太小会导致什么现象、在哪能看到？
3. NAPI 相比“每包一中断”的模型，改变了什么？
4. `netdev_budget`、`netdev_max_backlog`、`ksoftirqd` 分别是什么、在哪里看？
5. 硬件层、驱动层、软中断层、协议栈层的丢包分别用哪条命令、看哪个计数器？
6. 为什么会出现“网卡没跑满但丢包”？你会先查什么？
7. 为什么 netns/veth 能验证 qdisc 和 softnet_stat，却验证不了真实的 DMA、中断和 PHY 错误？

如果这七个问题都能答上来，你已经能把“丢包”从一句笼统的抱怨，拆解成一个可以定位到具体环节的问题。

## 11. 下一篇预告

下一篇《RSS、RPS、RFS、XPS 与 offload》会接着今天这条路径往下走：多队列网卡的软中断为什么总是堆在第一个 CPU 上、RSS 和 RPS 分别如何把包分摊到多个 CPU、offload（GSO/TSO/GRO/LRO）如何让“看起来简单”的收发性能成倍提升，以及这些机制的副作用和关闭时机。

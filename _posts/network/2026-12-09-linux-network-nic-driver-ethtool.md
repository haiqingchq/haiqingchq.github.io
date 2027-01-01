---
categories: [network]
layout: single
title: "网卡、驱动与 ethtool：从设备到链路状态"
date: 2026-12-09 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 12
tags: [linux, networking, kernel]
---

> 前面十一篇主要在讲控制面：谁来描述、持久化并激活网络。从这一篇开始，我们下探到一张网卡本身。网卡不通，第一反应不该是抓包，而应该先确认：这张设备在内核里存在吗、驱动挂上了吗、链路起来了吗。`ip -d link` 和 `ethtool` 就是回答这三个问题的入口。

## 1. 一张网卡的三个身份

很多人把“网卡”当成一个整体，但在 Linux 里，它其实是三层对象叠在一起：

```text
PCI 设备         驱动          net_device
(硬件实体)   →   (软件绑定)  →   (内核网络对象)
 00:03.0         igb            eth0
   |              |               |
 物理总线地址    读写寄存器      队列、MTU、qdisc、
                 暴露 ethtool    地址、路由、状态
```

### 1.1 PCI 设备：硬件在总线上的位置

先确认硬件被识别：

```bash
lspci -nn | grep -i ethernet
```

典型输出：

```text
00:03.0 Ethernet controller [0200]: Intel Corporation 82540EM Gigabit Ethernet Controller [8086:100e]
```

`00:03.0` 是 PCI 总线地址（bus:device.function），`[8086:100e]` 是厂商号和设备号。这一步证明的是：**硬件在 PCI 总线上可见**，BIOS/内核枚举到了它。

再看详情：

```bash
lspci -v -s 00:03.0
```

关键两行是：

```text
Kernel driver in use: igb
Kernel modules: igb
```

这回答“驱动挂上没有”。如果只有 `Kernel modules` 而没有 `Kernel driver in use`，说明系统知道该加载哪个驱动，但驱动没有真正绑定到这张设备。

等价地，`lspci -k` 会把“设备 + 驱动”合并打印出来，比 `-v` 更直观。无论用哪个命令，要抓的就两行：`Kernel driver in use`（已绑定）和 `Kernel modules`（可用的候选模块）。

### 1.2 driver：把硬件变成内核对象

驱动绑定 PCI 设备后，会向内核注册一个 `net_device`。`net_device` 是内核里代表“一块网卡”的软件对象：它保存了名字、MTU、队列数、qdisc、硬件特性，以及一组操作函数（比如发送用的 `ndo_start_xmit`）。

从 sysfs 可以追这条链路：

```bash
readlink -f /sys/class/net/eth0/device
# 得到 PCI 设备路径，例如 /sys/devices/pci0000:00/0000:00:03.0

readlink -f /sys/class/net/eth0/device/driver
# 得到驱动目录，例如 /sys/bus/pci/drivers/igb
```

驱动绑定本质上由“PCI 设备号”和“驱动声明支持的设备号列表”匹配完成。驱动模块是否加载，可以单独确认：

```bash
lsmod | grep igb
modinfo igb
```

`lsmod` 证明模块已加载，`modinfo` 展示这个驱动支持哪些参数、哪些 PCI 设备号。驱动未加载是“`lspci` 有设备、`ip link` 没有接口”的常见原因之一。

驱动与设备的绑定还可以手动操作（危险操作，仅用于诊断）：向驱动目录写设备号可以解绑/绑定。但生产环境里更稳妥的做法是先用 `modprobe` 加载模块、用 `modinfo` 确认支持，而不是手动改绑定。多数情况下，“有设备没接口”都是模块没加载、黑名单屏蔽，或命名规则导致设备不叫 `eth0`。

### 1.3 网卡命名与 altname

内核最初按驱动探测顺序给网卡起名 `eth0`、`eth1`，这个顺序不稳定，多网卡机器上可能每次开机都变。于是有了 predictable network interface names：

- `eno1`：板载（onboard）网卡。
- `ens1`：按 PCI 插槽编号。
- `enp0s3`：按 PCI bus/device/function 编号。
- `enx52:54:00:12:34:56`：USB 等设备按 MAC 命名。

命名由 udev 在设备出现时确定，属于比地址配置更早的阶段。`altname` 是给同一设备再挂一个备用名：

```bash
ip link property add dev eth0 altname enp0s3
ip link property del dev eth0 altname enp0s3
```

`altname` 的意义是兼容：老脚本继续用 `eth0`，新工具用 `enp0s3`，两者指向同一个 `net_device`。排障时看到两个名字，不要误以为有两张网卡。

如果想让接口名回到老式的 `eth0` 风格，可以在内核命令行加 `net.ifnames=0`（同时可能需要 `biosdevname=0`），但除非有特殊的历史脚本依赖，一般不推荐这样做——predictable names 的价值恰恰在于“名字不再随插拔顺序漂移”。理解命名规则，比关掉它更重要。

## 2. `ip -d link show` 能看到什么

`ip link show eth0` 只给一行摘要，加 `-d`（details）才会把驱动注册的详细信息展开：

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:12:34:56 brd ff:ff:ff:ff:ff:ff promiscuity 0
    altname enp0s3
    numtxqueues 4 numrxqueues 4 gso_max_size 65536 gso_max_segs 65535 tso_max_size 65536 tso_max_segs 65535 gro_max_size 65536
```

逐段解释这一行：

- `<BROADCAST,MULTICAST,UP,LOWER_UP>`：一组 flag。`UP` 是管理员手动/由管理器设置的“管理状态”；`LOWER_UP` 表示“下层链路是通的”。两者都出现，设备才是真正可用。
- `mtu 1500`：当前最大传输单元。
- `qdisc mq`：多队列网卡使用 `mq` 这个“外壳 qdisc”，真正的排队发生在每个 TX 队列上。这说明这张网卡有多个队列。
- `state UP`：内核综合计算出的运行状态，和 `LOWER_UP` 联动。
- `qlen 1000`：默认队列长度（对应 `txqueuelen`），它限定了 qdisc 能积压多少包。
- `link/ether`：MAC 地址。
- `numtxqueues 4 numrxqueues 4`：这张网卡有 4 个发送队列、4 个接收队列。这是理解多队列、RSS 和中断亲和的基础。
- `gso_max_size`、`tso_max_size`、`gro_max_size` 等：各种 offload 允许的段大小上限，后面的 offload 专题会展开。

一句话：`ip -d link show` 回答的是“**这个内核对象被驱动配置成了什么样**”，它是观测 `net_device` 的入口。

### 2.1 两个容易被忽略的字段

`ip -d link show` 里还有两个排障时很有用的字段：

- `promiscuity`：接口是否处于混杂模式。Bridge 成员、抓包工具都会把它置为 1。看到值不为 0 时，要先确认是哪个组件打开的，而不是惊讶“网卡怎么在偷听”。
- `state`：`UP` / `DOWN` / `UNKNOWN`，是管理状态和载体状态综合后的运行状态。监控告警通常读的就是它。

另外，`ip -d link show` 显示的 `qdisc` 是当前挂载的排队规则。单队列网卡常见 `pfifo_fast`，多队列网卡常见 `mq`；如果看到 `noqueue`，说明这个设备没有排队层，直接交给驱动，这在 loopback 和部分虚拟设备上很正常。

## 3. `ethtool` 的几个入口分别回答什么

`ethtool` 不是配置工具的全部，它的核心定位是“**问驱动和硬件**”。`ip` 问的是内核通用对象，`ethtool` 问的是驱动私有信息。下面这些子命令，每一类回答一类问题。

### 3.1 `ethtool eth0`：链路协商与当前状态

它回答：这张网卡支持哪些速率/双工、当前协商成了什么、链路通不通。这是判断“网线/链路层是否健康”的第一条命令。

### 3.2 `ethtool -i eth0`：驱动和固件是谁

它回答：这张设备由哪个驱动驱动、固件版本、对应的 PCI 地址。用于“驱动对得上吗、固件是不是太旧”的判断。

### 3.3 `ethtool -S eth0`：驱动层的累计计数器

它回答：从驱动视角看，收发了多少包、字节，以及各类错误和丢弃累计了多少。计数器名字由驱动决定，不同网卡可能不同。它是下一篇“丢包发生在哪一层”的硬件/驱动侧证据。

### 3.4 `ethtool -g eth0`：ring buffer 大小

它回答：RX/TX ring 当前多大、硬件允许最大多大。ring 是吸收突发流量的缓冲，太小会导致突发丢包，下一篇会详细展开。

### 3.5 `ethtool -l eth0`：队列数量

它回答：这张网卡支持多少个收发队列、当前启用了几个。队列数量直接决定软中断和 RSS 能分散到几个 CPU。对于多核主机上的单队列网卡，“软中断挤在一个 CPU 上”往往就是瓶颈。

验证这一点时，把 `ethtool -l` 和 `/proc/interrupts` 对照看：队列数告诉你“理论上能分几路”，中断分布告诉你“实际分到了哪几个 CPU”。如果 `ethtool -l` 显示多队列、但 `/proc/interrupts` 里所有中断都落在同一个 CPU，那瓶颈就不是网卡能力，而是中断亲和没有配置。这一组对照是后面 RSS/RPS 专题的入口，这里先建立“队列数不等于 CPU 分散度”的直觉。

### 3.6 `ethtool -k eth0`：offload 能力

它回答：GSO、TSO、GRO、LRO、checksum offload 等分别开没开。这些特性影响性能和抓包看到的包长相，后面的专题展开。

### 3.7 其他常用子命令

- `ethtool -a eth0`：流控（pause）能力与状态，拥塞时是否用 PAUSE 帧让对端停一停。
- `ethtool -p eth0`：让网卡指示灯闪烁，用于在机柜里把 `eth0` 和物理口对上号。

每个子命令都对应一个明确问题，排障时按问题选命令，而不是把 `ethtool` 当成一个需要背全的“命令集”。

### 3.8 三个诊断型子命令

还有几个偏诊断的子命令，证明的是“硬件/驱动自我检测”的能力：

- `ethtool -t eth0`：运行驱动内置的自检（online/offline 两种）。它直接让驱动对硬件做一次检查，结果能辅助判断硬件是否有故障。
- `ethtool -d eth0`：dump 驱动寄存器，通常需要驱动支持，用于深度分析硬件状态。
- `ethtool -c eth0`：查看中断合并（interrupt coalescing）参数，决定“攒多少个包、等多久再中断一次”。它和下一篇的 NAPI/软中断、以及性能/延迟权衡直接相关。

这三个命令平时用得不多，但它们的存在说明了一件事：`ethtool` 的能力边界由驱动决定，同样的命令在不同网卡上支持的深度不同。看到 `Operation not supported`，不是命令写错了，而是这张网卡/驱动不提供该能力。

## 4. 一次真实输出，逐行解释

下面是一块千兆网卡典型的 `ethtool eth0` 输出：

```text
Settings for eth0:
        Supported ports: [ TP ]
        Supported link modes:   10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Supports auto-negotiation: Yes
        Advertised link modes:  10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Advertised auto-negotiation: Yes
        Speed: 1000Mb/s
        Duplex: Full
        Auto-negotiation: on
        Port: Twisted Pair
        PHYAD: 1
        Transceiver: internal
        MDI-X: on (auto)
        Link detected: yes
```

逐行理解：

- `Supported link modes`：网卡**能力上限**。这里说明硬件最高支持 1000baseT/Full。
- `Advertised link modes`：本地**宣告给对方**的能力集合。协商时，双方各自宣告、取交集。
- `Speed: 1000Mb/s`、`Duplex: Full`：**当前实际协商结果**，这才是真正生效的速率和双工。如果这里出现 `Half`，要立刻警惕：半双工意味着同一时刻只能单向传输，吞吐会断崖式下降，而且常伴随冲突和重传。现代千兆网卡基本都是全双工，出现 `Half` 几乎总是协商失败或对端配置错误导致的降级。
- `Auto-negotiation: on`：是否开启自动协商。如果对端是强制固定速率的老设备，自动协商可能失败或落到半双工，这是“速率不对”的常见来源。
- `Link detected: yes`：PHY 层检测到了链路。它等价于“网线插着、链路建立”，但**不等于**上层能通信。

再看 `ethtool -i eth0`：

```text
driver: virtio_net
version: 1.0.0
firmware-version:
expansion-rom-version:
bus-info: 0000:00:03.0
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: no
```

这里最有用的是：

- `driver`：这张网卡用的是 `virtio_net`，说明它是一块虚拟化网卡，不是物理网卡。这直接决定了它的能力和限制。
- `bus-info`：PCI 地址，和 `lspci` 对应。
- `supports-statistics: yes`：说明 `ethtool -S` 有计数器可用。

把 `ip -d link`、`ethtool eth0`、`ethtool -i` 三份输出合起来，你就同时拿到了 `net_device`、PHY/链路、驱动身份三个层面的信息。

## 5. carrier、`LOWER_UP`、speed、duplex、queues、MTU 之间的关系

这几个概念常被混在一起，它们是不同层面的信号。

### 5.1 carrier 与 `LOWER_UP`

- **管理状态（admin state）**：你或管理器执行 `ip link set eth0 up` 后，出现 `UP` flag。它只代表“我要求它工作”。
- **载体状态（carrier）**：PHY 检测到链路建立（网线连通、协商完成）。读 `/sys/class/net/eth0/carrier`，`1` 表示有链路。
- **`LOWER_UP`**：carrier 存在时，内核把这个 flag 加到设备上；carrier 消失，flag 随之消失。

所以拔掉网线的瞬间，`UP` 还在，但 `LOWER_UP` 和 `state UP` 会消失，`ip link` 会显示 `NO-CARRIER`：

```text
2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN ...
```

这就是为什么不能只看 `UP`：**`UP` 是你的意图，`LOWER_UP` 才是物理现实。**

还有一个更细的状态：`/sys/class/net/eth0/operstate`，取值 `up` / `down` / `unknown`。它把“管理状态 + 载体状态”综合成一个运行状态，是很多监控系统读的字段。

### 5.2 speed、duplex、queues、MTU

- `speed` / `duplex` 是链路层协商结果，来自 PHY/驱动，用 `ethtool eth0` 看。
- `queues`（`numtxqueues`/`numrxqueues`）是驱动分配的收发队列数量，用 `ip -d link` 或 `ethtool -l` 看。队列数决定软中断和 RSS 能分散到几个 CPU。
- `MTU` 是三层帧的数据段上限，链路层能力之外还有对端、交换机是否支持的限制。改大 MTU（jumbo frame，如 9000）能降低包数和协议栈开销，但要求整条路径都支持，否则会引发静默丢弃或分片。

它们分别回答“跑多快”“几条路”“一个包能多大”，不能互相替代。

### 5.3 为什么 MTU 改大要慎重

把 MTU 从 1500 调到 9000（jumbo frame），能让同样数据量用更少的包完成，降低协议栈和中断开销。但前提是**整条二层路径都支持**：对端网卡、中间交换机、网关都要支持 9000 的 MTU。只要路径中有一跳不支持，大帧要么被丢弃（很多交换机直接丢），要么触发分片，反而变慢甚至断连。

验证大 MTU 是否端到端可用，不能只看本机 `ip link`，还要用带 DF 位的大包 ping 测试：

```bash
ping -M do -s 8972 <对端IP>
```

`-M do` 表示“不允许分片”。能通，说明这条路径支持大帧；超时或报错，就说明中间有设备不支持，需要逐段排查。

## 6. 一个从硬件到链路的分层验证

把前面的命令串成一次完整验证，顺序是“先硬件、再驱动、再内核对象、最后链路与端到端”：

```text
1. lspci -nn | grep -i ethernet      # 硬件在不在总线上
2. lspci -v -s 00:03.0               # 驱动绑没绑定
3. ip -d link show eth0              # net_device 长什么样
4. ethtool eth0                      # 链路协商结果、通不通
5. ping -c 3 <网关>                  # 三层是否真的可达
```

这五步任何一步不满足，问题就被锁定在“上一步到这一步之间”。例如：第 2 步没有 `Kernel driver in use`，就不必急着抓包，问题在驱动；第 4 步 `Link detected: no`，问题在物理链路，而不是 IP 配置；第 5 步 ping 不通而前四步都正常，才轮到上层路由、防火墙和 ARP 出场。

### 6.1 一个端到端的排查示例

假设一张网卡 `ping` 网关不通。把五步命令跑一遍，并假设输出如下：

1. `lspci -nn | grep -i ethernet`：能列出 `00:03.0 ... [8086:100e]`，硬件在。
2. `lspci -v -s 00:03.0`：`Kernel driver in use: igb`，驱动在。
3. `ip -d link show eth0`：flag 里只有 `<BROADCAST,MULTICAST,UP>`，没有 `LOWER_UP`，且 `state DOWN`。
4. `ethtool eth0`：`Link detected: no`。
5. `ping` 自然不通。

到第 4 步已经可以下结论：问题在物理链路，而不是 IP、路由或防火墙。继续往下查 `ethtool -S` 的 `rx_crc_errors`，或在交换机侧确认端口状态即可。反过来，如果第 3 步 `LOWER_UP` 存在、第 4 步 `Link detected: yes`，而第 5 步不通，那才轮到路由、ARP、防火墙这些上层环节。这个“逐层淘汰”的过程，就是前面控制面文章说的“先确定是哪一层”在网卡层的具体落地。

## 7. 在实验室里验证 `net_device` 观测

结合第一季的 netns/veth 实验室，可以在软件层做验证。

在实验室里任取一个 namespace：

```bash
sudo ip -n ns1 -d link show veth1
```

你能看到 `numtxqueues`、`numrxqueues`、`gso_max_size` 等字段，以及 `qdisc` 类型。这证明 `ip -d link` 观察的是内核对象，不依赖具体硬件。

但要注意边界：**veth 没有真实 PHY、DMA 和硬件中断**，所以 `ethtool` 的信息会明显缩水。`ethtool -i veth1` 可能只给出 `driver: veth`，`ethtool -S veth1` 通常也没有物理网卡那么丰富的计数器。这恰好印证了第一篇实验室文章里的边界：软路径可以在 netns 里观察，硬件特性必须回到真实网卡。

在真实主机上观察 carrier：

```bash
watch -n 1 'cat /sys/class/net/eth0/carrier; ip -br link show eth0'
```

拔插网线（或让远端交换机端口 down），链路断开时 `carrier` 变 0、`LOWER_UP` 消失、`state DOWN`；恢复后三者一起回来。这个实验把“管理状态”和“载体状态”的区别变成看得见的现场。

## 8. 常见故障现象与根因对应

| 现象 | 最可能的根因 |
|---|---|
| `lspci` 看不到设备 | 硬件没插好、BIOS 屏蔽，或内核枚举前就出了问题 |
| `lspci` 有设备，但 `ip link` 没有 `eth0` | 驱动未加载 / 未绑定，或命名不是 `eth0` |
| `ip link` 只有 `UP`，没有 `LOWER_UP` | 网线未接、对端 down、协商失败 |
| `ethtool eth0` 显示 `Speed: 100Mb/s` 而预期千兆 | 协商降速：线缆类别不足、对端限制或自动协商问题 |
| `ethtool -S` 里 `rx_crc_errors` 持续增长 | 物理层错误，常见于线缆、接口接触或电磁干扰 |
| `ip -d link` 显示 `numrxqueues 1` 而预期多队列 | 驱动未配置多队列，或网卡/驱动本身不支持 |
| `mtu` 改大后大包不通 | 路径中某个设备/交换机不支持大 MTU，需要逐段确认 |
| `ethtool -i` 显示 `driver: virtio_net` | 这是虚拟化网卡，能力受宿主/云平台限制，不能用物理网卡标准硬套 |

## 9. 版本与发行版差异

- `altname` 需要较新的 iproute2（5.4+）支持，老发行版上可能没有该字段。
- predictable names 由 udev 实现，systemd 版本决定命名规则；用户自定义命名通常通过 `.link` 文件（由 udev 处理，不是 networkd）完成。
- `ethtool` 的 `-S` 计数器名字没有统一标准，`e1000e`、`igb`、`mlx5`、`virtio_net` 各不相同，排障时要先“按驱动读手册”，不能照搬网上的计数器名。
- 云环境常见 `virtio_net`，它没有物理 PHY，`ethtool` 里 speed/duplex 可能显示为 unknown 或由后端直通决定；此时链路状态应结合 `carrier` 和云平台侧信息判断。
- `ethtool -l`、`-g`、`-k` 的可用性依赖驱动实现，不支持时驱动会明确报 `Operation not supported`，这本身也是一种“这张网卡/驱动不具备该能力”的信号。

一句话生产结论：**网卡排障从底层往上层走，先证明硬件在、驱动在、链路通，再去看地址、路由和抓包。** 绝大多数“网络不通”，在 `lspci → ip link → ethtool` 这三步里就能定层。

## 10. 你现在应该能回答

1. 一张网卡在内核里可以拆成哪三个层次？PCI 设备、驱动、`net_device` 分别是什么？
2. `lspci` 看到设备，但 `ip link` 看不到接口，可能是什么原因？
3. `ip -d link show` 里的 `mtu`、`qdisc mq`、`numtxqueues`、`LOWER_UP` 分别说明什么？
4. `ethtool eth0`、`ethtool -i eth0`、`ethtool -S eth0`、`ethtool -g`、`ethtool -l` 分别回答哪类问题？
5. `UP` 和 `LOWER_UP` 有什么区别？为什么“链路通了”不等于“网线插着”？
6. `Supported link modes` 和 `Speed` 有什么区别？
7. 为什么 veth 能用来验证 `net_device` 观测，却替代不了真实网卡的中断、RSS 和 PHY 实验？

## 11. 下一篇预告

下一篇《Linux 收包与发包全链路：ring、NAPI、softirq、backlog》开始回答最后一个问题：“一个包到底是怎么进出的”——进入内核收包与发包的完整路径，包括 ring buffer、NAPI、softirq 和 backlog。

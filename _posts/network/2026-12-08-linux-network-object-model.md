---
categories: [network]
layout: single
title: "Linux 网络对象模型：link、address、route、rule、neigh"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 3
tags: [linux, networking, kernel]
---

> 很多人会执行 `ip addr` 和 `ip route`，但说不清它们查的是两个不同层次的对象。这篇把 Linux 网络最常用的五类对象拆开：link、address、route、rule、neigh。理解了它们，再看 `ip` 命令就不再是背语法，而是在查对象。

## 1. Linux 网络是一组对象，不是一张大表

Linux 网络配置不是一个平面配置文件，而是由多个相互关联的对象组成。

最常用的五类：

| 对象 | `ip` 命令 | 回答的问题 |
|---|---|---|
| link | `ip link` | 有哪些网络设备？设备是否 up？ |
| address | `ip address` | 设备上绑定了哪些 IP？ |
| route | `ip route` | 包应该从哪个设备、哪个下一跳出去？ |
| rule | `ip rule` | 查哪张路由表？ |
| neigh | `ip neigh` | 下一跳 IP 对应哪个 MAC？ |

五类对象之间有一条调用链：

```text
link：提供设备
  ↓
address：给设备绑定 IP
  ↓
route：根据目的地址选择设备和下一跳
  ↓
rule：决定先查哪张路由表
  ↓
neigh：把下一跳 IP 解析成二层地址
```

## 2. link：网络设备本身

`link` 是底层对象。它表示一个网络设备，可以是物理网卡、Bond、Bridge、veth、VLAN 设备、dummy 设备等。

查看设备：

```bash
ip link show
```

重点看两件事：

1. 设备是否存在。
2. 设备是否 `UP`。

例如：

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
```

- `UP`：管理状态，说明我们把它启用了。
- `LOWER_UP`：链路状态，说明物理层或对端已经接通。

两者不同：设备可以 `UP`，但链路仍然是 `DOWN`。这也是“网卡 up 了，但网络不通”的常见原因之一。

查看详细能力和状态：

```bash
ip -d link show eth0
```

`-d` 会显示设备类型、VLAN 参数、Bridge/Bond 信息等。

## 3. address：设备上绑定的 IP

`address` 依附于 `link`。一个设备可以有多个地址，一个地址只能属于一个设备。

查看地址：

```bash
ip address show
```

典型输出：

```text
inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0
inet6 fe80::.../64 scope link eth0
```

字段含义：

- `inet`：IPv4 地址。
- `inet6`：IPv6 地址。
- `/24`：前缀长度。
- `scope`：地址作用范围，常见 `host`、`link`、`global`。
- 设备名：地址绑定在哪个 link 上。

地址的作用是告诉内核：**“这个 IP 属于这台主机，并且属于这个设备所在的链路。”** 只有存在合适的地址，主机才知道自己应该参与哪个网段。

## 4. route：决定包从哪出去

路由表是转发决策的核心。它回答：

> 目标地址是 `X` 时，应该从哪个设备出去，下一跳是谁？

查看主路由表：

```bash
ip route show
```

常见条目：

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

解读：

- 第一行：默认路由。没有更精确匹配时，都走 `192.168.1.1`。
- 第二行：直连路由。访问 `192.168.1.0/24` 直接走 `eth0`，不需要下一跳。

真正决定结果的是“最长前缀匹配”，而不是表格顺序。后面路由专题会展开。

可以用 `ip route get` 直接问内核一次决策：

```bash
ip route get 8.8.8.8
```

它会输出具体走哪张网卡、下一跳和源地址。这是排障时最常用、也最容易被忽略的命令。

## 5. rule：决定查哪张路由表

Linux 默认查 `main` 路由表，但实际上系统里有多张表：

```bash
ip route show table all
```

常见表：

- `local`
- `main`
- `default`

`ip rule` 决定哪些包查哪张表：

```bash
ip rule show
```

典型规则：

```text
0: from all lookup local
32766: from all lookup main
32767: from all lookup default
```

含义是：

1. 先查 `local` 表，处理本机地址和广播。
2. 再查 `main` 表。
3. 最后查 `default` 表。

策略路由的本质就是往 `ip rule` 里加更多规则。例如“来自某个源地址的包走另一张表”。

## 6. neigh：把下一跳 IP 解析成 MAC

路由只给出 IP 下一跳。在以太网链路上，实际发包还需要目的 MAC 地址。邻居表保存的就是这个映射。

查看邻居表：

```bash
ip neigh show
```

典型输出：

```text
192.168.1.1 dev eth0 lladdr 00:11:22:33:44:55 REACHABLE
```

状态包括：

- `REACHABLE`：最近确认可达。
- `STALE`：一段时间没验证，但仍可使用。
- `DELAY`、`PROBE`：正在重新验证。
- `FAILED`：解析失败。
- `INCOMPLETE`：正在发起解析请求。

排障时如果看到大量 `FAILED` 或 `INCOMPLETE`，说明二层解析有问题。

## 7. 五类对象如何配合完成一次发包

以访问 `8.8.8.8` 为例：

1. **rule**：没有特殊规则，查 `main` 表。
2. **route**：匹配默认路由，决定走 `eth0`，下一跳 `192.168.1.1`。
3. **address**：根据出口设备和路由选择源地址，例如 `192.168.1.100`。
4. **neigh**：查 `192.168.1.1` 的 MAC 地址。
5. **link**：通过 `eth0` 把二层帧发出去。

这五步对应五个命令：

```bash
ip rule show
ip route get 8.8.8.8
ip -4 addr show dev eth0
ip neigh show 192.168.1.1
ip link show eth0
```

把它们连起来，就是一次完整的路由决策。

## 8. 一个最小实验

在上一篇搭好的 netns 环境里执行：

```bash
sudo ip netns exec ns1 ip route get 10.0.0.2
```

输出会明确给出：

- 出口设备是 `veth1`
- 源地址是 `10.0.0.1`
- 因为同网段，所以没有 `via`

再执行：

```bash
sudo ip -n ns1 neigh show
```

可以看到 `10.0.0.2` 的邻居条目。

这组实验证明：`route` 是决策，`neigh` 是解析，二者不是一回事。

## 9. 你现在应该能回答

1. `link` 和 `address` 的区别是什么？
2. `route` 和 `rule` 分别解决什么问题？
3. `ip route get` 为什么比直接看 `ip route` 更有排障价值？
4. `ip neigh` 的 `REACHABLE`、`STALE`、`FAILED` 分别代表什么？
5. 一次发包需要哪五类对象依次协作？

下一篇回到控制面，讲清楚“谁在管理 Linux 网络”：NetworkManager、systemd-networkd、ifupdown 和 Netplan。

---
categories: [network]
layout: single
title: "用 netns 和 veth 搭建 Linux 网络实验室"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 2
tags: [linux, networking, kernel]
---

> 上一篇建立了一张总图。这一篇不再空谈，而是动手搭一个可以反复折腾的 Linux 网络实验室。后续所有关于路由、VLAN、Bridge、Bond、Netfilter 的实验，都会优先在这套环境里完成。

> 实验需要 root 或 `CAP_NET_ADMIN` 权限，并会创建和删除网络设备。建议在虚拟机或开发机上执行，不要直接在生产主机上搭这套拓扑。

## 1. 为什么需要 network namespace 和 veth

学习 Linux 网络最头疼的是“没有环境”。直接在生产主机上改 IP、路由和防火墙很危险，一台机器通常又不够模拟多台主机之间的通信。

Linux 自带两个能力可以解决这个问题：

- **network namespace**：隔离出一套独立的网络栈。每个 namespace 有自己的网卡、路由表、邻居表和防火墙规则。
- **veth pair**：一对虚拟以太网设备，相当于一根虚拟网线。数据从一端进，另一端出。

把 namespace 看成“一台虚拟主机”，把 veth 看成“网线”，就能在一台物理机上搭出小型网络拓扑。

## 2. 认识核心对象

### 2.1 network namespace

每个 network namespace 拥有：

- 独立的 network device 列表
- 独立的 IP 地址和路由表
- 独立的邻居表
- 独立的 Netfilter 规则
- 独立的 Socket 视图

使用 `ip netns` 管理：

```bash
ip netns add ns1
ip netns list
ip netns exec ns1 bash
```

`ip netns exec ns1 bash` 会进入 `ns1` 的视角。此时执行 `ip addr`，看到的是 `ns1` 内部的网络栈，而不是宿主机的。

### 2.2 veth pair

veth 设备总是成对出现：

```text
veth-a <----------> veth-b
```

从 `veth-a` 发出的包，会从 `veth-b` 收到；反向同理。

它本质上不是“网卡”，而是“虚拟网线”。因此通常把一端放进某个 namespace，另一端留在宿主机或另一个 namespace。

## 3. 搭建两个“主机”直连实验

下面搭建最小拓扑：

```text
ns1 <--- veth1 <==> veth2 ---> ns2
```

### 3.1 创建 namespace

```bash
sudo ip netns add ns1
sudo ip netns add ns2
```

### 3.2 创建 veth pair

```bash
sudo ip link add veth1 type veth peer name veth2
```

执行后，宿主机上会出现 `veth1` 和 `veth2` 两个设备。

### 3.3 把两端放进不同的 namespace

```bash
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2
```

现在宿主机上已经看不到 `veth1`、`veth2`，因为它们分别属于 `ns1` 和 `ns2`。

### 3.4 配置地址并启动

```bash
sudo ip -n ns1 addr add 10.0.0.1/24 dev veth1
sudo ip -n ns2 addr add 10.0.0.2/24 dev veth2

sudo ip -n ns1 link set veth1 up
sudo ip -n ns2 link set veth2 up
```

注意：地址和 `up` 都必须针对设备所在 namespace 执行。

### 3.5 验证连通

```bash
sudo ip netns exec ns1 ping -c 3 10.0.0.2
```

能 ping 通，说明：

- 两个 namespace 都存在
- veth pair 数据路径正常
- 两个地址在同网段，直连路由已经生效

### 3.6 查看两边的视角

```bash
sudo ip -n ns1 addr show
sudo ip -n ns2 route show
```

你会看到两边各自独立的路由表和地址，这正是 network namespace 的意义。

## 4. 搭建一个“路由器”实验

两个直连主机还不够。要理解路由和转发，需要一个三节点拓扑：

```text
ns1(10.0.1.1/24) --- r1 --- ns2(10.0.2.2/24)
```

其中 `r1` 是中间路由器。

### 4.1 创建路由器 namespace

```bash
sudo ip netns add r1
```

### 4.2 建两条 veth 线路

```bash
sudo ip link add veth-a type veth peer name veth-a-r
sudo ip link add veth-b type veth peer name veth-b-r

sudo ip link set veth-a netns ns1
sudo ip link set veth-b netns ns2
sudo ip link set veth-a-r netns r1
sudo ip link set veth-b-r netns r1
```

### 4.3 配置地址

```bash
sudo ip -n ns1 addr add 10.0.1.1/24 dev veth-a
sudo ip -n r1  addr add 10.0.1.254/24 dev veth-a-r
sudo ip -n r1  addr add 10.0.2.254/24 dev veth-b-r
sudo ip -n ns2 addr add 10.0.2.2/24 dev veth-b

sudo ip -n ns1 link set veth-a up
sudo ip -n r1  link set veth-a-r up
sudo ip -n r1  link set veth-b-r up
sudo ip -n ns2 link set veth-b up
```

### 4.4 开启转发

```bash
sudo ip netns exec r1 sysctl -w net.ipv4.ip_forward=1
```

### 4.5 配置两端路由

```bash
sudo ip -n ns1 route add 10.0.2.0/24 via 10.0.1.254
sudo ip -n ns2 route add 10.0.1.0/24 via 10.0.2.254
```

### 4.6 验证跨网段通信

```bash
sudo ip netns exec ns1 ping -c 3 10.0.2.2
```

ping 通后，你已经完成了一次真实的 Linux 三层转发实验。此时可以在 `r1` 中抓包：

```bash
sudo ip netns exec r1 tcpdump -ni veth-a-r icmp
```

这个实验后续可以反复用来验证：

- 为什么没有默认路由就不通
- 为什么 `ip_forward` 关闭后转发失效
- NAT 前后源地址如何变化
- 策略路由和 VRF 如何改变路径

## 5. 清理实验环境

实验结束后清理干净：

```bash
sudo ip -n ns1 link del veth-a
sudo ip -n ns2 link del veth-b
sudo ip netns del ns1
sudo ip netns del ns2
sudo ip netns del r1
```

veth 一端被删除后，另一端会一起消失，所以不需要逐条删除。namespace 删除后，内部剩余设备也会被清理。

## 6. 一个可以直接复用的小脚本

把常用拓扑保存成脚本，能显著提高后续实验效率：

```bash
#!/usr/bin/env bash
set -euo pipefail

cleanup() {
  ip netns del ns1 2>/dev/null || true
  ip netns del ns2 2>/dev/null || true
}

cleanup

ip netns add ns1
ip netns add ns2

ip link add veth1 type veth peer name veth2
ip link set veth1 netns ns1
ip link set veth2 netns ns2

ip -n ns1 addr add 10.0.0.1/24 dev veth1
ip -n ns2 addr add 10.0.0.2/24 dev veth2
ip -n ns1 link set veth1 up
ip -n ns2 link set veth2 up

ip netns exec ns1 ping -c 3 10.0.0.2
```

使用前给脚本加执行权限，运行后自动搭建并验证一条直连链路。

## 7. 实验室使用边界

这套环境非常强，但不是万能的：

| 场景 | netns + veth 是否足够 |
|---|---|
| 路由、策略路由、VRF | 足够 |
| Netfilter、NAT、conntrack | 足够 |
| tc、qdisc、netem | 足够 |
| Bridge、VLAN、VXLAN | 基本足够 |
| Bond 基本模式和成员切换 | 可以模拟，但结果不等同真实网卡 |
| LACP 与交换机协同 | 不够，需要真实交换机或专用实验室 |
| 硬件 offload、RSS、中断分布 | 不够，需要真实网卡和驱动 |

实验室的目标是理解软件路径和配置语义，不是替代真实硬件验证。

## 8. 你现在应该能回答

1. network namespace 为什么可以模拟一台独立主机？
2. veth pair 为什么可以看作一根虚拟网线？
3. 为什么 `ip -n ns1 addr` 和 `ip netns exec ns1 ip addr` 看到的是同一套东西？
4. 两个 namespace 直连 ping 通，说明哪些条件已经具备？
5. 跨 namespace 通信为什么必须配置路由和开启转发？

下一篇开始进入 Linux 网络对象模型：`link`、`address`、`route`、`rule`、`neigh` 到底各自负责什么。

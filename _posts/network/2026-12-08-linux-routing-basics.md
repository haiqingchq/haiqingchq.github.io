---
categories: [network]
layout: single
title: "Linux 路由基础：默认路由、最长前缀与 metric"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 6
tags: [linux, networking, kernel]
---

> 一个包从主机出去，到底走哪张网卡、哪个下一跳？答案不在配置文件的先后顺序里，而在路由表的最长前缀匹配里。这篇讲清楚 Linux 路由的三块核心：直连路由、默认路由和 metric。

## 1. 路由表回答什么问题

路由表回答：

> 对于目的地址 `D`，我应该从哪个设备出去？下一跳是谁？

查看主路由表：

```bash
ip route show
```

典型输出：

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

第二条是配置地址时内核自动生成的直连路由，它意味着：访问 `192.168.1.0/24` 时，直接通过 `eth0` 二层到达，不需要经过路由器。

## 2. 直连路由

当一个地址配置到设备上时，内核会自动添加一条直连路由：

```text
192.168.1.0/24 dev eth0
```

它包含的信息：

- 网段 `192.168.1.0/24`
- 出口设备 `eth0`
- 不需要下一跳

直连路由决定了“本网段”范围。目标地址在直连网段内时，主机会直接发起 ARP/NDP 解析对端地址，而不是找网关。

如果直连路由缺失，或者前缀配置错误，同网段通信就会失败。

## 3. 默认路由

默认路由是匹配范围最宽的“兜底”路由：

```text
default via 192.168.1.1 dev eth0
```

它的含义是：

> 没有更精确的路由能匹配时，走 `192.168.1.1`。

配置默认路由：

```bash
ip route add default via 192.168.1.1 dev eth0
```

删除：

```bash
ip route del default
```

排障时注意：默认路由存在，不代表网络可用。它只提供下一跳，下一跳还需要 ARP 可达、链路正常、防火墙放行。

## 4. 最长前缀匹配：不是从上往下匹配

路由表不是“从第一行开始逐条匹配”，而是“所有条目参与比较，前缀最长的获胜”。

例如：

```text
10.0.0.0/8   via 10.0.0.1   dev eth0
10.0.1.0/24  via 10.0.1.1   dev eth1
default      via 192.168.1.1 dev eth2
```

访问 `10.0.1.5`：

- `/24` 匹配 24 位。
- `/8` 只匹配 8 位。
- 因此选择 `10.0.1.0/24`。

所以，路由条目的书写顺序并不重要，前缀长度才重要。

## 5. metric：多个路径如何选

当多条路由都能匹配同一个目的地，且前缀长度相同时，metric 参与选择。

metric 通常表示“优先级”，数值越小越优先。对于同样目的的默认路由：

```text
default via 10.0.0.1 dev eth0 metric 100
default via 10.0.0.2 dev eth1 metric 200
```

访问外网时优先走 `eth0`。

查看带 metric 的路由：

```bash
ip route show
```

不同系统对 metric 的解释可能略有差异，但核心都是“多条等价或近似路径时，选开销更低的”。

## 6. `ip route get`：直接问内核

`ip route show` 只是展示表，`ip route get` 才是模拟一次真实决策：

```bash
ip route get 8.8.8.8
```

输出类似：

```text
8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.100 uid 0
```

它明确告诉你：

- 下一跳：`192.168.1.1`
- 出口设备：`eth0`
- 源地址：`192.168.1.100`

排障原则：

> 当你不确定包会怎么走时，先执行 `ip route get`，不要凭感觉猜。

## 7. 路由常见问题

| 现象 | 可能原因 |
|---|---|
| 同网段不通 | 直连路由缺失、前缀错误、设备 down、邻居解析失败 |
| 外网不通但本网段正常 | 默认路由缺失、网关不可达、出口链路异常 |
| 多网卡回包异常 | 源地址选择或策略路由问题 |
| 两个默认路由 | metric 未设置，路径选择不符合预期 |
| 路由在但 ping 不通 | 网关 ARP 失败、防火墙拦截、转发未开启 |

## 8. 在 netns 环境里做实验

用前面搭好的三节点路由实验，查看中间路由器的路由表：

```bash
sudo ip -n r1 route show
```

关闭转发：

```bash
sudo ip netns exec r1 sysctl -w net.ipv4.ip_forward=0
```

再让 `ns1` ping `ns2`，观察跨网段请求如何失败。重新开启转发后恢复。

再用 `ip route get` 分别验证：

```bash
sudo ip netns exec r1 ip route get 10.0.2.2
sudo ip netns exec ns1 ip route get 10.0.2.2
```

对比两个 namespace 的决策差异，理解“路由是每个网络命名空间独立计算”的。

## 9. 你现在应该能回答

1. 直连路由从哪里来？
2. 默认路由什么时候生效？
3. 最长前缀匹配为什么重要？
4. metric 在什么场景下起作用？
5. `ip route show` 和 `ip route get` 有什么区别？

下一篇讲 DNS 控制面：`resolv.conf`、resolvconf 和 systemd-resolved。

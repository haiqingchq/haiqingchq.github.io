---
categories: [network]
layout: single
title: "谁在管理 Linux 网络：控制面全景"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 4
tags: [linux, networking, kernel]
---

> 一台 Linux 主机上，NetworkManager、systemd-networkd、ifupdown、Netplan 可能同时存在。你以为改了配置文件，结果没生效；你以为重启服务就好，结果连管理网口一起断了。这篇不讲具体命令，先回答最根本的问题：**谁在管理这张网卡？**

## 1. 网络管理器和网络本身是两回事

先记住一个关键区分：

- **控制面**：描述、持久化和激活网络配置。
- **数据面**：由内核和网卡驱动真正搬运数据包。

NetworkManager、systemd-networkd、ifupdown、Netplan 都属于控制面。它们最终都要调用内核的 `rtnetlink` 接口，把“期望状态”变成地址、路由和链路状态。

因此，出现“配置改了但不生效”时，往往不是内核不懂，而是：

- 配置写错了位置。
- 配置文件没有被当前管理器读取。
- 配置已加载，但没有触发 activate/reload。
- 运行态和持久化状态不一致。

## 2. 常见网络管理器速览

### 2.1 NetworkManager

- 常驻服务，通过 D-Bus 控制设备。
- 配置以 connection profile 持久化。
- 目录通常是 `/etc/NetworkManager/system-connections/`。
- 命令入口是 `nmcli`。

它强调“连接”的概念：一个 connection 描述如何激活某个设备，设备本身只是 connection 的载体。

### 2.2 systemd-networkd

- systemd 的一部分。
- 读取 `/etc`、`/run`、`/usr/lib` 下 `systemd/network/` 目录中的 `.netdev`、`.network` 文件，优先级 `/etc` > `/run` > `/usr/lib`；`.link` 属于 udev 的链路设置阶段。
- 使用 `networkctl` 查看状态。

它更强调“声明式配置”：你声明设备、网络和地址，systemd-networkd 负责让运行态向声明收敛。

### 2.3 ifupdown

- Debian/Ubuntu 传统配置体系。
- 主文件是 `/etc/network/interfaces`，也可通过 `source` 引入 `/etc/network/interfaces.d/`。
- 使用 `ifup`、`ifdown` 激活和停用。
- 更像脚本执行器，而不是持续运行的状态管理服务。

### 2.4 RHEL ifcfg / network-scripts

- RHEL 系传统配置。
- 文件位于 `/etc/sysconfig/network-scripts/ifcfg-*`。
- 由 `network` 服务或 NetworkManager 读取。

### 2.5 Netplan

- Ubuntu 使用的 YAML 配置入口。
- 文件位于 `/etc/netplan/*.yaml`。
- 它本身不是网络管理器，而是把 YAML 渲染给 NetworkManager 或 systemd-networkd 执行。

### 2.6 BusyBox ifupdown

- 嵌入式系统常用。
- 接口和 ifupdown 类似，但功能更少。
- 适合资源受限环境，不适合作为通用桌面和服务器的默认理解。

## 3. 如何判断谁在管理网络

顺序如下：

### 3.1 看 NetworkManager 是否运行

```bash
systemctl is-active NetworkManager
```

如果输出 `active`，NetworkManager 可能是当前管理器。

再看设备是否被它管理：

```bash
nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device
```

其中 `managed` 与 `unmanaged` 是关键。

### 3.2 看 systemd-networkd 是否运行

```bash
systemctl is-active systemd-networkd
```

再看设备状态：

```bash
networkctl status
```

如果某个设备显示 `configured` 或 `degraded`，说明它可能由 systemd-networkd 管理。

### 3.3 看配置文件是否仍然存在

```bash
ls -l /etc/NetworkManager/system-connections/
ls -l /etc/systemd/network/
ls -l /etc/netplan/
cat /etc/network/interfaces
ls -l /etc/sysconfig/network-scripts/ifcfg-*
```

配置存在不等于生效。但结合运行态状态，可以判断是否有残留配置在干扰。

### 3.4 看运行态来自哪里

```bash
ip -d link show eth0
ip addr show eth0
ip route show
```

运行态是最终的“事实”。如果运行态与某个配置文件一致，才能初步判断谁在生效。

## 4. 一张快速判断表

| 现象 | 可能的原因 |
|---|---|
| NetworkManager active，但设备 unmanaged | 设备被其他管理器接管，或 keyfile 未生成 |
| systemd-networkd active，但没有匹配文件 | 设备没有对应的 `.network`，可能使用内置默认策略 |
| `/etc/netplan/*.yaml` 改了不生效 | 没有执行 `netplan apply`，或 renderer 并非你以为的那个 |
| `/etc/network/interfaces` 改了不生效 | ifupdown 并未接管该设备，或没有执行 `ifup` |
| 运行态正确，但重启后丢失 | 持久化配置没有写好，或正确配置被其他管理器覆盖 |

## 5. 为什么一张网卡只能有一个“主要管理者”

理论上，多个管理器都能通过 `rtnetlink` 操作内核。但问题是：

- 它们看到的持久化配置不同。
- 它们对设备状态的假设不同。
- 它们可能在激活、停用、重启时互相覆盖。

例如：

- NetworkManager 认为设备 unmanaged，systemd-networkd 却给它配置了地址。
- ifupdown 启动时 `ifup`，NetworkManager 随后又接管同一设备。
- Netplan 渲染给 networkd，但 NetworkManager 同时也在管理这张网卡。

结果往往是间歇性掉网、重启后配置变化、DNS 被反复改写。

## 6. 控制面与运行态的两套状态

排障时始终区分两件事：

- **期望状态**：配置文件、profile、YAML 中的内容。
- **运行态**：当前内核里实际生效的地址、路由、链路状态。

判断流程：

```text
先看运行态：ip addr / ip route / ip link
    ↓
再看管理器：nmcli / networkctl / systemctl
    ↓
再看配置文件：谁的内容和运行态一致
    ↓
最后看激活方式：up / reload / apply / reapply
```

这比直接翻配置文件可靠得多。

## 7. 你现在应该能回答

1. NetworkManager、systemd-networkd、ifupdown、Netplan 各自是什么？
2. 为什么 Netplan 不是网络管理器？
3. 如何判断一张网卡是否由 NetworkManager 管理？
4. 配置文件和运行态不一致时，应该先相信哪个？
5. 多个网络管理器同时存在，最可能引发什么问题？

下一篇开始进入具体配置：地址、前缀、Scope 与源地址选择。

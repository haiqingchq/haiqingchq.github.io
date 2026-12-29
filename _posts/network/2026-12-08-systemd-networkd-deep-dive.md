---
categories: [network]
layout: single
title: "systemd-networkd 深度解析：.network、.netdev 与 networkctl"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 9
tags: [linux, networking, kernel]
---

> systemd-networkd 和 NetworkManager 的思路很不一样：它更像一套“声明式网络配置系统”。你写清楚设备、网络和地址应该是什么样，systemd-networkd 负责让运行态向声明收敛。这篇讲清 `.netdev`、`.network` 两种核心文件，顺带澄清常被混在一起说的 `.link`，以及 `networkctl` 怎么用。

## 1. systemd-networkd 是什么

systemd-networkd 是 systemd 自带的网络配置组件，主要处理：

- 网络设备
- 地址和路由
- DHCP
- DNS
- 虚拟设备（Bond、Bridge、VLAN、VXLAN 等）

它通过 systemd 的 watch 机制响应配置文件变化，不需要每次手动执行 apply 命令。

## 2. 几种文件分别做什么

配置目录通常是：

```text
/etc/systemd/network/
/run/systemd/network/
/usr/lib/systemd/network/
```

优先级通常是 `/etc` 高于 `/run` 高于 `/usr/lib`。很多 Ubuntu 云镜像里，真实生效的文件不在 `/etc/systemd/network/`，而是由 Netplan 生成到 `/run/systemd/network/`，例如 `10-netplan-eth0.network`；排查时要用 `networkctl status` 看实际匹配到的 `Network File`。

### 2.1 `.link`：设备级设置（严格说不是 networkd 在读）

先澄清一个常见误区：`.link` 由 `systemd-udevd` 的 `net_setup_link` 内置模块处理，不是 systemd-networkd。它放在同一个目录里只是为了统一查找，作用阶段更早。

`.link` 文件在设备创建早期生效，处理：

- MAC 地址
- MTU
- 队列数量
- 设备命名

通常不用频繁修改，错误配置还可能影响设备识别。

### 2.2 `.netdev`：创建虚拟设备

`.netdev` 用于声明一个虚拟网络设备，例如 Bond、Bridge、VLAN、VXLAN。

```ini
# /etc/systemd/network/10-bond0.netdev
[NetDev]
Name=bond0
Kind=bond

[Bond]
Mode=active-backup
MIIMonitorSec=100ms
```

这个文件创建了 `bond0`，但还没有配置 IP。

### 2.3 `.network`：给设备配置网络

`.network` 是核心，它匹配一个设备，并声明其网络设置。

```ini
# /etc/systemd/network/10-eth0.network
[Match]
Name=eth0

[Network]
DHCP=ipv4
```

关键部分是 `[Match]`：

- 可以按 `Name`、`MACAddress`、`Type` 等匹配。
- 一个设备只能应用一个 `.network` 文件，匹配顺序和文件名有关。

## 3. 一个静态 IP 的例子

```ini
# /etc/systemd/network/10-eth0.network
[Match]
Name=eth0

[Network]
Address=192.168.1.100/24
Gateway=192.168.1.1
DNS=8.8.8.8
DNS=114.114.114.114
```

写入后：

```bash
networkctl reload
networkctl reconfigure eth0
```

然后查看：

```bash
networkctl status eth0
```

## 4. 一个 Bond 的例子

Bond 分两部分：

`.netdev` 创建 Bond：

```ini
# /etc/systemd/network/10-bond0.netdev
[NetDev]
Name=bond0
Kind=bond

[Bond]
Mode=active-backup
MIIMonitorSec=100ms
```

Bond 主接口的 `.network`：

```ini
# /etc/systemd/network/20-bond0.network
[Match]
Name=bond0

[Network]
Address=192.168.1.10/24
Gateway=192.168.1.1
```

成员网卡的 `.network`：

```ini
# /etc/systemd/network/30-eth0.network
[Match]
Name=eth0

[Network]
Bond=bond0
```

```ini
# /etc/systemd/network/30-eth1.network
[Match]
Name=eth1

[Network]
Bond=bond0
```

这里成员关系写在成员网卡的 `.network` 中，而不是写在 Bond 主接口的 `.network` 中。这是 systemd-networkd 与 NetworkManager 在表达方式上的重要差异。

## 5. `networkctl` 常用命令

查看整体状态：

```bash
networkctl
```

查看单个设备：

```bash
networkctl status eth0
```

查看某个 `.network` 文件的匹配结果：

```bash
networkctl status --no-pager eth0
```

重新读取配置文件：

```bash
networkctl reload
```

让某个设备重新应用配置：

```bash
networkctl reconfigure eth0
```

`reload` 只重新读文件，`reconfigure` 才会让设备重新配置。这个区别和 NetworkManager 的 `reload` / `reapply` 类似。

## 6. 为什么设备显示 unmanaged

`networkctl` 中设备可能显示：

- `configured`：已配置。
- `degraded`：部分配置失败。
- `unmanaged`：没有匹配到任何 `.network` 文件。

unmanaged 不一定代表错误。某些设备故意不配置，例如虚拟链路、不需要 IP 的接口等。

## 7. systemd-networkd 与 systemd-resolved

systemd-networkd 负责“提供 DNS 配置”，systemd-resolved 负责“执行解析”。

`.network` 中的：

```ini
[Network]
DNS=8.8.8.8
```

会交给 systemd-resolved 使用。

查看最终解析状态：

```bash
resolvectl status
```

排障时把 `networkctl status` 和 `resolvectl status` 放在一起看。

## 8. 排障顺序

1. 确认服务运行。

```bash
systemctl status systemd-networkd
```

2. 查看设备是否匹配。

```bash
networkctl status eth0
```

3. 查看配置文件是否被读取。

```bash
networkctl list
```

4. 查看日志。

```bash
journalctl -u systemd-networkd
```

5. 查看最终运行态。

```bash
ip addr show eth0
ip route show
```

## 9. 你现在应该能回答

1. `.link`、`.netdev`、`.network` 分别负责什么？
2. `.network` 的 `[Match]` 有什么用？
3. `networkctl reload` 和 `networkctl reconfigure` 有什么区别？
4. 在 systemd-networkd 中，Bond 成员关系写在哪里？
5. systemd-networkd 如何和 systemd-resolved 协作？

下一篇讲多网络管理器共存与安全接管，这是第一季的收尾篇。

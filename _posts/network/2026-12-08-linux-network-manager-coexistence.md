---
categories: [network]
layout: single
title: "多网络管理器共存与安全接管"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 10
tags: [linux, networking, kernel]
---

> 前几篇分别看了 NetworkManager、systemd-networkd 和传统配置。但真正让人头疼的，是它们同时存在、互相覆盖。这篇是第一季的收尾：怎么判断控制权、怎么安全地在不同管理器之间接管，以及怎样避免把自己锁在服务器外面。

## 1. 为什么多管理器共存很危险

多个网络管理器都认为自己“应该管理网络”。结果可能是：

- 地址被反复改写。
- DNS 被覆盖。
- 设备被反复 up/down。
- 重启后网络配置不稳定。
- 管理口间歇性失联。

问题不在于某个管理器不够好，而在于它们同时掌握控制权，却可能持有不同的期望状态。

## 2. 先完整判断当前状态

按顺序执行：

### 2.1 看服务状态

```bash
systemctl is-active NetworkManager
systemctl is-active systemd-networkd
```

### 2.2 看 NetworkManager 的设备状态

```bash
nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device
```

### 2.3 看 systemd-networkd 的设备状态

```bash
networkctl status
```

### 2.4 看运行态

```bash
ip -d link show
ip addr show
ip route show
```

### 2.5 看持久化配置

```bash
ls -l /etc/NetworkManager/system-connections/
ls -l /etc/systemd/network/
ls -l /etc/netplan/
cat /etc/network/interfaces
ls -l /etc/sysconfig/network-scripts/ifcfg-*
```

把“谁在运行”和“谁写了配置”对应起来，才能知道真正生效的是哪套。

## 3. 判断优先级

常见结论：

- 如果 NetworkManager 活跃，并且设备是 managed，通常由 NetworkManager 控制。
- 如果 systemd-networkd 活跃，并且设备有匹配的 `.network`，通常由 systemd-networkd 控制。
- ifupdown 没有常驻服务，主要由启动脚本或手动 `ifup` 生效。
- Netplan 是描述层，最终落到 NetworkManager 或 systemd-networkd。
- BusyBox ifupdown 通常只在嵌入式系统出现。

一个简单原则：

> 运行态是最终事实。哪个管理器的“期望状态”和运行态一致，哪个就是当前主要管理者。

## 4. 安全接管的前置检查

接管意味着切换控制权。在远程主机上操作前，必须确认：

1. 是否有控制台、IPMI、串口或其他带外通道。
2. 是否保存了当前地址、路由、DNS、接口和 profile。
3. 是否能容忍一次短断网。
4. 是否有可执行的回滚脚本。
5. 新配置是否已经在本地或测试环境验证过。

记录当前状态：

```bash
ip -j addr > /root/network-before-addr.json
ip -j route > /root/network-before-route.json
nmcli -t -f NAME,DEVICE,TYPE connection show
```

## 5. 从 NetworkManager 接管到 systemd-networkd

### 5.1 先写 systemd-networkd 配置

根据当前运行态，创建 `.network` 文件。

例如静态地址：

```ini
# /etc/systemd/network/10-eth0.network
[Match]
Name=eth0

[Network]
Address=192.168.1.100/24
Gateway=192.168.1.1
DNS=8.8.8.8
```

### 5.2 让 NetworkManager 放弃设备

可以先只把目标设备设为 unmanaged，观察 systemd-networkd 是否接管：

```bash
nmcli device set eth0 managed no
```

这个操作默认只影响运行态。如果重启后设备又被 NetworkManager 接管，说明还需要用 udev 规则或 NetworkManager 配置做持久化排除，此时不要把这一步当成永久方案。

### 5.3 启动 systemd-networkd

```bash
systemctl enable --now systemd-networkd
networkctl reload
networkctl reconfigure eth0
```

### 5.4 验证

```bash
networkctl status eth0
ip addr show eth0
ip route get 8.8.8.8
```

### 5.5 再停止 NetworkManager

确认设备已经由 systemd-networkd 接管后，再关闭 NetworkManager：

```bash
systemctl disable --now NetworkManager
```

不要先停 NetworkManager 再验证，否则失败时没有退路。

## 6. 从 systemd-networkd 接管到 NetworkManager

### 6.1 创建 NetworkManager connection

```bash
nmcli connection add type ethernet con-name eth0 ifname eth0
nmcli connection modify eth0 ipv4.addresses "192.168.1.100/24"
nmcli connection modify eth0 ipv4.gateway "192.168.1.1"
nmcli connection modify eth0 ipv4.dns "8.8.8.8"
```

### 6.2 让 systemd-networkd 不再管理设备

删除或重命名对应的 `.network` 文件：

```bash
mv /etc/systemd/network/10-eth0.network /root/10-eth0.network.disabled
```

### 6.3 让 NetworkManager 接管

```bash
systemctl enable --now NetworkManager
nmcli connection reload
nmcli device set eth0 managed yes
nmcli connection up eth0
```

### 6.4 验证后关闭 systemd-networkd

```bash
networkctl status eth0
nmcli device show eth0
```

确认无误后：

```bash
systemctl disable --now systemd-networkd
```

## 7. 如果既有 ifupdown 又有 NetworkManager

常见于 Debian/Ubuntu 的旧环境迁移。

处理思路：

1. 确认当前运行态来自谁。
2. 用目标管理器重新表达期望状态。
3. 先让目标管理器接管并验证。
4. 再清理旧配置或停用旧服务。
5. 不要同时保留两套都有效的配置。

例如从 ifupdown 迁移到 NetworkManager：

- 把 `/etc/network/interfaces` 中的网卡 stanza 备份。
- 用 `nmcli` 创建 connection。
- 让 NetworkManager 激活并验证。
- 再把 `interfaces` 中的旧 stanza 删除或注释。

## 8. 管理口断开后的恢复思路

如果已经失联，优先级：

1. 通过带外通道登录。
2. 检查设备是否 up。
3. 查看运行态地址和路由。
4. 回滚持久化配置。
5. 重新让目标管理器加载和激活。
6. 最后再分析为什么失败。

这就是为什么“先验证、再切换、最后清理”比“先清理再切换”安全。

## 9. 你现在应该能回答

1. 如何判断一张网卡当前由谁管理？
2. 为什么运行态比配置文件更接近事实？
3. 从 NetworkManager 接管到 systemd-networkd，应该按什么顺序操作？
4. 为什么不能先停掉旧管理器再验证新管理器？
5. 管理口失联后，第一件事应该做什么？

第一季到这里结束。下一篇先补齐传统配置体系 ifupdown、ifcfg 与 Netplan，然后进入网卡与数据路径：从 ethtool 和驱动开始，理解包如何真正进入和离开内核。

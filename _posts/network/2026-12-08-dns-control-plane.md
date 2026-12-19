---
categories: [network]
layout: single
title: "DNS 控制面：resolv.conf、resolvconf 与 systemd-resolved"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 7
tags: [linux, networking, kernel]
---

> 网络通了，域名却解析不了；`/etc/resolv.conf` 明明写了 DNS，改完又变回去；`ping` 能通 IP，但 `curl` 访问域名失败。这类问题的根源，往往不在应用，而在 DNS 控制面。这篇讲清 Linux 上 DNS 配置由谁负责、谁有权改写、排障时看哪里。

## 1. DNS 解析发生在哪一层

Linux 上的 DNS 解析不是内核协议栈的一部分。它通常是用户态库和系统服务的组合：

- 应用发起域名解析请求。
- glibc 等解析库读取配置。
- 系统解析服务查询上游 DNS。
- 最终得到 IP，再进行网络连接。

因此，DNS 出问题时，网络层可能完全正常。

## 2. `/etc/resolv.conf` 是传统入口

`/etc/resolv.conf` 是 glibc 默认读取的解析配置。典型内容：

```text
nameserver 8.8.8.8
nameserver 114.114.114.114
search example.com
options timeout:2
```

字段含义：

- `nameserver`：上游 DNS 服务器。
- `search`：短名称补全用的域名后缀。
- `options`：解析行为参数。

查看当前配置：

```bash
cat /etc/resolv.conf
```

但先别急着编辑。现代发行版里，这个文件经常是符号链接或由程序自动生成。

## 3. 为什么 `/etc/resolv.conf` 会被自动改写

如果这个文件是符号链接：

```bash
ls -l /etc/resolv.conf
```

常见指向：

```text
/etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf
/etc/resolv.conf -> ../run/resolvconf/resolv.conf
```

这表示它不再是一个普通静态文件，而是某个系统服务的输出。

可能改写它的组件：

- systemd-resolved
- resolvconf
- NetworkManager
- systemd-networkd
- DHCP 客户端

所以你手工写入的内容，很可能在下一次网络变化或服务重启后被覆盖。排障的第一步就是确认这个文件由谁生成。

## 4. systemd-resolved 的模型

systemd-resolved 是现代发行版的常见选择。

它不再让每个进程直接访问多个上游 DNS，而是在本机启动一个 stub resolver：

```text
应用
  ↓
/etc/resolv.conf -> 127.0.0.53
  ↓
systemd-resolved
  ↓
上游 DNS 服务器
```

所以很多主机上会看到：

```text
nameserver 127.0.0.53
```

`127.0.0.53` 是本机 systemd-resolved 提供的 stub，而不是真正的 DNS 服务器。直接把它当成上游 DNS 写进其他配置，是一种常见误解。

查看状态：

```bash
resolvectl status
```

查看某个域名的实际解析：

```bash
resolvectl query example.com
```

查看统计：

```bash
resolvectl statistics
```

## 5. resolvconf 的模型

resolvconf 是另一种管理 `/etc/resolv.conf` 的机制。它汇总多个来源的 DNS 信息，再生成最终文件。

来源可能包括：

- DHCP
- 手动配置
- VPN 客户端
- 容器或虚拟网络

查看和管理：

```bash
sudo resolvconf -l
cat /run/resolvconf/resolv.conf
```

不同发行版实现略有差异，但核心思想一致：多个生产者，一个汇总者。

## 6. NetworkManager 如何管理 DNS

NetworkManager 管理 DNS 时，connection profile 里可以指定 DNS：

```bash
nmcli connection show eth0
nmcli connection modify eth0 ipv4.dns "8.8.8.8 114.114.114.114"
nmcli connection modify eth0 ipv4.ignore-auto-dns yes
nmcli connection up eth0
```

是否允许 DHCP 覆盖 DNS，通常由 `ipv4.ignore-auto-dns` 决定。

查看生效的 DNS：

```bash
nmcli -t -f IP4.DNS device show eth0
```

## 7. systemd-networkd 如何管理 DNS

systemd-networkd 本身不负责“解析”，它把 DNS 信息交给 systemd-resolved 使用。

在 `.network` 文件中：

```ini
[Network]
DHCP=yes
DNS=8.8.8.8
DNS=114.114.114.114
```

再通过 `networkctl` 查看设备状态：

```bash
networkctl status eth0
```

同时结合 `resolvectl status` 查看最终 DNS 结果。

## 8. 排障流程

域名解析失败时，按顺序检查：

1. 确认 `/etc/resolv.conf` 内容。

```bash
cat /etc/resolv.conf
```

2. 确认它是不是符号链接。

```bash
ls -l /etc/resolv.conf
```

3. 确认 systemd-resolved 是否在运行。

```bash
systemctl status systemd-resolved
resolvectl status
```

4. 确认 NetworkManager 的 DNS 配置。

```bash
nmcli -t -f IP4.DNS device show eth0
```

5. 确认 systemd-networkd 的 DNS 配置。

```bash
networkctl status eth0
```

6. 用工具直接测试上游 DNS。

```bash
dig @8.8.8.8 example.com
```

7. 用 glibc 路径测试，确认应用侧解析行为。

```bash
getent ahosts example.com
```

这一步很关键：`dig` 直接问指定 DNS，`getent` 走的是系统解析路径。两者结果不同，说明问题在系统配置而不是上游 DNS。

## 9. 你现在应该能回答

1. `/etc/resolv.conf` 为什么会自己变化？
2. `127.0.0.53` 是什么？
3. resolvconf 和 systemd-resolved 分别解决什么问题？
4. `dig @8.8.8.8` 和 `getent ahosts` 的区别是什么？
5. NetworkManager 和 systemd-networkd 如何参与 DNS 配置？

下一篇深入 NetworkManager：device、connection 与 nmcli。

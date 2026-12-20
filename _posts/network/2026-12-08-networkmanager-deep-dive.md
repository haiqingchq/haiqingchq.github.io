---
categories: [network]
layout: single
title: "NetworkManager 深度解析：device、connection 与 nmcli"
date: 2026-12-08 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 8
tags: [linux, networking, kernel]
---

> NetworkManager 是 Linux 上最常用的网络管理器之一，但它的核心概念和 `ifconfig` 时代不太一样。学 NetworkManager 的第一步，不是背 `nmcli` 参数，而是分清 device 和 connection。这篇从这个模型开始，一直讲到怎么安全地修改和排障。

## 1. 先看全局状态

```bash
nmcli general status
```

它回答：NetworkManager 是否在运行、整体状态如何。

再看所有设备：

```bash
nmcli device status
```

或更利于脚本处理：

```bash
nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device
```

典型状态：

- `connected`：设备已激活。
- `disconnected`：设备存在但没有激活连接。
- `unmanaged`：NetworkManager 不管理这个设备。
- `unavailable`：设备当前不可用。

## 2. device 和 connection 是两个东西

这是 NetworkManager 最核心的模型。

- **device**：真实的网络设备，例如 `eth0`、`wlan0`、`bond0`。
- **connection**：描述“如何激活一个设备”的配置对象，例如 IP、DNS、MTU、认证方式。

一个 device 可以对应多个 connection，一个 connection 通常绑定一个 device。

查看设备：

```bash
nmcli device show eth0
```

查看连接：

```bash
nmcli connection show
nmcli connection show eth0
```

`device show` 偏向运行态，`connection show` 偏向配置和持久化状态。排障时两者都要看。

## 3. connection 存在哪里

NetworkManager 默认使用 keyfile 插件，连接配置存放在：

```text
/etc/NetworkManager/system-connections/
```

每个 connection 一个文件，文件名通常是 connection 的 ID。

因此：

- 手工改文件后，需要让 NetworkManager 重新读取。
- 使用 `nmcli` 修改，比直接编辑文件更安全。

查看配置文件：

```bash
ls -l /etc/NetworkManager/system-connections/
sudo cat /etc/NetworkManager/system-connections/eth0.nmconnection
```

注意：配置文件是敏感信息，权限通常为 `600`。

## 4. 激活、停用和重载

### 4.1 激活一个连接

```bash
nmcli connection up eth0
```

它会：

1. 找到名为 `eth0` 的 connection。
2. 应用其中的配置。
3. 让设备进入 connected 状态。

### 4.2 停用一个连接

```bash
nmcli connection down eth0
```

如果这个设备正是你 SSH 进来的管理口，执行后可能立即失联。任何涉及管理网口的操作都要提前验证带外通道。

### 4.3 修改连接后重新应用

```bash
nmcli connection modify eth0 ipv4.addresses "192.168.1.100/24"
nmcli connection up eth0
```

### 4.4 重新加载配置目录

手工改了 keyfile 后：

```bash
nmcli connection reload
```

`reload` 只重新读取磁盘上的 profile，不一定重新激活设备。真正让配置生效，通常还需要 `up` 或 `reapply`。

### 4.5 让运行态重新应用 profile

```bash
nmcli device reapply eth0
```

它适合“profile 已修改，但设备已经 up，希望用新 profile 刷新运行态”的场景。

## 5. autoconnect 与优先级

connection 有两个常用属性：

```bash
nmcli connection show eth0 | grep autoconnect
nmcli connection show eth0 | grep connection.autoconnect-priority
```

- `connection.autoconnect yes`：设备可用时自动激活。
- `connection.autoconnect-priority`：多个 profile 竞争同一设备时，数值越大越优先。

如果一张网卡有多个 profile，优先级决定开机后激活哪一个。这是“配置正确但激活了错误 profile”的常见原因。

## 6. managed 与 unmanaged

NetworkManager 可以选择不管理某个设备：

```bash
nmcli device set eth0 managed no
```

恢复管理：

```bash
nmcli device set eth0 managed yes
```

注意：`nmcli device set` 默认只改变运行态。要让设备在重启后仍保持 unmanaged，需要额外的 udev 规则或 NetworkManager 配置；日常排查时先把它当作“临时手段”。

设备 unmanaged 的原因很多：

- 手动设置。
- 设备被其他管理器接管。
- udev 规则或 NetworkManager 配置排除。
- 某些虚拟设备类型默认不被管理。

查看设备状态：

```bash
nmcli device show eth0
```

## 7. Bond、Bridge、VLAN 的表达方式

NetworkManager 用 connection 的属性表达组合：

- Bond：master connection 使用 `type bond`，slave connection 使用 `connection.slave-type bond` 和 `connection.master`。
- Bridge：使用 `type bridge` 和 `connection.slave-type bridge`。
- VLAN：使用 `type vlan` 和 `vlan.parent`。

可以通过 `nmcli` 创建，但更推荐在后续 Bond、Bridge 专题中系统学习，而不是现在背命令。

## 8. 排障命令

查看服务日志：

```bash
journalctl -u NetworkManager --since "10 minutes ago"
```

查看设备运行态：

```bash
nmcli device show eth0
```

查看连接配置：

```bash
nmcli connection show eth0
```

查看连接激活历史：

```bash
nmcli -f CONNECTION,TIMESTAMP-REAL,TYPE,DEVICE connection show
```

定位“为什么没连上”时，按这个顺序：

1. 服务是否 running。
2. 设备是否 managed。
3. 设备状态是什么。
4. 有没有合适的 connection。
5. 日志里有没有 activation 失败原因。

## 9. 修改管理网络前的安全建议

NetworkManager 有 checkpoint 机制，可用来在出问题时回滚：

```bash
nmcli checkpoint create
# 做一些网络修改
nmcli checkpoint rollback
# 确认无误后销毁 checkpoint
nmcli checkpoint destroy
```

具体可用版本看 `nmcli checkpoint --help`。即便有 checkpoint，也不能替代带外通道和配置备份。生产环境中，修改管理网口必须：

- 提前确认服务器可访问方式。
- 备份原 profile 或 keyfile。
- 使用 `up` / `reapply` 前确认新配置含义。
- 准备好独立于当前网络的恢复手段。

## 10. 你现在应该能回答

1. device 和 connection 有什么区别？
2. `nmcli connection reload` 和 `nmcli device reapply` 有什么不同？
3. `autoconnect-priority` 什么时候会起作用？
4. 设备 `unmanaged` 可能有哪些原因？
5. 修改管理网口前应该做哪些保护？

下一篇深入 systemd-networkd：`.netdev`、`.network` 与 `networkctl`。

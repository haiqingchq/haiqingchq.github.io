---
categories: [network]
layout: single
title: "ifupdown、ifcfg 与 Netplan：传统配置与现代描述层"
date: 2026-12-09 10:00:00 +0800
published: true
series: "Linux 网络专栏"
series_id: "linux-network"
series_order: 11
tags: [linux, networking, kernel]
---

> 前几篇把 NetworkManager、systemd-networkd 这两个常驻管理器讲清楚了，也讲了多个管理器同时抢一张网卡有多危险。这一篇回到另一条路上来：ifupdown、ifcfg 与 Netplan。它们的共同点是都不常驻、或者只是“描述层”，也正因为如此，“改了配置却不生效”在它们身上出现得尤其多。

## 1. 三种体系先摆在一张图上

在开始逐条记命令之前，先把三种体系的“分层关系”画清楚。无论哪种体系，最终都要回答同一个问题：**谁来读取你写的配置，并把它翻译成内核里的 link、address、route**。

```text
描述层（你写在哪里）
  ifupdown:   /etc/network/interfaces
  ifcfg:      /etc/sysconfig/network-scripts/ifcfg-*
  Netplan:    /etc/netplan/*.yaml
        |
        | 读取 / 渲染
        v
执行层（谁把它变成内核命令）
  ifupdown:   ifup / ifdown 脚本 + hook
  ifcfg:      network 服务（旧）或 NetworkManager
  Netplan:    systemd-networkd 或 NetworkManager（renderer）
        |
        | rtnetlink（ip link / ip addr / ip route 的底层协议）
        v
内核运行态（真正生效）
  link 状态、address、route、neigh
```

记住这张图，就能解释大部分“改了不生效”的问题：**问题通常不出在内核，而出在“描述层写错位置”“执行层没被触发”或者“执行层根本不是你以为的那个”。**

## 2. ifupdown 与 `/etc/network/interfaces`

ifupdown 是 Debian/Ubuntu 体系的传统配置工具。它的主文件只有一个：

```text
/etc/network/interfaces
```

也可以用 `source` 把配置拆到别的文件里。下面是一个完整的例子：

```bash
# /etc/network/interfaces
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 114.114.114.114

allow-hotplug eth1
iface eth1 inet dhcp
```

这里每个关键词都有明确语义，不能混用。

### 2.1 `iface`：定义一个接口

`iface eth0 inet static` 的意思是：定义一个名为 `eth0`、地址族为 IPv4、配置方式为静态的接口块。`inet` 对应 IPv4，`inet6` 对应 IPv6，`loopback` 用于环回，`manual` 表示“只把设备建出来，不配地址”，`dhcp` 表示交给 DHCP。

`iface` 只是“描述”，它本身不激活任何东西。真正激活它的是后面的 `auto` 或 `allow-hotplug`。

### 2.2 `auto`：开机无条件拉起

`auto eth0` 表示在启动网络脚本、执行 `ifup -a` 时，无条件对 `eth0` 执行 `ifup`。它不关心设备此刻是否真的存在——即使这张网卡还没被内核识别出来，脚本也会尝试去配置它。这是它和 `allow-hotplug` 最本质的区别。

### 2.3 `allow-hotplug`：设备出现时才拉起

`allow-hotplug eth1` 表示：等 udev 检测到 `eth1` 出现时，再对它执行 `ifup`。它适合 USB 网卡、可插拔设备这类“不是开机一定存在”的接口。

一句话总结两者：

> `auto` 是“开机时我要它 up”；`allow-hotplug` 是“它什么时候出现，我什么时候把它 up”。

把一张板载网卡写成 `allow-hotplug` 而不是 `auto`，机器重启后接口可能不 up，这是很常见的坑。反过来，把可插拔设备写成 `auto`，设备不在时开机脚本会报错，而 `allow-hotplug` 则能安静地等它出现。

### 2.4 `source`：拆分配置

```bash
source /etc/network/interfaces.d/*
```

它把 `interfaces.d/` 下的所有文件按字母顺序读进来，逻辑上等价于把这些内容拼进主文件。注意 `source` 只是“包含”，不改变优先级，也不做冲突仲裁。如果两个被包含的文件定义了同一个 `eth0`，后读到的会覆盖先读到的，这种“静默覆盖”正是配置被“改没”的隐蔽来源之一。

### 2.5 `iface` 的其他取值：`manual` 与 `inet6`

`manual` 常被低估，但它在组合场景里很重要：

```bash
# 只创建设备、不配地址，通常用于 Bridge/VLAN 的底接口
auto eth0
iface eth0 inet manual
```

它的语义是“把 `eth0` 建出来并 up，但不在三层做任何事”。Bridge、VLAN、Bond 的底层接口经常写成 `manual`，因为地址要配在 `br0`、`bond0` 或 VLAN 子接口上，底接口只需要存在。误把底接口写成 `static` 并配了地址，会导致 Bridge 成员上出现不该有的三层地址，进而引发回包走错、MAC 学习异常等问题。

IPv6 则用 `inet6`：

```bash
iface eth0 inet6 static
    address 2001:db8::100/64
    gateway 2001:db8::1
```

ifupdown 里 IPv4 和 IPv6 是两条独立的 stanza，同一个设备可以有 `inet` 和 `inet6` 两个块。

### 2.6 Bond 在 ifupdown 里的表达

ifupdown 没有单独的文件类型，Bond 就写在主接口的 stanza 里：

```bash
auto bond0
iface bond0 inet static
    address 10.0.0.10/24
    bond-slaves eth0 eth1
    bond-mode active-backup
    bond-miimon 100
```

这里成员关系写在了 `bond0` 自己的 stanza 里（`bond-slaves`），这与第 9 篇 systemd-networkd 把成员关系写在成员网卡的 `.network` 里正好相反，和后面要讲的 ifcfg 也不同。理解“每种体系把成员关系写在哪里”，是 Bond 排障的第一前提。需要说明的是，传统 ifupdown 处理 `bond-slaves` 依赖 `ifenslave` 辅助包；`ifupdown2` 则原生支持这些字段，行为略有差异，后面版本差异一节会再提。

## 3. `ifup` / `ifdown` 的执行模型

`ifup` 和 `ifdown` 不是服务，而是两个脚本入口。

```bash
ifup eth0
ifdown eth0
```

`ifup eth0` 做的事大致是：

1. 读取 `/etc/network/interfaces` 里 `eth0` 的 stanza。
2. 按顺序执行：设置链路 up、添加地址、添加路由、写入 DNS 相关配置。
3. 依次运行 `/etc/network/if-pre-up.d/`、`/etc/network/if-up.d/` 下的 hook 脚本。

`ifdown` 则是反过来的过程，运行 `/etc/network/if-down.d/`、`/etc/network/if-post-down.d/` 里的脚本。

这里最关键的理解是：**ifupdown 没有常驻进程，也没有 watch 机制。** 它只在被调用的那一瞬间执行一次，执行完之后，它自己就退出了。内核里的地址、路由一旦生效，和 ifupdown 进程之间就不再有任何联系。

这带来三个直接后果：

- 你改了 `/etc/network/interfaces`，运行态**不会**自动变化，必须显式执行 `ifdown eth0 && ifup eth0`。
- ifupdown 不会在某个后台进程发现“运行态和配置不一致”后自动修复它。
- 一台机器上如果同时有 NetworkManager 在管理 `eth0`，`ifup` 写进去的地址随时可能被 NetworkManager 改写，ifupdown 对此毫不知情。

所以，判断一个环境是不是 ifupdown 在管理，不能只看到配置文件存在，还要看“这个设备到底有没有被 ifup/ifdown 真正操作过”。`ifdown eth0 && ifup eth0` 也是最常见的“手动强制生效”方式，但它在生产环境有失联风险，远程操作前必须确认带外通道。

此外，hook 脚本是 ifupdown 的另一半能力，排障时常被忽略。`/etc/network/if-up.d/`、`/etc/network/if-down.d/` 里的脚本会在接口 up/down 后被依次调用，任何脚本卡住或报错，都会直接影响 `ifup` 的结果。例如加一个只写日志的脚本：

```bash
# /etc/network/if-up.d/99-log-up
#!/bin/sh
logger "ifupdown: $IFACE is up"
```

这个脚本证明了 ifupdown 的“脚本执行器”本质：它不只调内核，还会执行一串用户自定义脚本。也正因为如此，它的行为高度依赖环境——同样的 `interfaces` 文件，换一台 hook 脚本不同的机器，结果可能不一样。

远程改这类传统配置时，建议先做好回滚准备：把原文件备份、确认带外通道、用一条带超时回滚的流程（例如修改后定时检查 SSH 是否仍可达，不可达则从控制台恢复）。传统配置没有 `netplan try` 那种内置回滚，安全网必须自己搭。

## 4. RHEL 的 `ifcfg-*`：键值对描述

RHEL/CentOS 传统上用 `/etc/sysconfig/network-scripts/` 下的 `ifcfg-*` 文件，一个接口一个文件。

### 4.1 静态地址的例子

```bash
# /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
NAME=eth0
BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.1.100
PREFIX=24
GATEWAY=192.168.1.1
DNS1=8.8.8.8
DNS2=114.114.114.114
```

几个关键字段：

- `DEVICE`：这个文件描述的是哪张网卡。它决定“写给谁”。
- `BOOTPROTO`：地址怎么来。`static` 是静态，`dhcp` 是 DHCP，`none` 表示“只做链路层，不配置地址”。
- `ONBOOT`：是否在系统启动时激活。`ONBOOT=no` 是“配置写对了，但重启后不生效”的头号原因。
- `IPADDR` / `PREFIX`：地址和前缀；老写法里也有 `NETMASK` 代替 `PREFIX`。
- `NAME`：接口的显示名，在旧版本里还参与 NetworkManager 的 profile 命名。

### 4.2 Bond 在 ifcfg 里的表达

Bond 主接口一个文件：

```bash
# /etc/sysconfig/network-scripts/ifcfg-bond0
DEVICE=bond0
TYPE=Bond
BONDING_MASTER=yes
BONDING_OPTS="mode=active-backup miimon=100"
BOOTPROTO=static
ONBOOT=yes
IPADDR=10.0.0.10
PREFIX=24
```

成员接口各一个文件：

```bash
# /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
TYPE=Ethernet
MASTER=bond0
SLAVE=yes
ONBOOT=yes
```

注意这里的成员关系写在哪里：**写在了成员网卡自己的文件里**（`MASTER=bond0`），而不是写进 `bond0` 的文件里。这和 ifupdown 把 `bond-slaves` 写进主接口、systemd-networkd 把 `Bond=bond0` 写进成员的 `.network`，是三种不同的表达习惯。`TYPE=Bond` 与 `BONDING_MASTER=yes` 两个字段共同声明“这是一个 Bond 主接口”，成员侧则用 `SLAVE=yes` 加 `MASTER=` 声明归属。

### 4.3 ifcfg 文件由谁读取

这是最容易出错的地方。ifcfg 文件本身不干活，干活的可能是：

- 老 RHEL/CentOS 上的 `network` 服务（`/etc/init.d/network`，通过 `systemctl restart network` 触发）。
- NetworkManager：它在很多 RHEL 版本上也能直接读取 `ifcfg-*`，把它们当成 connection 的来源。

所以“我改了 ifcfg 文件”只是改了一个数据源；到底生不生效，取决于接下来是谁、用哪个动作去读取并应用它。RHEL 8 已经以 NetworkManager 为主，RHEL 9 更是直接移除了旧 `network` 服务，这一点后面版本差异再展开。

### 4.4 还有哪些字段值得认识

除了上面这些，排障时还常遇到：

- `DEFROUTE=yes|no`：是否用这条连接生成默认路由。多网卡主机上，不想让某张网卡抢默认路由时，把它设成 `no`。
- `NM_CONTROLLED=yes|no`：是否允许 NetworkManager 管理这个文件。设成 `no` 是“让 NetworkManager 别碰这张网卡”的常见做法。
- `HWADDR=...`：按 MAC 绑定接口，防止设备名变化导致配置错配。
- `TYPE=Ethernet|Bridge|Vlan|Bond`：声明设备类型，影响解析方式和依赖关系。
- `IPV6INIT=yes|no`：是否在该接口上启用 IPv6。

这些字段各自回答一个小问题，合起来构成“这张网卡应该长什么样”的完整描述。

ifcfg 同样能表达 VLAN 和 Bridge。VLAN 子接口用点号命名，例如 `ifcfg-eth0.100`：

```bash
# /etc/sysconfig/network-scripts/ifcfg-eth0.100
DEVICE=eth0.100
TYPE=Vlan
VLAN=yes
BOOTPROTO=none
ONBOOT=yes
```

Bridge 主接口则是 `TYPE=Bridge`：

```bash
# /etc/sysconfig/network-scripts/ifcfg-br0
DEVICE=br0
TYPE=Bridge
BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.1.100
PREFIX=24
```

底层物理接口写成 `TYPE=Ethernet`、`BRIDGE=br0`。这些例子不必背，但它们说明一件事：ifcfg 的 `TYPE` 字段决定了这个文件被解析成哪种设备，设备类型和文件必须一致，写错了就会出现“文件在，但设备建不出来”的诡异现象。

## 5. Netplan：YAML 描述层，不是网络管理器

Netplan 在 Ubuntu 上最常见。它需要先澄清一个反复被误解的点：

> **Netplan 不是网络管理器，它不直接操作内核。** Netplan 只是一层 YAML 描述，由它把 YAML 渲染成 systemd-networkd 或 NetworkManager 能理解的配置，再交给这两者之一去执行。

### 5.1 配置位置

```text
/etc/netplan/*.yaml
```

典型文件如 `00-installer-config.yaml`、`01-netcfg.yaml`。文件名顺序影响优先级，数字越小的越先被合并。

### 5.2 静态地址的例子

```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 114.114.114.114]
```

`renderer` 只有两个主流取值：

- `networkd`：渲染给 systemd-networkd。
- `NetworkManager`：渲染给 NetworkManager。

`renderer` 写的是哪一个，Netplan 就把配置渲染成哪一种后端格式。**这不是一个可选的“偏好”，而是决定了最终是谁在真正管理这张网卡。**

### 5.3 Bond 在 Netplan 里的表达

```yaml
network:
  version: 2
  renderer: networkd
  bonds:
    bond0:
      interfaces: [eth0, eth1]
      parameters:
        mode: active-backup
        mii-monitor-interval: 100
      addresses: [10.0.0.10/24]
```

成员关系写在了 `bonds.bond0.interfaces` 里，这是第四种表达习惯。四个体系放到一起看，成员关系分别写在：ifupdown 主接口、ifcfg 成员文件、networkd 成员 `.network`、Netplan 主 bond 的 `interfaces`。

### 5.4 `netplan generate` 与 `netplan apply` 的语义

这两个命令必须分清：

```bash
netplan generate
```

它只做一件事：把 `/etc/netplan/` 下的 YAML 渲染成后端配置，写到 `/run/` 下。

- 对 `networkd` 后端，渲染产物是 `/run/systemd/network/*.network`。
- 对 `NetworkManager` 后端，渲染产物是 NetworkManager 的 connection。

`generate` 只写文件，不激活。

```bash
netplan apply
```

它等价于“生成 + 应用”：先 `generate`，再让对应的后端去加载、重新配置设备。对 networkd 是触发 `networkctl reload/reconfigure`，对 NetworkManager 是触发连接重新应用。

所以排障时的一个高效动作是：

```bash
netplan generate
cat /run/systemd/network/*.network
```

这能直接回答“Netplan 究竟把我的 YAML 翻译成了什么”。如果渲染产物是对的，问题在应用环节；如果渲染产物就错了，问题在 YAML 本身。

还有一个对远程操作很有用的命令：

```bash
netplan try
```

它会应用配置并等待你确认，超时未确认就自动回滚。在通过 SSH 修改管理网卡配置时，`netplan try` 比直接 `netplan apply` 安全得多。

### 5.5 文件合并与 `netplan get`

Netplan 会把 `/etc/netplan/` 下的所有 YAML 合并成一份最终配置。合并规则是“**后读的覆盖先读的、更细的键覆盖更粗的键**”，文件名排序（字典序）决定读取顺序。因此 `01-netcfg.yaml` 和 `99-override.yaml` 同时存在时，后者的同名字段会覆盖前者。

想确认合并后的最终期望状态：

```bash
netplan get
```

它把合并后的结果以 YAML 形式打印出来，是“我写了好几个文件，最终到底变成了什么”的权威答案。`netplan get` 和 `netplan generate` 一起用：前者看合并后的输入，后者看渲染后的输出。

## 6. “改了配置却不生效”的判断流程

把前面三种体系合起来，可以得到一条可复用的判断流程。遇到“我改了配置，但它不生效”，按这个顺序走：

```text
1. 先看运行态（这是最终事实）
   ip addr show / ip route show / ip link show
        |
2. 判断这张网卡当前由谁管理
   systemctl is-active NetworkManager systemd-networkd
   nmcli -t -f DEVICE,TYPE,STATE device
   networkctl status
        |
3. 找到你改的配置属于哪套体系
   ls /etc/network/interfaces*  /etc/sysconfig/network-scripts/
   ls /etc/netplan/
        |
4. 确认这套体系真的在读这个文件、渲染结果是什么
   ifupdown:  文件是否被 source、stanza 名字是否等于 DEVICE
   ifcfg:     DEVICE 是否匹配、文件是否在正确目录
   Netplan:   netplan generate 后看 /run 下的渲染产物
        |
5. 确认激活动作是否执行了
   ifup/ifdown 或 systemctl restart network 或 netplan apply
        |
6. 再回来看运行态是否变化
```

这条流程的价值在于：它不让你在配置文件里盲目找错误，而是先确定“这个文件到底有没有被读、读完之后有没有被激活”。

### 6.1 一个具体实例

假设你在 Ubuntu 上改了 `/etc/netplan/01-netcfg.yaml`，把 `eth0` 的地址从 `192.168.1.100/24` 改成 `192.168.1.200/24`，保存后发现 `ip addr` 还是旧的。按上面的流程：

1. `ip addr show eth0`：还是 `192.168.1.100`，运行态没变，确认“没生效”。
2. `systemctl is-active systemd-networkd`：`active`，说明后端是 networkd 且在跑。
3. `ls /etc/netplan/`：确认改的确实是 `01-netcfg.yaml`。
4. `netplan generate` 后 `cat /run/systemd/network/*.network`：如果渲染产物已经是 `192.168.1.200`，说明 YAML 没问题，问题在应用环节。
5. `netplan apply`，再回看 `ip addr`：地址更新。

这个例子说明：**不要一上来就怀疑 YAML 写错**，先用 `generate` 把“输入有没有问题”和“应用有没有发生”切分开。

## 7. 可复现实验：用 netns 对照“描述层”与“运行态”

> 需要 root 或 `CAP_NET_ADMIN`，复用第一季的 netns/veth 环境。这个实验不依赖 ifupdown 或 Netplan 是否安装，目的是把“描述—执行—运行态”三层变成看得见的现场。

第一步，建一台最小“主机”并确认初始运行态：

```bash
sudo ip netns add demo
sudo ip link add veth1 type veth peer name veth1-peer
sudo ip link set veth1 netns demo
sudo ip -n demo link set veth1 up
sudo ip -n demo addr show
```

`ip -n demo addr show` 输出为空，证明这台“主机”此刻还没有任何三层地址——这是运行态的起点。

第二步，写一份“期望状态”描述，但先不执行：

```bash
cat > /tmp/ifstate.demo <<'EOF'
auto veth1
iface veth1 inet static
    address 10.0.0.1/24
EOF
```

它很像 `/etc/network/interfaces` 里的一个 stanza。再次查看运行态：

```bash
sudo ip -n demo addr show
```

结果依然为空。这证明：**描述文件存在，不等于运行态发生变化**，中间必须有人去读取并执行它。

第三步，模拟 `ifup` 的执行层动作，手动执行等价命令：

```bash
sudo ip -n demo addr add 10.0.0.1/24 dev veth1
sudo ip -n demo addr show
```

这次地址出现了。`ifup veth1` 本质就是在做这类事：读 stanza，然后依次把地址、路由写进内核。

第四步，演示“没有守护进程，运行态不会被自动拉回”：

```bash
sudo ip -n demo addr flush dev veth1
sudo ip -n demo addr show
```

描述文件 `/tmp/ifstate.demo` 还躺在那里，但运行态已经空了。传统 ifupdown 没有常驻进程来发现“配置与运行态不一致”并自动修复，这正是“改了配置却不生效”的底层原因；Netplan/networkd 这类体系才有渲染和 watch 机制来向声明态收敛。

清理：

```bash
sudo ip netns del demo
```

删除 `demo` 会连带删除它内部的 `veth1`，对端 `veth1-peer` 也会一起消失。如果你手头有 Netplan 环境，还可以在临时目录里写一个最小 YAML，用 `netplan generate` 观察它渲染到 `/run/systemd/network/` 的产物，把“描述 → 渲染 → 运行”这条链补完整；没有 Netplan 也不影响上面的结论。

## 8. 三种体系对比

| 体系 | 配置位置 | 激活方式 | Bond 表达方式 |
|---|---|---|---|
| ifupdown | `/etc/network/interfaces`（可 `source` 拆分） | `ifup` / `ifdown`，开机 `ifup -a` | 主接口 stanza 里写 `bond-slaves`、`bond-mode` |
| ifcfg | `/etc/sysconfig/network-scripts/ifcfg-*` | `network` 服务（旧）或 NetworkManager 读取并激活 | `ifcfg-bond0` 里 `TYPE=Bond`，成员文件写 `MASTER` / `SLAVE` |
| Netplan | `/etc/netplan/*.yaml` | `netplan generate` + `netplan apply`（`netplan try` 可回滚） | `bonds.bond0.interfaces` + `parameters` |

这张表不是用来背的，而是用来做“翻译”的：当你在一套体系里遇到一种写法，能立刻知道它在另一套体系里对应什么。生产迁移时，这张表就是“旧配置 → 新配置”的对照底稿。

实际做迁移时，不要试图“两种体系同时生效”：先按表格把旧配置逐条翻译成目标体系，写入目标体系后先验证、再停用旧体系，最后清理旧文件。这个顺序和第一季“多网络管理器共存”那篇讲的接管原则完全一致——**先让新的接管并验证，再拆旧的**。

另外提一句 BusyBox ifupdown：它常在嵌入式系统里出现，接口风格与 ifupdown 类似，但功能更少、hook 和高级字段支持也有限。遇到 `busybox ifup`，不要默认它具备完整 ifupdown 的能力，排障时先确认实现是哪一个。

## 9. 常见故障现象与根因对应

| 现象 | 最可能的根因 |
|---|---|
| `/etc/network/interfaces` 改了不生效 | 该设备并未由 ifupdown 管理，或没执行 `ifdown/ifup` |
| ifcfg 文件改了不生效 | NetworkManager 未 reload/up，或旧 `network` 服务已停用 |
| 重启后地址丢失 | ifupdown 少了 `auto`，或 ifcfg 少了 `ONBOOT=yes`，或配置写错了位置 |
| `netplan apply` 报错或行为不对 | YAML 语法错误，或 `renderer` 与实际安装的后端不匹配 |
| bond0 建出来了但成员没加入 | 成员关系写错了位置：不同体系成员关系的位置不同 |
| 运行态正确，但 `ip` 和配置对不上 | 多个管理器同时在操作这张网卡，配置与运行态分属两套体系 |
| 多个 YAML 同时存在，配置被“吃掉” | Netplan 合并时后读文件覆盖了前读文件 |

## 10. 版本与发行版差异

- **ifupdown** 主要存在于 Debian/Ubuntu 传统环境；Debian 自 9（Stretch）起对新装系统默认启用可预测接口名，但 `/etc/network/interfaces` 仍是核心入口。Ubuntu 桌面/云镜像多数已默认切到 Netplan，`interfaces` 可能只剩 `lo`。
- **ifupdown2** 是 ifupdown 的增强实现，支持 `ifreload -a` 在不完全 down/up 的情况下重载配置，更适合需要“在线重载”的场景；不要把它和传统 ifupdown 的 hook 行为混为一谈。
- **ifcfg / network-scripts** 在 RHEL 7 是主力；RHEL 8 默认用 NetworkManager，但保留了 ifcfg 读取能力；RHEL 9 已移除旧 `network` 服务，新增配置应优先用 `nmcli` 或 keyfile。
- **Netplan** 从 Ubuntu 18.04 起引入、20.04 起成为云镜像/桌面默认；Debian 也提供 `netplan.io` 包但非默认。不同版本对 YAML `version: 2` 的字段支持略有差异，升级系统后建议先 `netplan generate` 验证一遍再 `apply`。

一句话生产结论：**先确定“谁在读、怎么激活”，再谈“我该怎么改”。** 传统体系最大的风险不是语法，而是“你改的那份配置，根本没被当前生效的管理器读取”。

## 11. 你现在应该能回答

1. `auto` 和 `allow-hotplug` 在语义上有什么区别？什么时候该用哪一个？
2. 为什么说 `ifup` / `ifdown` 是“一次性脚本执行器”，而不是持续状态服务？
3. ifcfg 里的 `BOOTPROTO`、`ONBOOT`、`DEVICE`、`TYPE=Bond` 分别回答什么问题？
4. 为什么说 Netplan 不是网络管理器？`renderer` 决定了什么？
5. `netplan generate` 和 `netplan apply` 分别做了什么？排障时为什么先看 `/run/systemd/network/` 下的渲染产物？
6. ifupdown、ifcfg、systemd-networkd、Netplan 四种体系里，Bond 的成员关系分别写在哪里？
7. 面对“改了配置却不生效”，你应该按什么顺序判断？

如果你对其中任何一条还答不上来，建议回到对应章节再读一遍。控制面这一模块到这里就收束了：你已经能看到同一台主机上不同体系如何描述、激活同一套内核对象。

## 12. 下一篇预告

下一篇进入第三模块“网卡与二层”，从《网卡、驱动与 ethtool：从设备到链路状态》开始。控制面讲的是“谁来把配置写进内核”，下一篇要回答的是更底层的问题：一张网卡在内核里到底是什么、驱动和硬件分别负责什么，以及用 `ip -d link` 和 `ethtool` 如何判断它是否健康。

---
title: Debian 服务器有线与无线网卡热备方案：NetworkManager + 浮动 IP
published: 2026-12-25
description: 将无线网卡作为有线网卡备份，提高家庭服务器可靠性
image: /images/posts/Baltic Sea from Kolobrzeg.jpg
category: 技术
tags:
  - 技术
  - AI生成
  - 实机测试
  - 软件
draft: false
---


# Debian 服务器有线与无线网卡热备方案：NetworkManager + 浮动 IP

## 1. 项目背景

将家里旧电脑作为服务器使用时，有时会遇到网线松动导致掉线的情况，这里给出一种用无线网卡作为备份，并且当有线网络可用时可以自动恢复有线连接的方案。

为了提高网络连接的可靠性，可以利用服务器已有的无线网卡作为备用链路，实现以下功能：

- 正常情况下优先使用有线网络。
- 有线网络断开时自动切换至无线网络。
- 有线网络恢复后自动切回。
- 对外提供统一的 IP 地址，无需修改客户端访问地址。
- 支持开机自启和异常重启。
- 尽量不影响已有 Docker、FRP、SSH 等服务。

本方案采用 **NetworkManager + Route Metric + Floating IP + systemd** 实现，不依赖路由器支持链路聚合或 VRRP。

## 2. 环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Debian 13，其他使用 NetworkManager 的 Linux 发行版可参考 |
| 网络管理工具 | NetworkManager |
| 网络设备 | 有线网卡、无线网卡各一张 |
| 网络环境 | 两张网卡位于同一个可互通的二层网络 |
| 服务管理工具 | systemd |
| 辅助工具 | iproute2、iputils-arping |
| 有线路由 Metric | 100 |
| 无线路由 Metric | 600 |

本文涉及的设备名称、连接名称及 IP 地址均已进行脱敏，部署时请根据实际环境替换对应变量。

## 3. 方案原理

### 3.1 路由优先级（Route Metric）

有线网卡与无线网卡同时保持连接，分别配置不同的路由 Metric。

Metric 越小，路由优先级越高。

正常情况下系统优先通过有线网卡发送数据。当有线路由失效后，系统使用无线网卡的默认路由。

### 3.2 浮动 IP（Floating IP / VIP）

两张网卡具有不同的 MAC 地址，通常会分别获取独立的 DHCP 地址。

仅配置路由优先级，无法保证服务器对外访问 IP 不变。因此额外设置一个浮动 IP，由后台服务根据链路状态将其分配给当前使用的网卡。

| 网络状态 | 浮动 IP 所在位置 |
| --- | --- |
| 有线正常 | 有线网卡 |
| 有线断开、无线正常 | 无线网卡 |
| 有线恢复 | 有线网卡 |
| 两张网卡均不可用 | 暂时移除浮动 IP |

切换后通过 Gratuitous ARP 主动通知局域网设备更新 IP 与 MAC 地址的对应关系。

### 3.3 自动故障切换服务

利用 Bash 脚本定期检查网卡的物理链路与默认路由状态，完成浮动 IP 的迁移。

通过 systemd 实现开机自启、异常重启和日志管理。

## 4. NetworkManager 配置

### 4.1 检查网络管理方式

```plain
systemctl is-active NetworkManager systemd-networkd networking

nmcli device status

nmcli connection show
```

确认物理网卡由 NetworkManager 管理。

### 4.2 定义环境变量

根据实际环境修改以下变量，并在当前 Shell 中执行：

```plain
WIRED_IF="YOUR_WIRED_INTERFACE"
WIFI_IF="YOUR_WIFI_INTERFACE"

WIRED_CONN="YOUR_WIRED_CONNECTION"
WIFI_CONN="YOUR_WIFI_CONNECTION"

WIFI_SSID="YOUR_WIFI_SSID"
VIP="YOUR_FLOATING_IP"
```

变量说明：

| 变量 | 含义 |
| --- | --- |
| WIRED_IF | 有线网卡名称 |
| WIFI_IF | 无线网卡名称 |
| WIRED_CONN | 有线网络连接名称 |
| WIFI_CONN | 无线网络连接名称 |
| WIFI_SSID | 无线网络 SSID |
| VIP | 统一对外访问的浮动 IPv4 地址 |

### 4.3 连接无线网络

```plain
sudo nmcli device wifi rescan ifname "$WIFI_IF"

nmcli device wifi list ifname "$WIFI_IF"

sudo nmcli --ask device wifi connect "$WIFI_SSID" \
    ifname "$WIFI_IF" name "$WIFI_CONN"
```

### 4.4 设置路由优先级

有线网卡：

```plain
sudo nmcli connection modify "$WIRED_CONN" \
    ipv4.route-metric 100 \
    ipv6.route-metric 100 \
    connection.autoconnect yes
```

无线网卡：

```plain
sudo nmcli connection modify "$WIFI_CONN" \
    ipv4.route-metric 600 \
    ipv6.route-metric 600 \
    connection.autoconnect yes
```

应用配置：

```plain
sudo nmcli device reapply "$WIRED_IF"
sudo nmcli device reapply "$WIFI_IF"
```

检查默认路由：

```plain
ip -4 route show default
```

应当存在两条默认路由，且有线 Metric 小于无线 Metric。

### 4.5 关闭无线网卡节能（可选）

```plain
sudo nmcli connection modify "$WIFI_CONN" \
    802-11-wireless.powersave 2
```

该属性可能不支持通过 `nmcli device reapply` 在线应用。

可以直接关闭当前无线网卡的节能功能：

```plain
sudo apt install iw

sudo iw dev "$WIFI_IF" set power_save off
```

检查状态：

```plain
iw dev "$WIFI_IF" get power_save
```

持久化配置将在无线连接重新激活时生效。

## 5. 处理双网卡 ARP 混乱

当 Linux 的两张网卡位于同一个子网时，默认 ARP 响应机制可能导致一张网卡响应另一张网卡 IP 的 ARP 请求，这种现象称为 ARP Flux。

首先设置物理网卡的 ARP 行为：

```plain
sudo sysctl -w "net.ipv4.conf.${WIRED_IF}.arp_ignore=1"
sudo sysctl -w "net.ipv4.conf.${WIFI_IF}.arp_ignore=1"

sudo sysctl -w "net.ipv4.conf.${WIRED_IF}.arp_announce=2"
sudo sysctl -w "net.ipv4.conf.${WIFI_IF}.arp_announce=2"
```

参数说明：

| 参数 | 作用 |
| --- | --- |
| arp_ignore=1 | 仅响应配置在接收网卡上的目标 IP |
| arp_announce=2 | 发起 ARP 请求时优先选择当前出口网卡的合适地址 |

创建持久化配置：

```plain
sudo tee /etc/sysctl.d/99-dual-nic-arp.conf > /dev/null <<EOF
net.ipv4.conf.${WIRED_IF}.arp_ignore=1
net.ipv4.conf.${WIFI_IF}.arp_ignore=1
net.ipv4.conf.${WIRED_IF}.arp_announce=2
net.ipv4.conf.${WIFI_IF}.arp_announce=2
EOF
```

应用配置：

```plain
sudo sysctl -p /etc/sysctl.d/99-dual-nic-arp.conf
```

安装 ARP 工具：

```plain
sudo apt install iputils-arping
```

本方案仅修改物理网卡的 ARP 参数，不修改 Docker 虚拟网卡。

## 6. 准备浮动 IP

浮动 IP 必须满足以下条件：

- 位于服务器所在局域网内。
- 未被其他设备占用。
- 不会被 DHCP 服务器重新分配。
- 不存在阻止 IP 在不同 MAC 地址之间迁移的强制绑定策略。

如果希望将服务器原有 IP 作为浮动 IP，需要先解除原来的地址分配关系，将其排除在 DHCP 分配池之外，并让网卡获取其他独立地址。

重新激活有线连接：

```plain
sudo nmcli connection down "$WIRED_CONN"
sudo nmcli connection up "$WIRED_CONN"
```

注意：应当在服务器本机终端或其他可靠的管理链路上执行，避免 SSH 连接中断。

确认地址配置：

```plain
ip -4 -br addr
```

检测是否存在地址冲突：

```plain
sudo arping -D -I "$WIRED_IF" -c 3 "$VIP"
```

ARP 检测只能判断当前是否有其他设备响应，不能代替 DHCP 地址排除配置。

## 7. 创建浮动 IP 自动切换脚本

创建文件：

```plain
sudo nano /usr/local/sbin/vip-failover.sh
```

完整代码如下，使用前需要修改开头的三个配置参数。

```plain
#!/bin/bash

set -euo pipefail

# =============================
# Configuration
# =============================

PRIMARY="YOUR_WIRED_INTERFACE"
BACKUP="YOUR_WIFI_INTERFACE"
VIP="YOUR_FLOATING_IP"
CIDR="${VIP}/32"

# =============================
# Functions
# =============================

# 检查网卡是否具备物理链路和默认路由
is_ready() {
    [[ "$(cat "/sys/class/net/$1/carrier" 2>/dev/null || true)" == "1" ]] &&
    ip -4 route show default dev "$1" |
        awk '$1 == "default" && $0 !~ /linkdown/ {
            ready=1
        } END {exit !ready}'
}

# 检查网卡是否持有浮动 IP
has_vip() {
    ip -4 -o addr show dev "$1" |
        awk -v cidr="$CIDR" '$4 == cidr {
            found=1
        } END {exit !found}'
}

# 移除浮动 IP
remove_vip() {
    if has_vip "$1"; then
        ip addr del "$CIDR" dev "$1"
    fi
}

# 服务停止时清理浮动 IP
cleanup() {
    remove_vip "$PRIMARY" || true
    remove_vip "$BACKUP" || true
}

trap 'cleanup; exit 0' TERM INT

# =============================
# Main loop
# =============================

echo "VIP failover started: $VIP"

while true; do

    # 检查浮动 IP 是否与已有地址冲突
    if ip -4 -o addr show | awk \
        -v vip="$VIP" -v cidr="$CIDR" \
        -v p="$PRIMARY" -v b="$BACKUP" '
        {
            split($4, a, "/")
            if (a[1] == vip &&
                ($4 != cidr || ($2 != p && $2 != b)))
                conflict=1
        }
        END {exit !conflict}
    '; then
        echo "ERROR: VIP conflicts with an existing local address"
        exit 1
    fi

    # 优先选择有线网卡
    if is_ready "$PRIMARY"; then
        TARGET="$PRIMARY"
        OTHER="$BACKUP"

    elif is_ready "$BACKUP"; then
        TARGET="$BACKUP"
        OTHER="$PRIMARY"

    else
        cleanup
        sleep 1
        continue
    fi

    # 移除另一张网卡上的浮动 IP
    remove_vip "$OTHER"

    # 将浮动 IP 添加到目标网卡
    if ! has_vip "$TARGET"; then
        ip addr add "$CIDR" dev "$TARGET"

        echo "$(date '+%F %T') VIP switched to $TARGET"

        # 广播新的 IP-MAC 对应关系
        arping -U -I "$TARGET" -c 3 "$VIP" || true
    fi

    sleep 1
done
```

使用 `/32` 添加浮动 IPv4 地址，以避免额外创建整个局域网网段的路由。

赋予脚本执行权限：

```plain
sudo chmod +x /usr/local/sbin/vip-failover.sh
```

检查脚本语法：

```plain
bash -n /usr/local/sbin/vip-failover.sh
```

## 8. 配置 systemd 服务

创建服务文件：

```plain
sudo nano /etc/systemd/system/vip-failover.service
```

写入：

```plain
[Unit]
Description=Network Floating IP Failover
Wants=NetworkManager.service
After=NetworkManager.service

[Service]
Type=simple
ExecStart=/usr/local/sbin/vip-failover.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

加载配置并启用服务：

```plain
sudo systemctl daemon-reload
sudo systemctl enable --now vip-failover.service
```

检查服务状态：

```plain
systemctl status vip-failover.service
```

正常情况下服务状态为：

```plain
Active: active (running)
```

实时查看日志：

```plain
journalctl -u vip-failover.service -f
```

## 9. 故障切换测试

在客户端持续 Ping 浮动 IP。

Windows：

```plain
ping -t YOUR_FLOATING_IP
```

Linux：

```plain
ping "$VIP"
```

在服务器端监控网卡地址：

```plain
watch -n 1 'ip -4 -br addr'
```

依次进行以下测试：

- 正常连接网线。
- 拔掉网线。
- 等待无线网卡接管。
- 重新插入网线。
- 等待有线网卡接管。
- 重启服务器，验证自动启动。

预期行为是浮动 IP 始终由当前可用的主用网卡持有，客户端访问地址无需改变。

同时需要测试 SSH、Docker Web 服务和 FRP 公网服务是否能够在切换后正常访问。

## 10. 常见问题

### 10.1 服务不断重启

如果服务日志出现：

```plain
ERROR: VIP conflicts with an existing local address
```

说明浮动 IP 仍然被本机已有网络配置占用。

这是脚本的安全保护机制，旨在避免重复分配 IP 地址。

解决方法：

1. 停止服务。
2. 检查当前 IP 地址。
3. 解除浮动 IP 原有的 DHCP 分配关系。
4. 确保浮动 IP 未被其他设备占用。
5. 重新启动服务。

```plain
sudo systemctl stop vip-failover.service

ip -4 -br addr

sudo systemctl start vip-failover.service
```

不要直接删除脚本中的冲突保护机制。

### 10.2 路由器显示的设备 IP 与实际地址不一致

可能是 ARP Flux，也可能是路由器设备列表缓存未及时更新。

应优先以服务器本机实际网卡配置为准：

```plain
nmcli -f GENERAL.DEVICE,GENERAL.HWADDR,IP4.ADDRESS \
    device show "$WIRED_IF"

nmcli -f GENERAL.DEVICE,GENERAL.HWADDR,IP4.ADDRESS \
    device show "$WIFI_IF"
```

### 10.3 拔线后正在使用的 SSH 连接中断

浮动 IP 能够保持服务器访问地址不变，但不能保证所有 TCP 连接完全无感迁移。

切换期间可能产生短暂丢包，部分连接可能需要重新建立。

### 10.4 停用方案

```plain
sudo systemctl disable --now vip-failover.service
```

停止服务时脚本会清理浮动 IP，原有 NetworkManager 网络配置仍然保留。

## 11. 方案的优缺点

### 优点

- 不需要额外购买网络设备。
- 不依赖路由器支持链路聚合或 VRRP。
- 兼容普通有线网卡和无线网卡。
- 保持统一的局域网访问地址。
- 不需要重构 Docker 网络。
- 支持开机启动与异常重启。
- 配置简单，便于自行维护和扩展。

### 局限性

- 要求两张网卡处于同一个可互通的二层网络。
- 需要安全地保留浮动 IP，避免 DHCP 地址冲突。
- 不保证 TCP 连接完全无损切换。
- 当前版本主要根据物理链路状态和默认路由判断故障。
- 如果网线接触不良，但网卡仍然报告链路正常，可能无法触发切换。
- 不能解决路由器故障、宽带故障等共同上游网络故障。
- 浮动 IP 主要用于统一入站访问地址，不强制所有主动出站连接使用该 IP。

## 12. 后续优化方向

- 增加网关连通性检测，实现逻辑链路故障识别。
- 增加连续检测阈值和回切延迟，避免网络反复抖动。
- 通过 Netlink 或 NetworkManager Dispatcher 实现事件驱动检测，减少轮询。
- 增加链路状态、切换次数和故障持续时间等监控指标。
- 将运行状态接入服务器监控面板。

## 13. 总结

本方案将网络出口选择与服务器访问地址解耦：

- **NetworkManager：** 负责物理网络连接和路由优先级。
- **Floating IP：** 负责统一局域网访问地址。
- **Bash：** 负责检测链路状态和执行故障切换。
- **systemd：** 负责服务生命周期管理。
- **Gratuitous ARP：** 负责通知其他设备更新地址映射。

通过在现有网络架构上增加一个轻量级服务，可以实现无需手动更换访问地址的有线与无线网络热备，适用于家庭服务器、小型实验室服务器等场景。

目前已完成基础部署，长期稳定性以及异常网络状态下的可靠性仍需进一步验证。

Photo by DmitroCzegovets via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Baltic_Sea_from_Kolobrzeg.jpg), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0)

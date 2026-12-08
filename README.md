# Virtual Desktop 串流：局域网配置与排障指南

> 本指南只涵盖**官方正版 Virtual Desktop** 的安装、局域网要求和通用 Windows 排障方法。
> 不包含任何破解补丁、盗版安装包或绕过软件授权的内容。请通过官方渠道购买并使用 Virtual Desktop。

## 1. 适用场景

- 头显：Meta Quest / Quest 2 / Quest 3 / Quest Pro 等
- 电脑：Windows 10 / 11
- 目标：头显端 Virtual Desktop 能发现并连接电脑

## 2. 网络拓扑要求

Virtual Desktop 的电脑发现依赖**局域网广播**，因此：

1. **电脑和头显必须在同一个网段**
   - 例如电脑 `192.168.31.119/24`，头显 `192.168.31.17/24`
   - 推荐把电脑用网线接到头显所连 Wi‑Fi 的同一台路由器 LAN 口
2. 头显优先连 **5GHz Wi‑Fi**，信号强度建议好于 -70 dBm
3. 不要使用：
   - 访客网络（Guest Wi‑Fi）
   - 路由器 AP 隔离 / 无线隔离
   - 不同网段且没有路由的设备（例如电脑 `192.168.1.x`、头显 `192.168.31.x` 还互不通）

## 3. 官方安装与账号

1. 在头显商店购买并安装 Virtual Desktop
2. 在电脑上安装官方 Streamer：
   - 官网：<https://www.vrdesktop.net/>
   - 安装后保持 `VirtualDesktop.Service.exe` 服务运行（启动类型：自动）
3. 打开 Streamer，按提示添加与头显端一致的账号

## 4. 验证网络连通性

在电脑命令提示符：

```cmd
ipconfig
```

记下电脑的 IPv4 地址。

在头显端查看 Wi‑Fi 设置里的 IP 地址，确认与电脑同网段。

电脑侧测试（把地址换成头显 IP）：

```cmd
ping 192.168.31.17
```

如果电脑能 ping 通头显、头显也能 ping 通电脑，说明二层网络正常。

## 5. Windows 防火墙

确认“Virtual Desktop Streamer”的入站规则已启用。若需要从 headset 侧 ping 电脑做排查，可用**管理员 CMD**放行 ICMP：

```cmd
netsh advfirewall firewall add rule name="Allow ICMPv4 Echo In" dir=in action=allow protocol=icmpv4:8,any
```

出现“确定。”即成功。

## 6. 开机自动启动 Streamer

Streamer 主程序默认可能不会开机自启。可在用户启动文件夹添加脚本：

路径：

```text
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup
```

新建文件 `VirtualDesktop Streamer.cmd`，内容：

```bat
@echo off
start "" "C:\Program Files\Virtual Desktop Streamer\VirtualDesktop.Streamer.exe"
```

这样每次登录 Windows 后 Streamer 会自动运行。

## 7. 常见排障清单

| 现象 | 检查 |
| --- | --- |
| 头显搜不到电脑 | 是否同网段；是否开了访客网络/AP 隔离；Streamer 是否运行 |
| 头显能搜到但连不上 | 防火墙；账号是否正确；电脑是否休眠 |
| 重启后又要重弄 | 启动文件夹脚本是否还在；电脑 DHCP 地址是否变化（建议在路由器做 DHCP 静态分配） |
| 速度慢/延迟高 | 头显是否连 5GHz；电脑是否用网线；距离和干扰 |

## 8. 说明

本仓库仅记录通用的网络配置和排障经验。使用 Virtual Desktop 请遵守其许可协议，勿在仓库中上传任何盗版软件、序列号、破解补丁或绕过授权的代码。

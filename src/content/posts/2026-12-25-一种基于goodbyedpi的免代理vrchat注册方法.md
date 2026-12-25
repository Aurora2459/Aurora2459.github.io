---
title: 一种基于GoodbyeDPI的免代理VRChat注册方法
published: 2026-12-25
description: 使用GoodbyeDPI在不使用代理的情况下注册VRChat账号
image: /images/posts/pasted-image-1798207886048.png
category: 技术
tags:
  - 软件
  - AI生成
  - 技术
  - 待优化
draft: false
---

注册 VRChat 时，我遇到了两个问题。关闭代理，浏览器连注册页都打不开。开启代理，网页可以打开，注册却无法完成。

这次在 Windows 上用 GoodbyeDPI 配合 hosts，最终让 Chrome 在关闭代理的情况下完成注册。

> **最后实测时间为 2026 年 8 月 24 日凌晨（北京时间），** 使用 GoodbyeDPI v0.2.2

先关闭代理和 VPN，重新打开 [VRChat 官网](https://vrchat.com/)，从官网进入注册页。如果页面已经能正常加载，只在提交表单时出现错误，可以跳过本文的网络设置，按页面提示排查注册问题。

## 1. 记下打不开的域名

看浏览器地址栏，只取网址中 `https://` 后、下一个斜杠前的部分。例如，网址是 `https://vrchat.com/home/register`，就只记下 `vrchat.com`。如果跳转后显示了其他域名，以实际打不开的页面为准。

## 2. 下载并准备工具

1. 打开 [GoodbyeDPI v0.2.2 发布页](https://github.com/ValdikSS/GoodbyeDPI/releases/tag/0.2.2)，在 Assets 下下载打包好的程序压缩包，跳过标有 Source code 的源码包。
2. 右键压缩包，选择“全部解压”。使用常见的 Intel 或 AMD 64 位 Windows 电脑时，打开解压后的 `x86_64` 文件夹，确认里面有 `goodbyedpi.exe`。
3. 在资源管理器中开启“显示文件扩展名”。在程序旁边新建文本文档，命名为 `target.txt`，注意避免保存成 `target.txt.txt`。
4. 用记事本打开它，填入第一步记下的域名，每行一个，保存。以主站为例，整个文件只需一行。

```text
vrchat.com
```

## 3. 启动工具并测试

在放有 `goodbyedpi.exe` 的文件夹中，按 `Ctrl + L` 选中地址栏，再按 `Ctrl + C` 复制文件夹路径。

在开始菜单搜索 PowerShell，右键选择“以管理员身份运行”。把下面引号里的文字替换成刚复制的路径，保留引号，按回车。

```powershell
Set-Location "在这里粘贴文件夹路径"
```

再复制下面这条命令，按回车运行。

```powershell
.\goodbyedpi.exe -f 2 -e 2 --auto-ttl --reverse-frag --max-payload 2000 --blacklist target.txt
```

保持窗口打开，完全退出 Chrome 后重新启动，再从官网进入注册页。**如果页面已经能正常打开，就不用修改 hosts。** 如果浏览器提示证书异常，停止操作，不要忽略警告或填写账号信息。

## 4. 仍然打不开时，测试并临时指定网站地址

实测成功时还用到了 hosts。这个文件能让 Windows 把某个域名临时指向指定的服务器地址。为减少不必要的系统改动，这里把它放在最后。

保持上一步的程序运行，另开一个 PowerShell 窗口。以下以 `vrchat.com` 为例，如果第一步记下的域名不同，先修改第一行。

```powershell
$site = "vrchat.com"
Resolve-DnsName $site -Type A | Select-Object -ExpandProperty IPAddress
```

如果查到了多个地址，每次选一个，替换下面第一行引号里的文字。第二行只对这一次测试指定地址，不会修改系统设置。

```powershell
$ip = "在这里粘贴一个查到的地址"
curl.exe --noproxy "*" --connect-timeout 8 --max-time 15 --resolve "${site}:443:${ip}" -sS -o NUL -w "HTTP %{http_code}\n" "https://${site}/"
```

- 出现 `HTTP 200`，说明该地址能返回首页，可以继续下一步。
- 出现 `301` 或 `302`，说明网站要求跳转，跳转后的域名还需要单独确认。
- 如果超时、连接重置或显示 `HTTP 000`，换下一个地址测试。没有可用结果就先停在这里，不要把未经验证的地址写入 hosts。

找到可用地址后，在开始菜单搜索“记事本”，右键选择“以管理员身份运行”。按 `Ctrl + O`，在文件名一栏粘贴以下路径并打开。

```text
C:\Windows\System32\drivers\etc\hosts
```

先把原文件复制一份留作备份。保留原内容，在末尾另起一行，按“地址、空格、域名”的顺序填写。下面是格式示意，需把左侧文字替换为刚才通过测试的地址。

```text
通过测试的地址 vrchat.com
```

保存后，在 PowerShell 中运行以下命令，再完全退出并重新打开 Chrome 测试。

```powershell
ipconfig /flushdns
```

## 5. 用完后恢复设置

回到运行 GoodbyeDPI 的窗口，按 `Ctrl + C` 停止程序。如果改过 hosts，用管理员权限重新打开文件，只删除本次添加的那一行，保存并再次运行 `ipconfig /flushdns`。网站以后可能更换节点，长期固定旧地址反而可能导致访问失败。

# 技术复盘

## 为什么先固定 IP，再比较两次 HTTPS 请求？

浏览器打开 HTTPS 页面通常要经过域名解析、TCP 建连、TLS 握手和 HTTP 请求。只看到“连接失败”，很难判断问题发生在哪一步。

当时选取同一个可达 IP，逐步改变测试条件，得到了以下结果。

| 测试条件 | 观察结果 | 能说明什么 |
| --- | --- | --- |
| 测试目标 IP 的 TCP 443 端口 | 连接成功 | 该地址的 TCP 连接可以建立 |
| 直接用 IP 发起 HTTPS 请求，诊断时跳过证书校验 | HTTP 403 | 对端完成了 TLS 握手并返回 HTTP 响应 |
| 用 curl 的 `--resolve` 固定到同一 IP，保留目标域名 | 连接重置 | 改变请求中的域名相关信息后，连接表现发生变化 |
| 固定可达 IP，启用 GoodbyeDPI | curl 返回 HTTP 200，Chrome 仍失败 | 需要进一步比较两个客户端发出的数据 |

直接访问 IP 得到的 403 可能来自服务器的默认站点。它只能说明这个地址上有服务响应，无法证明目标域名对应的站点工作正常。

## 为什么怀疑 TLS 握手受到干扰？

多个网站可以共用同一个 IP。客户端通常会在 TLS 握手的第一条消息 ClientHello 中，通过 SNI 告诉服务器要访问的域名。未使用 ECH 等保护机制时，链路上的设备也可能读到这个域名。

当时的抓包记录显示，TCP 三次握手正常完成。客户端发出 ClientHello 约 10 毫秒后，连续收到了多个要求重置连接的 RST 和 RST/ACK 包。随后，抓包中又出现了来自服务器方向的 ACK。

重置发生在 HTTP 请求发出之前。结合固定 IP 后的对照测试，**链路中的设备识别了 ClientHello 中的域名并注入重置包**，是与现象相符的一种解释。仅凭客户端一侧的抓包，无法确认具体由哪台设备触发，也无法证明 SNI 是唯一判断条件。

## 为什么 curl 已经返回 200，Chrome 仍然打不开？

这次排查的关键是比较两个客户端发出的 TCP 数据段。GoodbyeDPI 会按负载大小筛选要处理的数据包。当时 Chrome 发送的首个携带 ClientHello 的 TCP 数据段恰好超过了默认上限。

| 比较项 | TCP 负载大小 |
| --- | ---: |
| 当时版本默认的处理上限 | 1200 字节 |
| Chrome 实测首段 | 约 1256 字节 |
| 调整后的处理上限 | 2000 字节 |

Chrome 的首段比默认上限大约多了 **56 字节**，因此可能被工具跳过。把 `--max-payload` 提高到 `2000` 后，Chrome 恢复了直连。

这里的 `2000` 控制工具检查哪些数据包。它不会把浏览器发出的包改成 2000 字节，也无需修改网卡 MTU。换一个浏览器版本或网络环境，实际分段大小都可能发生变化。

## 如何区分各项设置的作用？

- **hosts** 决定域名解析到哪个 IP。它可以固定测试节点，但不会改变浏览器请求的域名。
- **`--blacklist target.txt`** 用域名列表限定处理范围。这里的 blacklist 指需要应用处理规则的域名列表。
- **`-f 2` 和 `-e 2`** 分别设置 HTTP 与 HTTPS 的分段参数。本次 HTTPS 排查主要关注 `-e`。
- **`--reverse-frag`** 调整分段的发送顺序。
- **`--auto-ttl`** 启用自动估算 TTL 的机制，用于控制构造的数据包在链路上传播的距离。
- **`--max-payload 2000`** 提高工具处理的负载大小上限，是本次从 curl 可用到 Chrome 也能访问时调整的关键参数。

这次没有逐项关闭其他参数做对照，因此只能确认整套配置在当时有效。遇到类似情况，最有用的对照是让两个客户端连接同一地址，确认失败发生在哪个阶段，再检查工具的处理范围是否覆盖了实际发出的数据段。

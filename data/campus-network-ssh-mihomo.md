# 从校园网 Timeout 到正常访问：SSH + Mihomo 代理方案部署记录

> 记录一次校园网代理连接故障的解决过程，介绍如何将 Mihomo 部署在 Debian 云服务器上，再利用 SSH -L 将服务器代理端口转发到本地，完成 Windows、macOS 和 Codex 的代理配置。

**更新时间：** 2026-11-29  
**技术栈：** Debian 12 / Mihomo / OpenSSH / PowerShell  
**服务器配置：** 2核2G / 40GB 磁盘 / 200Mbps 峰值带宽

## 一、问题背景：校园网为什么访问不了 Google 和 ChatGPT？

最近在学校使用电脑时，遇到了一个比较典型的网络问题。

使用 Clash 连接代理节点，访问 Google Scholar、ChatGPT 等网站时，经常出现：

- Connection Timeout
- TLS Handshake Timeout
- Connection Reset

比较奇怪的是，切换到手机个人热点后，同一台电脑、同一份 Clash 配置、同一个节点又可以正常使用。

### 1. 为什么 SSH 隧道可以正常使用？

我实际测试了另一种方案：

在一台云服务器上运行 Mihomo，然后从本地电脑通过 SSH 建立端口转发。

测试结果：

- 校园网直接使用 Clash：经常 Timeout。
- 手机热点直接使用 Clash：正常。
- 校园网使用 SSH 隧道连接云服务器：Google、ChatGPT 可以正常访问。

这套方案改变了代理节点连接的发起位置。

原来的连接方式是：

~~~text
本地电脑
   |
   v
Clash 客户端
   |
   v
机场代理节点
   |
   v
目标网站
~~~

调整后的连接方式：

~~~text
本地电脑
   |
   v
SSH 加密隧道
   |
   v
云服务器
   |
   v
Mihomo
   |
   v
机场代理节点
   |
   v
目标网站
~~~

校园网只需要连接自己的云服务器 SSH 端口，后续代理节点的连接由云服务器完成。

## 二、整体架构：SSH + Mihomo

这套方案由两个核心组件组成：

- **OpenSSH：** 负责本地电脑与云服务器之间的加密连接和端口转发。
- **Mihomo：** 负责接收代理请求、匹配规则并选择实际出口节点。

整体架构：

~~~text
┌─────────────────────────────┐
│        本地电脑              │
│                             │
│  Google Scholar             │
│  ChatGPT                    │
│  Codex Desktop              │
│                             │
│  Windows / macOS 系统代理    │
│          │                  │
│          ▼                  │
│    127.0.0.1:7890           │
└──────────┬──────────────────┘
           │
           │ SSH 加密连接
           │ TCP 22
           ▼
┌─────────────────────────────┐
│       云服务器 Debian 12     │
│                             │
│       SSH Server            │
│          │                  │
│          ▼                  │
│    127.0.0.1:7890           │
│          │                  │
│          ▼                  │
│        Mihomo               │
│          │                  │
│          ▼                  │
│      代理策略组             │
└──────────┬──────────────────┘
           │
           ▼
      订阅代理节点
           │
           ▼
   Google / OpenAI / GPT
~~~

整个连接过程可以分成五步：

1. 本地浏览器或应用向 127.0.0.1:7890 发起代理请求。
2. SSH 客户端接收本地端口连接。
3. SSH 将连接通过加密通道发送到云服务器。
4. 服务器 SSH 服务端连接本机 Mihomo 的 127.0.0.1:7890。
5. Mihomo 根据规则选择代理节点，向目标网站转发请求。

其中，SSH 的 -L 参数负责本地端口转发。

这意味着校园网不需要直接连接机场节点服务器，机场节点的连接由云服务器发起。

## 三、服务器环境准备

本次使用的服务器配置：

| 项目 | 配置 |
|---|---|
| 云服务商 | 阿里云 |
| CPU | 2核 |
| 内存 | 2GB |
| 磁盘 | 40GB |
| 带宽 | 200Mbps 峰值 |
| 系统 | Debian 12 Bookworm |
| 架构 | x86_64 |

### 1. 安装基础工具

SSH 登录服务器：

~~~bash
ssh root@服务器公网IP
~~~

更新软件包：

~~~bash
apt update && apt upgrade -y
~~~

安装常用工具：

~~~bash
apt install -y curl wget vim htop git
~~~

### 2. 安装 Mihomo

Mihomo 是 Clash Meta 的后续项目，可以作为服务器端代理内核使用。

官方项目：

[https://github.com/MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)

根据服务器架构下载对应的 Linux amd64 版本，将程序放到：

~~~text
/opt/mihomo/mihomo
~~~

配置文件放到：

~~~text
/etc/mihomo/config.yaml
~~~

给执行文件添加权限：

~~~bash
chmod +x /opt/mihomo/mihomo
~~~

检查版本：

~~~bash
/opt/mihomo/mihomo -v
~~~

### 3. 配置 Mihomo 代理入口

编辑配置文件：

~~~bash
vim /etc/mihomo/config.yaml
~~~

需要关注以下配置：

~~~yaml
mixed-port: 7890

allow-lan: false

bind-address: '*'

mode: rule

log-level: info

external-controller: 127.0.0.1:9090
~~~

这些配置的作用：

| 配置 | 作用 |
|---|---|
| mixed-port | 同时接收 HTTP 和 SOCKS5 代理请求 |
| allow-lan | 不允许局域网设备直接访问代理 |
| bind-address | 指定代理监听地址 |
| mode | 使用规则模式 |
| external-controller | 本地 Mihomo 管理接口 |

以上是需要核对的基础配置片段，应合并到已有订阅配置中，保留原有的 proxies、proxy-groups、rules 和 DNS 配置。

Mihomo 官方文档：

- [代理端口配置](https://wiki.metacubex.one/config/inbound/port/)
- [基础配置](https://wiki.metacubex.one/config/general/)

### 4. 配置 systemd 开机启动

创建服务文件：

~~~bash
cat >/etc/systemd/system/mihomo.service <<'EOF'
[Unit]
Description=mihomo
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/opt/mihomo/mihomo -d /etc/mihomo
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
~~~

加载服务并启动：

~~~bash
systemctl daemon-reload
systemctl enable --now mihomo
~~~

检查运行状态：

~~~bash
systemctl status mihomo
~~~

检查端口：

~~~bash
ss -lntp | grep -E ':(7890|9090)\b'
~~~

预期可以看到本机监听地址：

~~~text
127.0.0.1:7890
127.0.0.1:9090
~~~

7890 是代理入口，9090 是 Mihomo 管理接口。两者都只供服务器本机访问。

### 5. 测试服务器出口

在服务器上执行：

~~~bash
curl -x http://127.0.0.1:7890 -sS https://ipinfo.io/ip
~~~

返回代理出口 IP，说明 Mihomo 已经可以转发请求。

再测试 OpenAI：

~~~bash
curl -x http://127.0.0.1:7890 \
  -sS -o /dev/null \
  -w 'HTTP %{http_code}\n' \
  https://api.openai.com/v1/models
~~~

如果返回 HTTP 401，说明请求已经到达 OpenAI API，只是没有提供 API Key。

至此，服务器端代理已经具备使用条件。

## 四、配置 Mihomo 代理策略

服务器有了 Mihomo 还不够，还需要确认代理规则和节点选择正确。

例如：

- Google Scholar 相关域名走代理策略组。
- OpenAI、ChatGPT 相关域名走 AI 策略组。
- 其他需要代理的域名走默认代理组。

如果现有规则没有覆盖这些域名，可以在规则列表中添加：

~~~yaml
rules:
  - DOMAIN-SUFFIX,google.com,🚀节点选择
  - DOMAIN-SUFFIX,googleusercontent.com,🚀节点选择
  - DOMAIN-SUFFIX,gstatic.com,🚀节点选择
  - DOMAIN-SUFFIX,openai.com,🤖AI网站
  - DOMAIN-SUFFIX,chatgpt.com,🤖AI网站
  - MATCH,🐟漏网之鱼
~~~

规则按照从上到下的顺序匹配，新增规则应放在兜底规则 MATCH 之前。

节点选择方面，可以使用固定节点，也可以配置自动测速策略组。

我自己的使用方式是把 AI 网站、节点选择和漏网之鱼等相关策略组切换到同一个经过实测的稳定节点。

这样本地电脑只需要连接服务器，不必再管理机场订阅和节点选择。

## 五、Windows 配置 SSH 隧道

服务器端完成后，就可以开始配置 Windows。

### 1. 准备 SSH 密钥

Windows 10/11 通常自带 OpenSSH 客户端。

检查：

~~~powershell
ssh -V
~~~

如果还没有密钥，可以生成 Ed25519 密钥：

~~~powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\windows_codex" -C "windows-codex"
~~~

生成两个文件：

~~~text
C:\Users\用户名\.ssh\windows_codex
C:\Users\用户名\.ssh\windows_codex.pub
~~~

其中：

- windows_codex 是私钥，保存在 Windows 本地。
- windows_codex.pub 是公钥，添加到服务器的 /root/.ssh/authorized_keys。

服务器设置权限：

~~~bash
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
~~~

测试密钥登录：

~~~powershell
ssh -i "$env:USERPROFILE\.ssh\windows_codex" -o IdentitiesOnly=yes root@服务器公网IP
~~~

能够直接登录服务器，说明密钥认证已经配置成功。

### 2. 建立 SSH 本地端口转发

退出服务器，在 Windows PowerShell 中执行：

~~~powershell
ssh.exe -i "$env:USERPROFILE\.ssh\windows_codex" -o IdentitiesOnly=yes -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -N -L 127.0.0.1:7890:127.0.0.1:7890 root@服务器公网IP
~~~

重点理解这一段：

~~~text
-L 127.0.0.1:7890:127.0.0.1:7890
~~~

它由四个部分组成：

| 参数 | 含义 |
|---|---|
| 第一个 127.0.0.1 | Windows 本地监听地址 |
| 第一个 7890 | Windows 本地代理端口 |
| 第二个 127.0.0.1 | 服务器侧目标地址 |
| 第二个 7890 | 服务器 Mihomo 端口 |

也就是说：

~~~text
Windows 127.0.0.1:7890
          |
          | SSH
          |
服务器 127.0.0.1:7890
          |
        Mihomo
~~~

其中：

- -N 表示不执行远程命令。
- ServerAliveInterval=30 每 30 秒发送保活消息。
- ServerAliveCountMax=3 连续三次保活失败后断开。
- ExitOnForwardFailure=yes 本地端口转发建立失败时退出。

保持 PowerShell 窗口运行，隧道就会持续工作。

### 3. 验证 Windows 本地代理

另开一个 PowerShell：

~~~powershell
curl.exe -x http://127.0.0.1:7890 https://ipinfo.io/ip
~~~

如果返回服务器代理节点的出口 IP，说明 SSH 转发和服务器端 Mihomo 已经连通。

继续测试：

~~~powershell
curl.exe -x http://127.0.0.1:7890 -I https://scholar.google.com
~~~

~~~powershell
curl.exe -x http://127.0.0.1:7890 -sS -o NUL -w "HTTP %{http_code}\n" https://api.openai.com/v1/models
~~~

如果 OpenAI 返回 401，说明网络已经到达 API 服务。

## 六、让 Windows Codex 和浏览器使用代理

SSH 隧道建立后，本地已经存在一个 HTTP/SOCKS5 混合代理入口：

~~~text
127.0.0.1:7890
~~~

接下来需要让 Windows 应用使用这个入口。

### 1. 设置 Windows 系统代理

PowerShell 执行：

~~~powershell
$reg = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings"

Set-ItemProperty $reg ProxyEnable 1

Set-ItemProperty $reg ProxyServer "127.0.0.1:7890"

Set-ItemProperty $reg ProxyOverride "<local>;localhost;127.*"
~~~

这样，支持 Windows 系统代理的浏览器和应用就可以使用 SSH 隧道。

### 2. 设置代理环境变量

部分命令行程序和桌面应用会读取环境变量：

~~~powershell
[Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://127.0.0.1:7890", "User")

[Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:7890", "User")

[Environment]::SetEnvironmentVariable("ALL_PROXY", "socks5h://127.0.0.1:7890", "User")

[Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1,::1", "User")
~~~

设置完成后，完全退出 Codex 桌面端，再重新启动。

浏览器可以直接使用 Windows 系统代理。

### 3. 关闭系统代理

需要恢复直连时：

~~~powershell
$reg = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings"

Set-ItemProperty $reg ProxyEnable 0
~~~

然后在 SSH 隧道窗口按 Ctrl+C，结束隧道。

## 七、macOS 配置方法

macOS 同样支持 SSH 本地端口转发。

建立隧道：

~~~bash
ssh -i ~/.ssh/mac.pem -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -N -L 127.0.0.1:7890:127.0.0.1:7890 root@服务器公网IP
~~~

查看当前网络服务：

~~~bash
networksetup -listallnetworkservices
~~~

假设当前使用 Wi-Fi，设置系统代理：

~~~bash
networksetup -setwebproxy "Wi-Fi" 127.0.0.1 7890

networksetup -setsecurewebproxy "Wi-Fi" 127.0.0.1 7890

networksetup -setsocksfirewallproxy "Wi-Fi" 127.0.0.1 7890
~~~

为了让新启动的 GUI 应用也能读取代理环境变量：

~~~bash
launchctl setenv HTTP_PROXY http://127.0.0.1:7890

launchctl setenv HTTPS_PROXY http://127.0.0.1:7890

launchctl setenv ALL_PROXY socks5h://127.0.0.1:7890
~~~

完全退出并重新打开 Codex。

关闭代理：

~~~bash
networksetup -setwebproxystate "Wi-Fi" off

networksetup -setsecurewebproxystate "Wi-Fi" off

networksetup -setsocksfirewallproxystate "Wi-Fi" off
~~~

## 八、常见问题排查

### 1. SSH 提示 Permission denied (publickey)

检查：

- Windows 私钥路径是否正确。
- 对应公钥是否已经添加到服务器 /root/.ssh/authorized_keys。
- /root/.ssh 是否为 700 权限。
- authorized_keys 是否为 600 权限。
- SSH 服务是否启用了公钥认证。

### 2. SSH 提示 Address already in use

说明 Windows 本地 7890 端口已经被其他程序占用。

可以先关闭本地 Clash，或者把本地端口改成 17890：

~~~powershell
ssh.exe -i "$env:USERPROFILE\.ssh\windows_codex" -N -L 127.0.0.1:17890:127.0.0.1:7890 root@服务器公网IP
~~~

此时 Windows 系统代理也要改成：

~~~text
127.0.0.1:17890
~~~

服务器端仍然使用 7890。

### 3. SSH 提示 channel open failed: Connection refused

通常说明服务器 SSH 服务已经连接成功，但 SSH 无法连接服务器上的目标端口。

检查：

~~~bash
systemctl status mihomo

ss -lntp | grep 7890
~~~

确保 Mihomo 正在运行，并监听服务器本机的 7890 端口。

### 4. 隧道已经建立，但 Google 仍然无法打开

先检查出口 IP：

~~~powershell
curl.exe -x http://127.0.0.1:7890 https://ipinfo.io/ip
~~~

如果出口 IP 正常，再检查 Mihomo 的代理组和规则。

尤其要确认 Google Scholar 和 OpenAI 对应域名是否被路由到正确的代理组。

可以查看服务器日志：

~~~bash
journalctl -u mihomo -f
~~~

也可以通过 Mihomo 的本地控制接口查看当前策略组选择。

### 5. 为什么有些应用还是不能使用？

SSH -L 只转发 TCP 连接。

浏览器通过 HTTP/HTTPS 代理访问网站时，可以正常使用这条隧道。直接使用 UDP 或者绕过系统代理的应用，不会自动进入 SSH 隧道。

因此，这套方案适合以浏览器、Codex 和其他支持 HTTP/SOCKS 代理的 TCP 应用为主的使用场景。

## 九、成本：如何低成本获得一台云服务器？

本次使用的服务器配置：

- 2 核 CPU
- 2GB 内存
- 40GB 磁盘
- 200Mbps 峰值带宽
- Debian 12

如果是在校大学生，可以关注阿里云高校学生专属优惠：

[阿里云高校学生专属权益](https://www.aliyun.com/benefit/select/gaoxiao)

学生完成认证后，可以根据活动规则领取 300 元抵扣金，也可以查看学生专区的云服务器优惠。

## 十、总结

这次实际部署下来，整个方案可以概括为：

~~~text
本地电脑
   |
   | HTTP / SOCKS5
   |
127.0.0.1:7890
   |
   | SSH -L 加密转发
   |
Debian 12 云服务器
   |
   | Mihomo
   |
代理节点
   |
Google Scholar / ChatGPT
~~~

这套方案有几个比较明显的优点：

- 不需要在本地安装和维护复杂的 TUN 路由。
- Mihomo 的订阅和节点配置统一保存在服务器。
- Windows 和 macOS 都可以通过 SSH 接入。
- 代理入口只监听本机，不需要把 7890 暴露到公网。
- 一台低配置服务器还可以同时承担个人网站、Linux 学习和开发测试等任务。

对经常需要使用 Google Scholar、ChatGPT 和其他在线研究工具的学生来说，这是一种值得研究的低成本网络架构。

**核心思路就是：本地负责建立 SSH 隧道，服务器负责运行 Mihomo，代理出口统一由服务器管理。**

---

## 参考资料

- [OpenSSH 官方手册：SSH 本地端口转发](https://man.openbsd.org/ssh)
- [Mihomo 官方文档：代理端口](https://wiki.metacubex.one/config/inbound/port/)
- [Mihomo 官方文档：基础配置](https://wiki.metacubex.one/config/general/)
- [阿里云高校学生专属权益](https://www.aliyun.com/benefit/select/gaoxiao)

*本文基于个人校园网环境和 Debian 12 服务器的实际部署过程整理。*
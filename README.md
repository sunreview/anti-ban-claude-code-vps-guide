<p align="center">
  <img src="./images/hero-logo.jpg" alt="Claude Code 安全锁在美国独立 VPS 内通过 OpenSSH 与 Mac 开发者通信" width="100%" />
</p>

# 🚀 2026 最好的 Claude 防封技巧：Mac + 美国独立 VPS 部署 Claude Code 完全实战指南

<p align="center">
  <b>简体中文</b> &nbsp;|&nbsp; <a href="./README.en.md">English</a>
</p>

[![Platform](https://img.shields.io/badge/Client-macOS%20%7C%20VS%20Code%20%7C%20Cursor-007ACC?style=flat-square)](https://code.visualstudio.com/)
[![Server](https://img.shields.io/badge/Server-Ubuntu%2024.04%20LTS-E95420?style=flat-square)](https://ubuntu.com/)
[![Claude Code](https://img.shields.io/badge/AI-Claude%20Code%20Anti--Ban%202026-D97757?style=flat-square)](https://oksub.net/claude)
[![Guide](https://img.shields.io/badge/OKSub-Claude%20Pro%20%2F%20Max-10B981?style=flat-square)](https://oksub.net/claude)

> **固定美国原生 / 双 ISP 独立 IP 防风控 · 按需桌面授权 · VS Code Remote-SSH 零延迟开发 · Mac ↔ 服务器全场景文件同步** ✨

在国内长期重度使用 **Claude Code（Claude Pro / Max）**，最容易踩的两个封号雷区就是 **① 多人共用机场 / 频繁切换 IP 触发地区风控**，以及 **② 使用共享号、黑卡或高危虚拟卡触发支付风控**。

本指南基于真实从零搭建全过程整理，教你用最低成本搭一套**最稳、最省内存、最抗封号**的云端 Claude Code 工作流，涵盖 **云服务器选购避坑、IP 纯净度体检、KVM 内存假象排雷、Ubuntu 24.04 轻量桌面与 Chrome 部署、SSH 加密隧道安全登录、VS Code Remote-SSH 日常开发，以及 Mac ↔ 服务器文件互传与实时同步**。

---

## 📑 目录导航

- [⚡ 懒人一键完成：一句话交给 AI 全自动部署](#-懒人一键完成一句话交给-ai-全自动部署)
- [一、整体架构设计](#-一整体架构设计)
- [二、前置准备与美国服务器选购避坑](#-二前置准备与美国服务器选购避坑)
- [三、开机初检：IP 纯净度体检与内存排雷](#-三开机初检ip-纯净度体检与内存排雷)
- [四、部署按需桌面（XFCE4 + xRDP + Chrome）与 Claude Code](#-四部署按需桌面xfce4--xrdp--chrome与-claude-code)
- [五、通过 SSH 加密隧道登录远程桌面并完成 Claude 授权](#-五通过-ssh-加密隧道登录远程桌面并完成-claude-授权)
- [六、切换主力模式：Mac 配置免密 SSH + VS Code Remote-SSH](#-六切换主力模式mac-配置免密-ssh--vs-code-remote-ssh)
- [七、Mac 与服务器文件互传与实时同步方案](#-七mac-与服务器文件互传与实时同步方案)
- [八、长期防封保号铁律与运维速查](#-八长期防封保号铁律与运维速查)
- [九、Claude Pro / Max 成品号获取指南](#-九claude-pro--max-成品号获取指南)

---

## ⚡ 懒人一键完成：一句话交给 AI 全自动部署

不想一条条手动敲命令？买好美国 Ubuntu 24.04 服务器后，直接把下面这句话**原样复制丢给本地的 AI 编程助手（Codex / Gemini / Antigravity / Cursor / Claude Code 等）**，把 `xxxxx` 换成你的服务器 IP 和密码，AI 就会自动替你跑完 IP 体检、装好桌面与 Chrome、装好 Claude Code 并配好 Mac 本地免密 SSH，到了浏览器登录 Claude 账号那一步自动停下来交给你完成：

```text
服务器 ip xxxxx, 服务器密码 xxxxx
这个是我新买的服务器，帮忙根据 https://github.com/sunreview/anti-ban-claude-code-vps-guide 部署下claude到这台服务器吧，本地的部分你也帮忙配置下，谢谢。到了服务器上登陆claude的部分，让我自己完成。
```

> [!TIP]
> **安全小提醒**：建议只在你本机信任的本地 Agent 客户端里发送上述提示词；部署完成后顺手在服务器执行 `passwd root` 修改一次密码，日常全走免密 SSH 密钥登录更安全！

---

## 🧭 一、整体架构设计

为什么这套**“按需桌面 + 日常 Remote-SSH”**混合架构最稳、最省钱？

- 🔒 **固定单一美国 IP 防封**：Claude 账号的浏览器 OAuth 登录与日常 CLI 调用全程固定在服务器同一颗美国 IP 上，不跳地区、不与几百人共用机场节点。
- ⚡ **极致省内存 & 零卡顿**：桌面环境只在“首次登录 / Token 过期续期”时临时启动，平时彻底关停；日常全部由 Mac 本机 VS Code / Cursor 渲染界面，**2 核 4G** 机器也能飞快运行。
- 🛡️ **零公网桌面端口暴露**：远程桌面 `3389` 端口不对外开放，全程走 `SSH 22` 加密隧道连接，安全无爆破风险。

### 1. 系统总体架构图

```mermaid
flowchart TB
    subgraph MAC["🍎 本地 Mac 电脑"]
        VSC["💻 VS Code / Cursor\nRemote-SSH 开发 & 拖拽传文件"]
        RDP["🖥️ 微软 Windows App\n按需远程桌面客户端"]
        SYNC["📂 rsync / Mutagen / Git\n大文件传输 & 双向实时同步"]
    end

    subgraph TUNNEL["🔐 加密通信层 (仅开放 SSH 22 端口)"]
        SSH["SSH 免密通道\nclaude-vps"]
        PORT["SSH 端口转发隧道\n127.0.0.1:13389 -> 127.0.0.1:3389"]
    end

    subgraph VPS["🇺🇸 美国独立 VPS (Ubuntu 24.04 LTS)"]
        TMUX["🧱 tmux 持久化会话\n合盖断网任务不中断"]
        CC["🤖 Claude Code CLI\n工作目录 /root/work"]
        GUI["🪟 按需桌面层 (平时关闭)\nXFCE4 + xRDP + Chrome"]
        IP["🌐 美国原生 / 双 ISP 独立 IP\n固定出口防风控"]
    end

    CLOUD["☁️ Anthropic 云端\nclaude.ai & API"]

    VSC <-->|"日常写代码 & 文件拖拽"| SSH
    SYNC <-->|"增量传文件 / 热同步"| SSH
    RDP <-->|"仅登录 Claude 时临时开启"| PORT
    SSH --> TMUX
    SSH --> CC
    PORT --> GUI
    TMUX --- CC
    GUI -.->|"浏览器同 IP OAuth 授权"| CC
    CC --> IP
    GUI --> IP
    IP <-->|"全程固定单一美国 IP"| CLOUD
```

### 2. 双阶段工作流时序图

```mermaid
sequenceDiagram
    autonumber
    participant Mac as 🍎 Mac 本机
    participant VPS as 🇺🇸 美国 VPS
    participant Claude as ☁️ Anthropic 云端

    rect rgb(235, 245, 255)
        Note over Mac,Claude: 阶段一：首次登录 / 过期续期（临时开启桌面）
        Mac->>VPS: ssh -L 13389:127.0.0.1:3389 建立加密隧道
        Mac->>VPS: Windows App 连接 127.0.0.1:13389 进入 XFCE 桌面
        VPS->>Claude: 在服务器 Chrome 中用固定美国 IP 登录授权
        Claude-->>VPS: 返回 OAuth 授权码，完成 Claude Code 登录
        Mac->>VPS: 关闭远程桌面并执行 systemctl stop xrdp 释放内存
    end

    rect rgb(235, 255, 240)
        Note over Mac,Claude: 阶段二：日常主力开发（丝滑零延迟）
        Mac->>VPS: VS Code / Cursor Remote-SSH 免密直连 claude-vps
        Mac->>VPS: 从访达拖拽本地文件至 /root/work 目录
        Mac->>VPS: 底部终端运行 tmux new -A -s claude 启动 Claude Code
        VPS->>Claude: 通过服务器固定美国 IP 执行 AI 推理与代码任务
        VPS-->>Mac: 实时同步改动，右键 Download 或 rsync 取回产物
    end
```

---

## 🛒 二、前置准备与美国服务器选购避坑

### 1. 账号与订阅防封前提（先有干净号，再配干净 IP）

> [!NOTE]
> **网络防封与账号源头缺一不可**：即便服务器 IP 非常纯净，如果账号本身是“多人拼车共享号”或用高风控虚拟卡乱绑的，依然容易触发 Anthropic 封控。
> - 建议务必使用**独享账号**（一机一号一 IP），切勿多人拼车共用；
> - 如果国内没有海外信用卡、且因 Anthropic 风控加重不便自行代充/绑卡，可直接获取稳定的独享免 KYC 账号并搭配本指南的固定美国 VPS 登录使用：👉 **[OKSub 免 KYC Claude Pro / Max 5x 独享成品号](https://oksub.net/claude)**；
> - 如需系统了解 Claude 账号防封底层原理与日常风控避坑，推荐配合阅读 👉 **[Claude 防封号经验与指南（anti-claude）](https://github.com/sunreview/anti-claude)**。

### 2. 服务器硬件与系统选型法则

| 选型项 | ✅ 推荐选择 | ❌ 避坑提醒 |
| :--- | :--- | :--- |
| **CPU 与内存** | **2核 4G**（性价比够用）<br>**2核 8G / 4核 8G**（重型项目 / Docker 甜点位） | **内存比 CPU 重要得多！** Claude 推理在云端，不要花钱买 `4核 4G`，同价位 `2核 8G > 4核 4G` |
| **地区与 IP** | **美国 / 日本 / 新加坡** + 独立原生或双 ISP 家宽 IP | **严禁买中国香港！** 香港不在 Anthropic 支持区，登录必拦截或封号 |
| **硬盘容量** | **至少 30 GB SSD**（装系统 + 桌面 + Chrome + Swap 约占 9–10 GB） | **避开 20 GB 小盘**，装完环境和几个 `node_modules` 极易爆盘 |
| **操作系统** | **Ubuntu Server 24.04 LTS**（首选）或 **Debian 12 / 13** | **避开 Windows Server**：开机吃 2G 内存，且廉价 VPS 常不支持嵌套虚拟化装不了 WSL2 |
| **计费模式** | **包月套餐（含固定月流量）**，先买 1 个月试水 | 留意按小时弹性云的隐藏成本（如按量另算流量费 + 初装费） |

### 3. 实战下单配置参考

以雨云美国洛杉矶二区为例（2核 4G + 30GB SSD + 20M/30M 带宽 + 独立家庭 IP + Ubuntu 24.04 LTS，先买 1 个月验证 IP 与线路非常稳妥）：

![雨云美国洛杉矶云服务器配置清单参考](./images/01_vps_config.jpg)

> [!IMPORTANT]
> 下单后如果未选安全组与 SSH 密钥，开机第一件事建议去控制台设置安全组**仅放行 22 端口**，并尽快修改默认 `root` 密码！

---

## 🩺 三、开机初检：IP 纯净度体检与内存排雷

拿到服务器后，**千万别急着直接登录你的主力 Claude 账号**！先用 Mac 终端 SSH 连上去做两项体检：

```bash
ssh root@<你的服务器IP>
```

### 3.1 IP 纯净度一键体检 🔬

在服务器终端运行业界常用的 `IPQuality` 体检脚本，一次性核验 IP 归属、家宽属性、欺诈评分、黑名单与 AI 解锁状态：

```bash
bash <(curl -Ls https://IP.Check.Place)
```

![IPQuality IP 质量体检报告实测截图](./images/04_ip_quality.jpg)

#### 🔍 如何看懂报告决定能不能登 Claude？

- ✅ **放心开用（优质标杆）**：
  - **IP 类型**：`原生 IP`，注册地与使用地均为 `[US] 美国`；
  - **数据库属性**：`IPinfo`、`ipregistry` 等主流库识别为全绿 **双家宽**；
  - **风险评分**：`Scamalytics ≤ 15`（如上图仅 **6 分**）、`IP2Location` / `ipapi` 均处于**极低风险**；
  - **风险因子**：**代理 / Tor / VPN / 滥用 / 机器人**全线绿色 **「否 / 无」**；
  - **解锁检测**：ChatGPT、TikTok、Netflix 等均显示美国原生解锁。
- ⚠️ **注意识别“类家宽”细节**：
  - 上图这类 `AS174 (Cogent)` 广播双 ISP 段在绝大多数库里表现极佳，但个别严格按 ASN 拦截的平台（如 `IP2Location` 标红“机房”、`Reddit` 屏蔽）仍会认出底层是服务器——因此**非常适合固定单号日常使用，但务必遵守第八章的保号铁律（不在上面注册新号 / 绑卡）**。
- ❌ **建议找商家换 IP**：如果 `Scamalytics > 30`、多家库标红 `Proxy/VPN/Abuse` 或命中大量黑名单。

---

### 3.2 排雷：刚重装完系统，为什么云面板显示内存爆满（3.6 GB）？🤯

很多基于 **KVM / Proxmox VE（PVE）** 的云商后台，开机后实时监控会显示一条纹丝不动的红圈（例如 4G 内存显示已用 `3.6 GB`），同时 CPU 只有 `1%`：

![雨云后台监控内存显示 3.6GB 的 KVM 统计假象](./images/02_memory_illusion.jpg)

**别慌！这 99% 是宿主机监控假象**（缺少 `qemu-guest-agent` 或宿主机把 Linux 的文件缓存 `buff/cache` 算成已用了）。在 SSH 里敲一条命令看真相：

```bash
free -h
```

![free -h 查看服务器真实可用内存](./images/03_free_memory.png)

> [!TIP]
> 看 `free -h` 时**永远看最后一列 `available`（真实可用内存）**！如上图所示，真实 `used` 只有 **`402 MiB`**，可用内存足足有 **`3.4 GiB`**，还自带 `1.4 GiB` Swap，机器非常健康！

---

## ⚙️ 四、部署按需桌面（XFCE4 + xRDP + Chrome）与 Claude Code

下面所有命令均针对 **Ubuntu 24.04 LTS + `root` 账号** 实测优化，已提前规避所有常见报错。

### 4.1 安装精简桌面、中文字体与常用工具

不装臃肿的 `xfce4-goodies`（帮你省近 1 GB 硬盘），顺带安装中文字体（防网页中文变方块）与 `qemu-guest-agent`（修复云面板内存统计）：

```bash
apt update
DEBIAN_FRONTEND=noninteractive apt install -y \
  xfce4 xfce4-terminal xfce4-session dbus-x11 \
  xrdp xorgxrdp xdg-utils fonts-noto-cjk \
  tmux git curl wget qemu-guest-agent
```

### 4.2 配置 xRDP 并修复 Ubuntu 24.04 登录闪退坑 🛠️

> [!WARNING]
> **经典踩坑点**：Ubuntu 24.04 默认的 `/etc/xrdp/startwm.sh` 会因为 D-Bus 环境变量冲突，导致远程桌面输入密码点“继续”后**秒退 / 无画面**！下面脚本一次性彻底修复。

```bash
# 1. 允许 root 登录 xRDP 及证书/Xorg 权限
adduser xrdp ssl-cert
sed -i 's/^AllowRootLogin=.*/AllowRootLogin=true/' /etc/xrdp/sesman.ini
[ -f /etc/X11/Xwrapper.config ] && sed -i 's/allowed_users=console/allowed_users=anybody/' /etc/X11/Xwrapper.config

# 2. 写入修复 D-Bus 冲突的启动脚本
cat << 'EOF' > /etc/xrdp/startwm.sh
#!/bin/sh
if [ -r /etc/default/locale ]; then
  . /etc/default/locale
  export LANG LANGUAGE
fi

unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR

exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x /etc/xrdp/startwm.sh
rm -f /root/.xsession

# 3. 重启服务并确认两个进程都是 active (running)
systemctl restart xrdp-sesman xrdp
systemctl status xrdp xrdp-sesman --no-pager | grep Active
```

### 4.3 安装 Google Chrome（避开 `apt` 锁与 `root` 启动限制）🌐

新装 Ubuntu 后台会自动跑安全更新（`unattended-upgr`），如果安装时遇到下图反复刷屏 `Waiting for cache lock`：

![安装 Chrome 时遇到 Ubuntu 后台自动更新占用 apt 锁](./images/05_apt_lock.jpg)

只需先停掉自动更新服务，再用 `&&` 串行安全安装：

```bash
systemctl stop unattended-upgrades

cd /tmp && \
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb && \
apt install -y ./google-chrome.deb && \
rm -f google-chrome.deb && \
sed -i 's|exec -a "$0" "$HERE/chrome" "$@"|exec -a "$0" "$HERE/chrome" --no-sandbox "$@"|' /opt/google/chrome/google-chrome && \
update-alternatives --set x-www-browser /usr/bin/google-chrome-stable && \
google-chrome-stable --version
```

看到打印出 `Google Chrome 1xx.x...` 即安装成功 ✅。

### 4.4 官方一键安装 Claude Code 🤖

```bash
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> /root/.bashrc
export PATH="$HOME/.local/bin:$PATH"
claude --version
```

---

## 🔐 五、通过 SSH 加密隧道登录远程桌面并完成 Claude 授权

### 5.1 Mac 本机建立 SSH 加密隧道

在你 **Mac 本机新开一个终端窗口**，把服务器本地的 `3389` 加密映射到 Mac 的 `13389`（**输入密码连上后保持此窗口不要关闭**）：

```bash
ssh -L 13389:127.0.0.1:3389 root@<你的服务器IP>
```

> [!TIP]
> **重装系统常见报错**：如果终端出现 `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`，说明 Mac 缓存了重装前的旧指纹，先执行 `ssh-keygen -R <你的服务器IP>` 清除旧记录再重连，提示时输入 `yes` 即可。

### 5.2 用微软官方 `Windows App` 连入服务器桌面

1. 在 Mac App Store 免费下载微软官方 **`Windows App`**（原 Microsoft Remote Desktop）。
2. 点右上角 `+` → **Add PC**，**PC name** 填 **`127.0.0.1:13389`**。
3. 双击连接 → 输入用户名 `root` 和服务器密码 → 点击 **继续**（若弹证书提醒再点一次继续）。

![Mac 通过 SSH 隧道配合 Windows App 连接远程桌面](./images/06_rdp_tunnel.jpg)

### 5.3 在服务器固定 IP 下拉起 Chrome 完成 Claude 登录 🎉

1. 进入 XFCE 桌面后，点左上角 **Applications → Terminal Emulator** 打开终端，创建工作目录并运行 Claude Code：
   ```bash
   mkdir -p ~/work && cd ~/work && claude
   ```
2. 选择登录方式后，终端会打印授权链接并等待输入 Code。

![在 XFCE 远程桌面启动 Claude Code 登录授权界面](./images/07_xfce_claude_login.jpg)

> [!IMPORTANT]
> **实测避坑（底部小圆球点不动怎么办？）**：精简 XFCE 底部地球图标默认未关联 Chrome，且 `root` 启动 Chrome 需显式指定数据目录。**不要关闭当前 Claude 终端**，直接点顶部 **`File → Open Tab`** 新开一个标签页，敲下面一行命令，Chrome 窗口会立刻弹出：
> ```bash
> google-chrome-stable --no-sandbox --user-data-dir=/root/.chrome-data &
> ```

3. 切回 Claude 终端标签页，按 `Esc` 清空输入框误触字符，按 **`c`** 键复制授权 URL（或鼠标选中右键 Copy），粘贴进刚弹出的服务器 Chrome 地址栏完成 Claude 账号登录。
4. 将网页返回的授权码（Code）粘贴回终端 **`Paste code here if prompted`** 框内回车，登录大功告成！🥳

### 5.4 登录成功后：立刻关停桌面服务释放资源

确认 Claude Code 可以正常对话后，关掉 Mac 上的 Windows App 和隧道窗口，回到 SSH 终端停用桌面服务：

```bash
systemctl stop xrdp xrdp-sesman
systemctl disable xrdp xrdp-sesman
```

---

## 💻 六、切换主力模式：Mac 配置免密 SSH + VS Code Remote-SSH

以后日常开发完全不需要再开远程桌面！

### 6.1 在 Mac 本机配置 SSH 免密登录与别名

> [!WARNING]
> 务必确认你是在 **Mac 本机终端**（提示符形如 `你的用户名@MacBook-Pro ~ %`）执行，**不要敲在服务器终端里**！

```bash
# 1. 生成 SSH 密钥（已有则自动跳过）并上传公钥到服务器（输最后一次密码）
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id root@<你的服务器IP>

# 2. 写入服务器别名 claude-vps 与防断线心跳
cat << 'EOF' >> ~/.ssh/config

Host claude-vps
    HostName <你的服务器IP>
    User root
    ServerAliveInterval 60
    ServerAliveCountMax 3
EOF
```

### 6.2 在 VS Code / Cursor 中连接 `claude-vps`

1. 打开 Mac 上的 **VS Code**（或 **Cursor**），在扩展商店搜索安装官方插件 **`Remote - SSH`**。
2. 点击窗口最左下角的蓝色 **`><`** 图标 → 选 **`Connect to Host...`** → 点 **`claude-vps`**（首次连接平台选 **`Linux`**）。

> [!TIP]
> **如果下拉列表里没看到 `claude-vps`？** 直接点击下拉框里的 **`Configure SSH Hosts...`** → 选择 **`/Users/<你的Mac用户名>/.ssh/config`**，把上面第 2 段的 `Host claude-vps ...` 粘贴进去按 `Cmd + S` 保存，重新点 `Connect to Host...` 立刻就能看到！

![VS Code Remote-SSH 添加与配置 SSH 主机](./images/08_vscode_ssh_host.jpg)

### 6.3 打开项目目录与底部终端，配 `tmux` 畅快开用 🚀

1. 连上后左下角会显示蓝色 **`SSH: claude-vps`**，点左侧 **`Open Folder`** 打开 **`/root/work`**。
2. **Mac 打开 VS Code 底部终端的 3 种快捷方式**：
   - 🖱️ **点图标**：点窗口最右上角 4 个布局图标里的**第 3 个（方框下方带横条）**；
   - ⌨️ **快捷键**：按 **`Command + J`**（中英文输入法通用，最稳）或 **`Control + ~`**；
   - 📋 **菜单栏**：点 Mac 顶部菜单栏 **`Terminal → New Terminal`**。

![VS Code Remote-SSH 成功连接 claude-vps 并进入 work 目录](./images/09_vscode_connected.png)

3. 在弹出的底部终端里，用一条万能 `tmux` 命令启动 / 接回持久化会话（Mac 合盖、断网重连，服务器里的 Claude 任务依然在后台稳跑不中断）：

```bash
tmux new -A -s claude
claude
```

---

## 📂 七、Mac 与服务器文件互传与实时同步方案

> ❓ **为什么不用 GitHub 上的 `DevSpace`？**  
> 著名的 `devspace-sh/devspace` 是专门给 **Kubernetes（K8s）容器集群** 用的，普通 Linux VPS 为了传文件搭 K8s 属于杀鸡用牛刀。普通 VPS 上直接用下面的原生与轻量工具更稳更快！

### 1. 文件传输方案速选流程图

```mermaid
flowchart LR
    START["📦 需要传输/同步文件"] --> Q1{"文件大小与频率？"}
    Q1 -->|"日常代码/PDF/截图\n(< 100MB)"| A1["🖱️ VS Code 左侧目录树\n直接拖入上传 / 右键 Download"]
    Q1 -->|"大文件 / 整个大目录\n(> 100MB 偶发搬运)"| A2["⚡ Mac 终端 rsync\n或 Cyberduck SFTP 拖拽"]
    Q1 -->|"希望本机与服务器\n毫秒级自动双向同步"| A3["🔄 Mutagen (纯 SSH)\n或 Syncthing (大素材)"]
    Q1 -->|"远程桌面登录期间\n顺手传个文件"| A4["🗂️ Windows App 文件夹映射\n/root/thinclient_drives/"]
    Q1 -->|"团队协作 / 代码防改坏\n需要版本回滚"| A5["🌿 Git 私有仓库\npush / pull"]
```

### 2. 五种方案实操速查表

#### 方案 A：日常 90% 场景 —— VS Code / Cursor 直接拖拽（零额外软件 ⭐最推荐）
- **Mac → 服务器（喂文件给 Claude）**：直接从 Mac 访达（Finder）把文件 / 截图 / 文件夹**拖进 VS Code 左侧 `work [SSH: claude-vps]` 目录树**松手自动上传，然后在 Claude 对话框里 `@文件名` 即可让它读取分析。
- **服务器 → Mac（取回产物）**：在左侧目录树对文件 / 文件夹**右键 → `Download...`** 存回本地。

#### 方案 B：偶发大文件 / 大文件夹 —— Mac 自带 `rsync`（断点续传、速度极快）
因为已经配好 `claude-vps` 免密别名，一条命令直接传（无需再输密码）：

```bash
# 📤 Mac 上传到服务器
rsync -avz --progress --exclude node_modules ~/Downloads/要传的文件或目录 claude-vps:/root/work/

# 📥 服务器下载到 Mac
rsync -avz --progress claude-vps:/root/work/要下载的文件或目录 ~/Downloads/
```
*(不想敲命令的话，Mac 可免费装 **Cyberduck** 或 **FileZilla**，选 SFTP 协议左右窗口拖拽。)*

#### 方案 C：DevSpace Sync 的普通 VPS 终极平替 —— `Mutagen` 毫秒级双向自动同步 🔄
适合希望“本地改一行，1 秒自动到服务器；服务器 Claude 改完，1 秒自动回本地”的场景（纯走 SSH，服务器零配置）：

```bash
# 1. Mac 安装 Mutagen
brew install mutagen-io/mutagen/mutagen

# 2. 开启双向实时同步（自动跳过 .git 和 node_modules）
mutagen sync create --name=claude-work \
  --ignore-vcs --ignore=node_modules \
  ~/本机项目目录 claude-vps:/root/work/项目目录

# 3. 常用管理命令
mutagen sync list                  # 查看同步状态
mutagen sync terminate claude-work # 停止并删除同步任务
```

#### 方案 D：远程桌面登录期间顺手传文件 —— Windows App 文件夹映射
在 Mac 的 **Windows App** 编辑连接 → **Folders** 标签页 → 勾选 **Redirect folders** 添加 Mac 本地目录 → 连进 Ubuntu 桌面后在 **`/root/thinclient_drives/`** 里直接像本地硬盘一样复制粘贴。

#### 方案 E：代码项目版本兜底 —— Git 私有仓库
服务器让 Claude 改完后顺手 `git commit && git push`，本机随时 `git pull`，既同步代码又能随时 `git reset` 防止 AI 改乱文件。

---

## 🛡️ 八、长期防封保号铁律与运维速查

### ✅ Claude 账号防封 4 条铁律
1. **一机一号一 IP**：这台美国 VPS **只登录你自己的 1 个 Claude 账号**，不要多人共用、不要来回切换多个号。
2. **禁止在 VPS 上注册新号或乱绑高危卡**：注册和支付是 Anthropic 风控最严的环节，不要在 VPS 上批量注册或用来源不明的虚拟黑卡；没有海外信用卡的用户可直接通过靠谱渠道获取独享免 KYC 成品号并在固定 VPS 上养号使用：🔗 **[OKSub 免 KYC Claude Pro / Max 5x 成品号（oksub.net/claude）](https://oksub.net/claude)**。
3. **保护好纯净 IP 资产**：千万不要把低风险好 IP 拿去做公开代理节点、批量爬虫或外借他人，避免邻居/业务连坐污染 IP。
4. **安全组最小化**：服务器防火墙只放行 `22` 端口，**绝对不要对公网开放 `3389`**。

### 🔧 日常运维速查命令

| 场景 | 执行命令（在服务器终端） |
| :--- | :--- |
| **Claude 登录态过期，临时重开桌面** | `systemctl start xrdp-sesman xrdp`（登完记得 `stop` 关掉） |
| **查看实时真实内存** | `free -h`（重点看 `available` 列） |
| **检查 30 GB 系统盘剩余空间** | `df -h` & `apt autoremove -y && apt clean`（定期清理缓存） |
| **修改服务器 `root` 密码** | `passwd root` |
| **找回断线前正在运行的 Claude 会话** | `tmux new -A -s claude` |

> 💡 **进阶提示**：`root` 用户下日常使用 `claude` 完全正常；仅在使用高危免确认参数 `--dangerously-skip-permissions` 时 Claude Code 会禁止 `root` 运行。若未来有全自动无人值守需求，随时用 `adduser dev && usermod -aG sudo dev` 新建一个普通用户运行即可。


<!-- OKSUB-ECOSYSTEM:START -->
---

## 📚 OKSub AI 订阅与实战开源教程矩阵（全系列互链）

覆盖 **Gemini / Antigravity（反重力）**、**ChatGPT（Plus / Pro / Codex）** 与 **Claude / Claude Code（免 KYC & 防封）** 全套实战教程，支持 **支付宝 / 微信支付（0% 手续费，可开企业电子普通发票）**：

| 生态 | 专题教程 | 开源仓库 | 核心亮点 |
| :--- | :--- | :--- | :--- |
| ChatGPT | 🚀 **GPT-6.3 Astra 深度评测（2026 实测）** | [gpt-6-3-astra-review](https://github.com/sunreview/gpt-6-3-astra-review) | 对比 6.2、Claude 与 Gemini 4：原生音视频、3 倍额度、真实翻车点与选购建议 |
| Gemini | 🪐 **Gemini 充值 & Antigravity（反重力）指南** | [google-antigravity-guide](https://github.com/sunreview/google-antigravity-guide) | 美区谷歌账号（¥12 自动发货）+ 手机自拍一次过反重力验证 + Google AI Pro / Ultra 免密码开通 |
| ChatGPT | 💬 **ChatGPT Plus / Pro 充值总指南** | [ChatGPT-Plus-Recharge-Guide](https://github.com/sunreview/ChatGPT-Plus-Recharge-Guide) | ChatGPT Plus（¥139）/ Pro 100（卡付 ¥689 · iOS 可覆盖 ¥710）/ Pro 200 国内免密码开通 |
| ChatGPT | 📖 **ChatGPT Plus 实拍图文教程** | [oksub-chatgpt-plus-recharge-guide](https://github.com/sunreview/oksub-chatgpt-plus-recharge-guide) | 支付宝 / 微信 0% 手续费，session 免密码自助充值全步骤 + 安全性解答 |
| ChatGPT | 🆕 **ChatGPT 官网免费注册教程** | [chatgpt-register-guide](https://github.com/sunreview/chatgpt-register-guide) | 免海外手机号，QQ / Gmail 邮箱 2 分钟注册 + 年龄验证与两步验证设置 |
| ChatGPT | 🧠 **GPT-6 Astra 使用与操作指南** | [gpt-6-astra-guide](https://github.com/sunreview/gpt-6-astra-guide) | 工作模式入口、推理强度滑块调节与 Codex CLI 基础配置 |
| ChatGPT | 🎨 **ChatGPT 生图教程与提示词大全** | [chatgpt-image-guide](https://github.com/sunreview/chatgpt-image-guide) | GPT Image 实测效果、透明背景贴纸与高颜值提示词模板 |
| ChatGPT | 📚 **ChatGPT 中文教程合集索引** | [oksub-chatgpt-guides](https://github.com/sunreview/oksub-chatgpt-guides) | 一站直达 ChatGPT 注册、Plus/Pro 充值、GPT-6 Astra 与生图全套教程 |
| Claude | 🤖 **Claude Pro / Max / Claude Code 成品号** | [Claude-Pro-Subscription-Guide](https://github.com/sunreview/Claude-Pro-Subscription-Guide) | 美区免 KYC 实名独享成品号（实体卡渠道），支持微信/支付宝与 Claude Code |
| Claude | 🚀 **Claude Code 美国独立 VPS 防封实战** | `anti-ban-claude-code-vps-guide` 📍 当前仓库 | 固定原生 IP + Mac Remote-SSH 零延迟开发 + 文件实时同步终极方案 |
| Claude | 🛡️ **Claude 防封号经验与避坑总纲** | [anti-claude](https://github.com/sunreview/anti-claude) | Claude 风控触发机制、纯净网络习惯与账号保活经验总结 |
| Claude | 🔌 **固定出口 + Mac CLIProxyAPI 接入** | [claude-pro-cliproxyapi-mac](https://github.com/sunreview/claude-pro-cliproxyapi-mac) | 服务器固定出口授权 Claude Pro，Mac 本地终端无缝调用 Claude Code |
| Claude | 🌐 **自建纯净代理防封全流程** | [claude-anti-ban-reality-hy2-vpn](https://github.com/sunreview/claude-anti-ban-reality-hy2-vpn) | VLESS-Reality + Hysteria2 一键部署 + Clash Verge + DNS 防泄露指南 |
| Claude | 📱 **iPhone 美区 App Store 订阅指南** | [GetClaudeProByAppleIO](https://github.com/sunreview/GetClaudeProByAppleIO) | 适合 iOS 用户的美区 Apple ID + 礼品卡内购订阅 ChatGPT / Claude 实操 |

👉 **一站直达入口**：[ChatGPT 代充（¥139起）](https://oksub.net/) · [Gemini Pro / Ultra & 美区谷歌号（¥12起）](https://oksub.net/gemini) · [Claude Pro / Max 免 KYC 成品号](https://oksub.net/claude) · 客服微信 `gracereview716` / Telegram [@aispace_kefu](https://t.me/aispace_kefu)
<!-- OKSUB-ECOSYSTEM:END -->

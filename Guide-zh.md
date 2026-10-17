# Shroudly：使用指南

**Shroudly** 是一款免费、开源的桌面应用，适用于 Windows、macOS 和 Linux，可以打开被网络审查封锁的网站和应用。它不是 VPN：中间没有服务器，不需要账号，也没有任何需要配置的东西。关闭它之后，你的电脑会和原来完全一样。

## Shroudly 的作用

大多数网络过滤系统通过读取每个连接的第一个数据包来决定封锁什么。这个数据包里带有你要打开的网站名称（TLS 的“SNI”或 HTTP 的“Host”）。Shroudly 在你自己的电脑上运行一个小型代理，以过滤系统无法识别的形式发送这个首个数据包，而真正的网站收到的内容丝毫不变。许多过滤系统还会用虚假地址回应域名查询（DNS）；Shroudly 通过加密 DNS 查询域名，这些虚假应答就不会再传到你这里。

- **你的流量仍然直接发往真正的网站**。数据不经过任何其他人的服务器，所以速度不受影响。
- **它会自己找出有效的方法**。对于每个被封锁的网站，Shroudly 会逐一尝试各种方法，使用有效的那一种并记住它。
- **它会自己解决能解决的问题**。当 Shroudly 发现是什么在阻碍连接时（Discord 或 Roblox 在你的网络上被封锁、某个程序没有经过它而卡住、某个网站需要高级模式），它会开启所需的功能，并用一行文字告诉你。你不需要去设置里找任何东西。
- **未被封锁的连接会原样放行，不做任何改动**。
- **它不会留下任何永久性更改**。保护开启期间，Shroudly 会把系统代理指向自己；当你停止保护、退出程序、注销，甚至它意外崩溃时，原来的设置都会恢复。

## 它做不到什么

- **它不会隐藏你的 IP 地址**。Shroudly 不是 VPN。如果某项服务出于自身规定或制裁，自行拒绝来自你所在国家的用户，那么它仍然会拒绝你。当网站本身拒绝你时，Shroudly 会告诉你，免得你一直白白尝试。
- **它无法访问被直接封锁的地址**。如果网络封锁的是网站的 IP 地址本身，而不是它的名称，那么只有 VPN 或类似的隧道才能连通。

## 下载与安装

以下链接始终会下载最新版本：

| 系统 | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 或更高版本** | [安装程序 (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [安装程序 (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 或更高版本** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **任何 Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows**：运行安装程序。如果 Windows 警告此应用来自未知发布者，请选择**更多信息 → 仍要运行**。
- **macOS**：打开 `.dmg`，把 Shroudly 拖进“应用程序”文件夹。如果 macOS 不让打开，先尝试打开一次，然后前往**系统设置 → 隐私与安全性**，选择**仍要打开**。
- **Debian / Ubuntu**：`sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch**：`sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL**：`sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE**：`sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage**：`chmod +x Shroudly-*.AppImage`，然后运行它。

Linux 需要 glibc 2.28 或更高版本（Debian 10、Ubuntu 18.04、Fedora 29 或更新版本）。除高级模式外，无需管理员权限。

**更新会自动安装**。Shroudly 会在启动时以及每隔半小时检查一次新版本，在后台下载，并在下次重新启动时安装。如果有游戏或 Discord 通话正在经由 Shroudly 进行，它会等到它们都关闭后再安装。

## 首次启动

1. 打开 Shroudly，点击**启动保护**。
2. 打开之前被封锁的网站。第一次时，Shroudly 可能需要一点时间来找到你的网络所需的方法；之后，网站会立即打开。
3. 如果 Shroudly 显示一行简短的文字，说它开启或重启了某样东西，那就是解决办法：无需再做任何事。
4. 要停止时，点击**停止保护**。一切都会恢复原样。

关闭窗口后，Shroudly 会继续在后台运行，并在通知区域（macOS 上为菜单栏）显示图标。它会记住你是否让保护保持开启，因此重启后会恢复到相同的状态。**登录时启动**会让它随电脑一起启动。

## 设置

- **语言**：应用默认跟随系统语言，也可以在这里更改。
- **自动模式**：自动为每个被封锁的网站找到有效的方法。请保持开启。**绕过策略**是最先尝试的方法，一般很少需要更改。
- **DNS 防污染**：通过加密 DNS 查询域名，网络返回的虚假应答就不会传到你这里。请保持开启。
- **路由**：选择**所有网站（推荐）**，所有网站都会经过 Shroudly，被封锁的网站无需事先指定就能打开；未被封锁的网站会原样放行。选择**仅列表中的网站**，则只有列表中的网站会经过 Shroudly；该列表会自动保持更新，你也可以自己编写列表。
- **Discord 应用**（Windows、macOS）：Discord 应用在打开前会检查更新，而这项检查会忽略系统代理，所以在受过滤的网络上，Discord 可能会一直停在“正在检查更新”。此设置会在 Discord 的设置文件中添加一行，让 Discord 经过 Shroudly；关闭此设置会删除这一行。当 Discord 在你的网络上被封锁时，Shroudly 会自动开启此设置，并重启卡住的 Discord；已经能正常使用的 Discord 则不会被改动。
- **游戏和应用（Roblox）**（Windows、macOS）：有些程序会忽略系统代理，但会遵循 `HTTPS_PROXY` 设置，Roblox、Roblox Studio 以及它们的安装程序就是这样。此设置会让这些程序经过 Shroudly。当 Roblox 在你的网络上被封锁时，Shroudly 会自动开启此设置；如果 Roblox 客户端或安装程序是在没有经过它的情况下打开的，它会让其经由自己重新启动。Shroudly 绝不会关闭 Roblox Studio，因为里面可能有未保存的工作：如果 Shroudly 提示你，请保存工作，关闭 Studio 后再重新打开。
- **高级模式**（Windows x64、Linux）：适用于会跟踪整个连接、而不仅仅是查看连接开头的网络。它直接作用于数据包本身，因此也能覆盖那些忽略所有代理设置的程序。当某个网站需要它时，Shroudly 会先告诉你原因，然后自动开启它；电脑请求管理员权限时，请允许。关闭它或退出程序时，它会撤销所做的一切。
- 你亲手关闭的开关会保持关闭两周；两周之后，如果同样的问题再次出现，Shroudly 可能会重新开启它。
- **测试网站**：输入网站地址；Shroudly 会对它逐一尝试所有方法，并告诉你是什么在封锁它、哪种方法有效，或者是网站本身拒绝了你。
- **自动安装更新**、**显示通知**、**将我计入在线人数**（匿名统计正在运行的 Shroudly 数量；见“隐私”一节）、**最小化到托盘**和**在通知区域显示图标**：图标隐藏时，再次启动 Shroudly 即可打开它的窗口。
- **退出 Shroudly**：停止保护，并将所有设置恢复原样。

## 打不开时怎么办

请按顺序逐项检查；大多数问题都能在其中某一步解决。

1. **更新**。将**关于**页面上的版本与最新发布的版本进行比较。
2. **一次只用一个工具**。其他绕过工具和 VPN（GoodbyeDPI、zapret、SplitWire、WARP、各种 VPN 应用）会改动同样的连接或系统代理。Shroudly 发现这类工具时会写入**日志**。关闭其他工具，然后再次点击**启动保护**。
3. **保持保护开启**。每次停止再启动，都会中断已连接的应用。
4. **让 Shroudly 完成它的工作**。它会自动开启所需的功能，对 Discord、Roblox 和 Roblox Studio 也一样，并用一行文字告诉你。如果电脑为**高级模式**请求权限，请允许。如果 Shroudly 请你重新打开 Roblox Studio，请先保存你的工作。
5. **某个程序忽略所有代理设置**：开启**高级模式**（Windows x64、Linux）。如果该程序用到的域名在 DNS 中也被封锁，请把系统 DNS 改为加密 DNS，例如开启了 DNS over HTTPS 的 `1.1.1.1`。
6. **还是不行**：使用**测试网站**。它给出的结果会告诉你问题出在哪里。

## 消息的含义

| 消息 | 含义 |
|----|----|
| *此处被封锁，已用 … 打开* | 该网站在你的网络中被封锁，Shroudly 已找到能打开它的方法。无需任何操作。 |
| *Discord 在此网络上被封锁 …* / *Roblox 在此网络上被封锁 …* | Shroudly 已自动开启该应用所需的设置。无需任何操作。 |
| *Roblox 连不上 …* | Shroudly 已让 Roblox 经由自己重新启动。请重新加入你的游戏。 |
| *Roblox Studio 在 Shroudly 接管它的连接之前就已打开 …* | 请保存你的工作，关闭 Roblox Studio 后再重新打开。 |
| *… 在此网络上需要高级模式 …* | 电脑请求权限时，请允许。 |
| *用所有方法都打不开* | 所有方法都被拒绝了。在过滤如此深入的网络上，**高级模式**通常会有帮助。 |
| *能连上，随后被网络切断* | 网络允许连接开始，随后又将其切断。**高级模式**可能有帮助。如果网站的地址本身被封锁，只有 VPN 才能连通。 |
| *没有响应，但网站其余部分通过 Shroudly 正常工作* | 网站的其他部分都正常，只有其中一个地址（例如某个 API 或跟踪器）没有响应。这不是封锁，无需任何操作。 |
| *服务器自己拒绝了连接* | 拒绝连接的是网站本身，而不是网络。这不是封锁。 |
| *同时在运行：…* | 另一个绕过工具或 VPN 正在同时运行。请关闭其中一个。 |
| *另一个程序更改了系统代理* | 某个 VPN 或其他工具接管了系统代理。请关闭它，或点击将 Shroudly 重新设为系统代理的按钮。 |
| *此网络封锁了加密 DNS* | Shroudly 会自动继续尝试其他途径；在某条途径打通之前，部分网站可能会变慢。 |

## 隐私

Shroudly 不收集个人数据，也没有账号。它只会联系以下对象：

- **在线人数统计**：仅在开启了**将我计入在线人数**并且保护处于开启状态时进行；发送的是一个每次启动应用都会变化的随机数。不会保存任何地址或其他信息。
- **GitHub**：用于获取更新和被封锁网站列表。
- **加密 DNS 解析服务器**（如 Cloudflare、Google 和 Quad9）：在 **DNS 防污染**开启时用于查询域名。
- **Discord 的更新服务器**：仅在开启 **Discord 应用**时联系，询问的内容与 Discord 自己会询问的完全相同。
- **网站本身**：在你使用**测试网站**，或某个网站反复被切断时联系一次：向它的首页发送一次普通请求，以判断是不是网站本身拒绝了你。
- **Discord 或 Roblox**：仅在保护开启、且电脑上装有该应用时进行，最多每六小时一次：一次域名查询和一次与其服务器的连接，与应用自己会做的完全相同，用于判断你的网络是否封锁了它们。不会发送任何关于你的信息。

哪个被封锁的网站是用哪种方法打开的，只会记录在你的电脑上，保存时间有限，绝不会发送到任何地方。完整说明以及各项服务隐私政策的链接，请见 [README](https://github.com/umutxyp/Shroudly#privacy)。

## 报告问题

1. 确认你使用的是最新版本，并且没有其他绕过工具或 VPN 在运行。
2. 让问题重现，然后打开**日志**，复制从本次会话开始一直到问题出现之后的全部内容。
3. 在 <https://github.com/umutxyp/Shroudly/issues/new> 提交一个 issue。写明哪个网站或程序无法使用、你的操作系统和网络服务提供商，并粘贴日志。日志中包含你打开过的网站名称；不想分享的请删掉。

**安全问题**（任何可能危害用户的问题）请不要公开报告。请通过 <https://github.com/umutxyp/Shroudly/security/advisories/new> 私下报告。

## 安全与官方来源

Shroudly 只在本项目的 [Releases 页面](https://github.com/umutxyp/Shroudly/releases)和 <https://shroudly.codeshare.me> 上发布。每个版本都由 GitHub Actions 从公开的源代码构建，每个安装包在发布前都会在对应的系统上实际安装并启动一遍。切勿从其他任何地方下载 Shroudly。项目中的任何人都绝不会向你索要密码或令牌（token），也不会让你运行他们发来的文件。

## 关于

Shroudly 由 **[Codeshare](https://codeshare.me)**（Codeshare Technology Ltd）打造。Codeshare 为在线社区开发软件，并让其核心部分保持免费。开发者是 **[Umut Bayraktar](https://github.com/umutxyp)**。源代码采用 MIT 许可证。

它的引擎 `shroudly-core` 是用 C 语言从零写成的。它的方法借鉴了 GoodbyeDPI 和 zapret 背后的公开研究，并独立重新实现；它还借助 [OONI](https://ooni.org/) 的开放数据来识别审查方的封锁页面。项目页面：<https://codeshare.me/projects/shroudly>。

*Shroudly — 隐形。不可阻挡。*

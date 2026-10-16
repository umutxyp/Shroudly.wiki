# Shroudly: user guide

**Shroudly** is a free, open-source desktop app for Windows, macOS and Linux that opens websites and apps blocked by internet censorship. It is not a VPN: there is no server in between, no account and nothing to configure. When you close it, your computer is left exactly as it was.

## What Shroudly does

Most internet filters decide what to block by reading the first packet of each connection. That packet carries the name of the site you are opening (the TLS "SNI" or the HTTP "Host"). Shroudly runs a small proxy on your own computer and sends that first packet in a shape the filter cannot read, while the real site receives it unchanged. Many filters also answer name lookups (DNS) with false addresses; Shroudly looks names up over encrypted DNS, so those false answers no longer reach you.

- **Your traffic still goes straight to the real site.** Nothing passes through anyone else's server, so speed stays the same.
- **It finds what works by itself.** For each blocked site, Shroudly tries its techniques one after another, uses the one that works and remembers it.
- **Connections that are not blocked are passed through untouched.**
- **It changes nothing for good.** While protection is on, Shroudly points the system proxy at itself; when you stop it, quit, log out, or even if it crashes, the previous setting is put back.

## What it cannot do

- **It does not hide your address.** Shroudly is not a VPN. A service that refuses users from your country on its own (because of its own rules or sanctions) still refuses you. Shroudly tells you when a site turns you away itself, so you do not keep trying.
- **It cannot reach an address that is blocked outright.** If the network blocks the site's IP address itself, rather than its name, only a VPN or a similar tunnel gets through.

## Download and install

These links always download the newest version:

| System | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 or newer** | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 or newer** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Any Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** run the installer. If Windows warns that the app is from an unknown publisher, choose **More info → Run anyway**.
- **macOS:** open the `.dmg` and drag Shroudly into Applications. If macOS will not open it, try once, then go to **System Settings → Privacy & Security** and choose **Open Anyway**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, then run it.

Linux needs glibc 2.28 or newer (Debian 10, Ubuntu 18.04, Fedora 29 or later). No administrator rights are needed, except for Advanced mode.

**Updates install themselves.** Shroudly checks for a new version when it starts and every half hour, downloads it in the background and installs it the next time it restarts. If a game or Discord call is going through Shroudly, it waits until they are closed.

## First start

1. Open Shroudly and press **Start protection**.
2. Open the site that was blocked. The first time, Shroudly may need a moment to find the technique your network needs; after that, the site opens at once.
3. To stop, press **Stop protection**. Everything is put back as it was.

Shroudly keeps running in the background when you close its window, with an icon in the notification area (the menu bar on macOS). It remembers whether you left protection on, so it comes back the same way after a restart. **Start at sign-in** starts it with your computer.

## The settings

- **Language:** the app follows your system language and can be changed here.
- **Auto mode:** finds a working technique for each blocked site by itself. Leave it on. **Bypass strategy** is the technique to start with; you rarely need to change it.
- **DNS anti-poisoning:** looks names up over encrypted DNS, so false answers from your network do not reach you. Leave it on.
- **Routing:** **All sites (recommended)** sends every site through Shroudly, so a blocked site works without you naming it first; sites that are not blocked are passed through untouched. **Only listed sites** sends only the sites on a list through Shroudly; the list is kept up to date automatically, and you can write your own.
- **Discord app** (Windows, macOS): the Discord app checks for updates before it opens, and that check ignores the system proxy, so on a filtered network Discord can stay on "Checking for updates". This setting takes it through Shroudly by adding one line to Discord's settings file; turning it off removes the line. Restart Discord after turning it on.
- **Games and apps (Roblox)** (Windows, macOS): some programs ignore the system proxy but follow the `HTTPS_PROXY` setting, Roblox and its installer among them. This setting sends them through Shroudly. Programs that were already open must be restarted. **Open Roblox** starts Roblox through Shroudly; on Windows, **Install Roblox** downloads Roblox's own installer through Shroudly, checks that it is signed by Roblox and runs it.
- **Advanced mode** (Windows x64, Linux): for networks that follow whole connections, not just how they start. It works on the packets themselves, so it also reaches programs that ignore every proxy setting. It asks for administrator permission when you turn it on, and undoes everything when you turn it off or quit.
- **Test a site:** enter a site's address; Shroudly tries every technique on it and tells you what blocks it, which technique works, or that the site refuses you itself.
- **Install updates automatically**, **Show notifications**, **Count me in the live total** (an anonymous count of running copies; see Privacy), **Minimize to tray** and **Show icon in the notification area**: when the icon is hidden, start Shroudly again to open its window.
- **Quit Shroudly:** stops protection and puts every setting back.

## When something does not open

Go through these in order; most problems end at one of them.

1. **Update.** Compare the version on the **About** page with the latest release.
2. **Use one tool at a time.** Other bypass tools and VPNs (GoodbyeDPI, zapret, SplitWire, WARP, VPN apps) change the same connections or the system proxy. Shroudly writes in **Logs** when it sees one. Close the others, then press **Start protection** again.
3. **Leave protection on.** Each stop and start interrupts the apps that are connected.
4. **The Discord app is stuck on "Checking for updates":** turn on **Discord app**, then restart Discord.
5. **A game or program cannot connect:** turn on **Games and apps (Roblox)** and restart the program.
6. **A program ignores every proxy setting:** turn on **Advanced mode** (Windows x64, Linux). If the program's names are also blocked in DNS, set your system's DNS to an encrypted one, for example `1.1.1.1` with DNS over HTTPS turned on.
7. **Still nothing:** use **Test a site**. Its answer says what the problem is.

## What the messages mean

| Message | Meaning |
|----|----|
| *blocked here, opened with …* | The site is blocked on your network and Shroudly found the technique that opens it. Nothing to do. |
| *would not open with any method* | Every technique was refused. **Advanced mode** usually helps on networks that filter this deeply. |
| *connects, then the network cuts it* | The network lets the connection start and then stops it. **Advanced mode** may help. If the site's address itself is blocked, only a VPN gets through. |
| *does not answer, while the rest of the site works through Shroudly* | One address of a site that otherwise works (an API, a tracker) does not answer. Not a block; nothing to do. |
| *the server refused the connection itself* | The site, not the network, turned the connection down. Not a block. |
| *Also running: …* | Another bypass tool or VPN is running at the same time. Close one of them. |
| *Another program changed the system proxy* | A VPN or another tool took over the system proxy. Close it, or press the button that sets Shroudly again. |
| *Encrypted DNS is blocked on this network* | Shroudly keeps trying other routes on its own; until one gets through, some sites may be slow. |

## Privacy

Shroudly does not collect personal data and has no account. The only things it contacts are:

- **The live count**, only if **Count me in the live total** is on and only while protection is on: a random number that changes every time the app starts. No address or other detail is stored.
- **GitHub**, for updates and for the list of blocked sites.
- **Encrypted DNS resolvers** (such as Cloudflare, Google and Quad9) to look names up, while **DNS anti-poisoning** is on.
- **Discord's update servers**, only with **Discord app** on, asking exactly what Discord itself would ask.
- **The site itself**, once, when you use **Test a site** or when a site keeps being cut off: one ordinary request for its front page, to see whether the site turns you away itself.

Which technique opened which blocked site is remembered on your computer only, for a limited time, and never sent anywhere. The full description, with links to each service's privacy policy, is in the [README](https://github.com/umutxyp/Shroudly#privacy).

## Reporting a problem

1. Make sure you have the newest version and that no other bypass tool or VPN is running.
2. Make the problem happen, then open **Logs** and copy everything from the start of the session until after the problem.
3. Open an issue at <https://github.com/umutxyp/Shroudly/issues/new>. Write which site or program fails, your operating system and your internet provider, and paste the log. The log contains the names of the sites you opened; remove any you do not want to share.

**Security problems** (anything that could harm users) should not be reported in public. Report them privately at <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Safety and official sources

Shroudly is published only on this project's [Releases page](https://github.com/umutxyp/Shroudly/releases) and at <https://shroudly.codeshare.me>. Every release is built from the public source code by GitHub Actions, and every package is installed and started on its own system before it is published. Never download Shroudly from anywhere else. Nobody from the project will ever ask you for a password, a token, or to run a file they send you.

## About

Shroudly is made by **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), which builds software for online communities and keeps the core of it free. It is developed by **[Umut Bayraktar](https://github.com/umutxyp)**. The source is under the MIT license.

Its engine, `shroudly-core`, is written from scratch in C. Its techniques draw on the public research behind GoodbyeDPI and zapret, reimplemented independently, and it recognises censors' block pages from [OONI](https://ooni.org/)'s open data. The project page is at <https://codeshare.me/projects/shroudly>.

*Shroudly — Unseen. Unstoppable.*

# Installation

These links always download the newest version:

| OS | Intel / AMD (x64) | ARM |
|----|-------------------|-----|
| **Windows 10+** | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12+** | [Intel Macs (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Any Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** run the installer. Until code signing is finished, SmartScreen may say *"Windows protected your PC"*: click **More info → Run anyway**.
- **macOS:** open the `.dmg` and drag Shroudly into Applications. If macOS blocks it, open it once, then **System Settings → Privacy & Security → Open Anyway**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm` · **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage` and run it.

Then open Shroudly and press **Start**. It sets the system proxy for you and puts it back exactly as it was when you stop it, quit, or log out.

**Updates** install themselves: Shroudly checks at start and every 30 minutes, downloads in the background and installs on the next restart.

**Minimum:** Windows 10, macOS 12, Linux with glibc 2.28 (Debian 10, Ubuntu 18.04, Fedora 29 or newer). Advanced mode is available on Windows x64 and Linux.

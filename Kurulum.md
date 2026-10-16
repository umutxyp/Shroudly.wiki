# Kurulum

Bu bağlantılar her zaman en yeni sürümü indirir:

| Sistem | Intel / AMD (x64) | ARM |
|----|-------------------|-----|
| **Windows 10+** | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12+** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Her Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** kurulum dosyasını çalıştır. Kod imzalama tamamlanana kadar SmartScreen *"Windows bilgisayarınızı korudu"* diyebilir: **Ek bilgi → Yine de çalıştır**.
- **macOS:** `.dmg`'yi aç, Shroudly'yi Uygulamalar'a sürükle. macOS engellerse bir kez açmayı dene, sonra **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm` · **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage` ve çalıştır.

Sonra Shroudly'yi aç ve **Başlat**'a bas. Sistem proxy'sini kendisi ayarlar; durdurduğunda, kapattığında ya da oturumu kapattığında ayarı tam eski haline getirir.

**Güncellemeler** kendiliğinden kurulur: Shroudly açılışta ve her 30 dakikada bir kontrol eder, arka planda indirir ve bir sonraki yeniden başlatmada kurar.

**En az:** Windows 10, macOS 12, glibc 2.28'li Linux (Debian 10, Ubuntu 18.04, Fedora 29 ve üstü). Gelişmiş mod Windows x64 ve Linux'ta var.

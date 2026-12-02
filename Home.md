# Shroudly

**Open blocked websites and apps, without a VPN service: YouTube, Instagram, X (Twitter), Facebook, TikTok, Reddit, Telegram, WhatsApp, Discord, Twitch, Wikipedia, news sites, Roblox, League of Legends and whatever else your network blocks.**

Shroudly is a free, open-source app for **Windows (7, 8, 10 and 11; 32- and 64-bit, ARM), macOS, Linux (x64, ARM64 and 32-bit ARM), Android (phones, tablets and TVs), iPhone, iPad, Mac App Store and Apple TV** that gets you past internet censorship. It runs on your own computer or phone, reshapes the first packets that internet filters inspect, and looks names up over encrypted DNS, so blocked sites and apps load again. There is no server in between, no account, no subscription and nothing to configure, and when you close it your device is left exactly as it was.

## What it opens

Shroudly is not made for one site: it gets past the filter itself, so whatever your network blocks by name opens again, in the browser and in apps. Video (YouTube, Twitch, Vimeo), social networks (Instagram, X, Facebook, TikTok, Reddit, Pinterest, Bluesky), messaging (Telegram, WhatsApp, Discord with voice), games (Roblox, League of Legends, VALORANT, Steam), knowledge and news (Wikipedia, Medium, Wattpad, Archive.org, BBC, Deutsche Welle, VOA, independent media) and tools (GitHub, Pastebin). It is used on networks such as those in **Turkey, Iran, Russia, Pakistan, Egypt, Indonesia, Vietnam, Belarus, Kazakhstan, Uzbekistan, Turkmenistan, Azerbaijan, Iraq, Bangladesh, Myanmar**, and in schools, offices and public Wi-Fi. When a country cuts itself off, see [Internet shutdowns](#internet-shutdowns) below.

## Choose your language

| | | | |
|---|---|---|---|
| [English](Guide-en) | [Türkçe](Guide-tr) | [Deutsch](Guide-de) | [Français](Guide-fr) |
| [Español](Guide-es) | [Português](Guide-pt) | [Русский](Guide-ru) | [Українська](Guide-uk) |
| [Беларуская](Guide-be) | [Қазақша](Guide-kk) | [Кыргызча](Guide-ky) | [Тоҷикӣ](Guide-tg) |
| [Oʻzbekcha](Guide-uz) | [Türkmençe](Guide-tk) | [Azərbaycanca](Guide-az) | [Kurdî](Guide-ku) |
| [العربية](Guide-ar) | [فارسی](Guide-fa) | [اردو](Guide-ur) | [پښتو](Guide-ps) |
| [עברית](Guide-he) | [हिन्दी](Guide-hi) | [বাংলা](Guide-bn) | [မြန်မာ](Guide-my) |
| [ไทย](Guide-th) | [አማርኛ](Guide-am) | [中文](Guide-zh) | [日本語](Guide-ja) |
| [Bahasa Indonesia](Guide-id) | [Bahasa Melayu](Guide-ms) | [Tiếng Việt](Guide-vi) |  |

Each guide covers installing (on Android too), the first start, every setting, what to do when something does not open, what the app's messages mean, privacy, and how to report a problem. The app itself is available in 31 languages.

## iPhone, iPad, Mac and Apple TV

Shroudly runs on iPhone and iPad (iOS 16 or newer), the Mac (macOS 13 or newer) and Apple TV (tvOS 17 or newer), and is on the **[App Store](https://apps.apple.com/app/id6830329471)** for iPhone, iPad and Mac, which keeps it updated (Apple TV is not on the App Store yet). Without the App Store, each [release](https://github.com/umutxyp/Shroudly/releases/latest) carries an `.ipa` for iPhone and iPad: install it with TrollStore (iOS 16.0–16.6.1, 16.7 RC, 17.0), or sign it with a paid Apple developer account (a free Apple ID removes its VPN permission, and the app then says so). It works as a VPN on the device, with the same engine as the desktop and Android: live stats, **Block ads and trackers**, a **DNS server** and **Your own server**, widgets, a Control Center switch and Shortcuts, and **Help through this device**, which helps people in censored countries while the app is open.
## Internet shutdowns

When a country cuts the connection to the rest of the world and only its own network works, Shroudly says so. What can still help (a server of your own, sharing a connection with people you trust, passing the app from phone to phone) and what to prepare beforehand:

[English](Shutdowns-en) · [Türkçe](Shutdowns-tr) · [Deutsch](Shutdowns-de) · [Français](Shutdowns-fr) · [Español](Shutdowns-es) · [Português](Shutdowns-pt) · [Русский](Shutdowns-ru) · [Українська](Shutdowns-uk) · [Беларуская](Shutdowns-be) · [Қазақша](Shutdowns-kk) · [Кыргызча](Shutdowns-ky) · [Тоҷикӣ](Shutdowns-tg) · [Oʻzbekcha](Shutdowns-uz) · [Türkmençe](Shutdowns-tk) · [Azərbaycanca](Shutdowns-az) · [Kurdî](Shutdowns-ku) · [العربية](Shutdowns-ar) · [فارسی](Shutdowns-fa) · [اردو](Shutdowns-ur) · [پښتو](Shutdowns-ps) · [עברית](Shutdowns-he) · [हिन्दी](Shutdowns-hi) · [বাংলা](Shutdowns-bn) · [မြန်မာ](Shutdowns-my) · [ไทย](Shutdowns-th) · [አማርኛ](Shutdowns-am) · [中文](Shutdowns-zh) · [日本語](Shutdowns-ja) · [Bahasa Indonesia](Shutdowns-id) · [Bahasa Melayu](Shutdowns-ms) · [Tiếng Việt](Shutdowns-vi)

## Why Shroudly

- **Not a VPN service.** Your traffic goes straight to the real site. Nothing passes through someone else's server, so no extra party handles your traffic and nothing slows you down.
- **Finds the way by itself.** For each blocked site it tries its techniques one after another, keeps the one that works on your network and remembers it for next time.
- **Encrypted DNS built in.** False answers that filters give to name lookups no longer reach you.
- **Brings apps along, not only browsers.** The Discord app, Roblox, Roblox Studio, League of Legends, VALORANT and other programs that ignore the usual proxy setting get dedicated modes, and Advanced mode works on the packets themselves for networks that filter more deeply.
- **Fixes what it can by itself.** When Shroudly sees what is in the way, such as Discord, Roblox or Riot Games blocked on your network, a program stuck around it, a site that needs Advanced mode or a browser that goes around Shroudly, it turns on what is needed (or names the browser) and tells you in one line. Nobody has to dig through settings.
- **On Android too.** One small APK for Android 8 and newer, for every phone, tablet and Android TV or Google TV (used with the remote). It uses Android's VPN function only on the phone itself, so every app, Discord voice and games included, goes through the same engine, with nothing to set up and no root.
- **Leaves nothing behind.** Everything it changes is put back when you stop it, quit, log out, or even if it crashes.
- **Light.** It runs quietly in the background with a small footprint and updates itself.

## Quick start

1. Download it: [Windows 10/11](https://shroudly.codeshare.me/dl/windows-x64) · [Windows 7/8](https://shroudly.codeshare.me/dl/windows7) · [macOS (Apple Silicon)](https://shroudly.codeshare.me/dl/macos-arm64) · [macOS (Intel)](https://shroudly.codeshare.me/dl/macos-x64) · [Linux](https://shroudly.codeshare.me/dl/linux-x64) · [Android](https://shroudly.codeshare.me/dl/android) · [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [App Store](https://apps.apple.com/app/id6830329471) · [every package](https://github.com/umutxyp/Shroudly/releases/latest)
2. Install and open it.
3. Press **Start protection**. On Android, also allow the VPN request.

That is all. Details for your system are in the guide for your language.

## Follow Shroudly

News about blocks, new versions and ways through, first. Following and sharing is how Shroudly reaches the people who need it, and it costs nothing. The app has the same links in its own **Follow** tab, on computers, phones, tablets and TVs.

- **Umut Bayraktar**, Shroudly's developer, where news, new versions and urgent notices are posted first: [Instagram](https://instagram.com/umutxyp) · [YouTube](https://youtube.com/@umutxyp) · [TikTok](https://tiktok.com/@umutxyp) · [X](https://x.com/devbayraktar) · [Telegram](https://t.me/umutxyp) · [GitHub](https://github.com/umutxyp) · [LinkedIn](https://linkedin.com/in/umutxyp) · [Facebook](https://facebook.com/umutxyp)
- **Codeshare**, who make Shroudly: [Instagram](https://instagram.com/codeshareme) · [X](https://x.com/codeshareme) · [Discord](https://discord.gg/BhdgVfsFVC) · [LinkedIn](https://www.linkedin.com/company/codeshareme) · [Facebook](https://www.facebook.com/codeshareme) · [GitHub](https://github.com/codeshareme) · [codeshare.me](https://codeshare.me)

## Support Shroudly

Shroudly is free, with no ads and no tracking, and it will stay that way. Donations pay for its servers, code signing and the work of keeping up with new blocks. You can give with [PayPal](https://www.paypal.com/donate?campaign_id=BV7WTVT9VJQQ6) or by a bank transfer from your own country: [every account](https://github.com/umutxyp/Shroudly#support-shroudly). In the app it is under **About → Support Shroudly**.

## Open, transparent, safe

- **Open source** under the MIT license: every line is public at <https://github.com/umutxyp/Shroudly>.
- **Built in the open:** every release is built from that source by GitHub Actions, and every package is installed and started on its own system before it is published.
- **Official sources only:** Shroudly is published on the [Releases page](https://github.com/umutxyp/Shroudly/releases) and at <https://codeshare.me/projects/shroudly>, nowhere else. Nobody from the project will ever ask you for a password, a token, or to run a file they send you.
- **Security problems** can be reported privately: <https://github.com/umutxyp/Shroudly/security/advisories/new>.
- **First install:** if Windows shows *"Windows protected your PC"*, choose **More info → Run anyway**; if macOS will not open Shroudly, go to **System Settings → Privacy & Security → Open Anyway**. This is needed only once. The Android APK is always signed with the project's own key. See the [code signing policy](https://github.com/umutxyp/Shroudly#code-signing-policy).

## Codeshare and the developer

Shroudly is a **[Codeshare](https://codeshare.me)** product (Codeshare Technology Ltd). Codeshare builds software for online communities, from Discord bots and community platforms to AI tools and desktop apps, and keeps the core of it free for the people who need it.

Shroudly is developed by **[Umut Bayraktar](https://github.com/umutxyp)**, a full-stack developer and AI systems researcher who builds products for large online communities. Its engine, `shroudly-core`, is written from scratch in C; its techniques draw on the public research behind GoodbyeDPI and zapret, reimplemented independently, and it recognises censors' block pages from [OONI](https://ooni.org/)'s open data.

- Project page: <https://codeshare.me/projects/shroudly>
- Source code and releases: <https://github.com/umutxyp/Shroudly>
- Questions and problems: <https://github.com/umutxyp/Shroudly/issues>

*Shroudly — Unseen. Unstoppable.*

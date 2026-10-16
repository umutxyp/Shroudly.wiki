# Troubleshooting

Go through these in order; most problems end at one of them.

1. **Update.** Shroudly updates itself; check the version on the **About** tab against the [latest release](https://github.com/umutxyp/Shroudly/releases/latest).
2. **Run one tool at a time.** Other bypass tools and VPNs (GoodbyeDPI, zapret, SplitWire, WARP, a VPN app…) change the same connections or the system proxy. Shroudly says so in **Logs** when it sees one running ("also running…", "another program changed the system proxy"). Close the others and press **Start** again.
3. **Leave protection on.** Every Stop/Start interrupts the apps that were connected. Shroudly remembers which technique opened which site, so a start is quick, but a connection cut in the middle still has to reconnect.
4. **Discord app stuck on "Checking for updates"?** Turn on **Discord app** in Settings (Windows, macOS), then close and reopen Discord. Discord's updater ignores the system proxy; this mode carries it.
5. **Roblox or another game cannot connect?** Turn on **Games and apps (Roblox)** in Settings and start the game again (Windows, macOS). Programs that ignore the system proxy but read `HTTPS_PROXY` go through Shroudly that way.
6. **A program that ignores both** (it never uses a proxy at all): only **Advanced mode** (Windows x64, Linux; asks for administrator rights) can reach it, because it works on the packets themselves. If the program's names are also blocked in DNS, set your system DNS to an encrypted one (Windows 11: Settings → Network & internet → your connection → DNS server assignment → Edit → Manual → `1.1.1.1`, DNS over HTTPS **On**).
7. **Still not opening?** Settings → **Test a site**: enter the site; Shroudly tries every technique and says what blocks it. Some services refuse your country themselves; the test says so, and no tool that keeps your address can change that.

If none of this helps, see [[Reporting a Problem|Reporting-a-Problem]].

## What the messages mean

| Message | Meaning |
|---|---|
| *opened with tlsrec-sni (2 tries)* | The site is blocked on your network and Shroudly found the technique that opens it. Good. |
| *would not open with any method* | Every technique was refused. On networks that filter more deeply, **Advanced mode** usually helps. |
| *connects, then the network cuts it* | The network lets the connection start, then stops it. Advanced mode may help; if the site's address itself is blocked, only a VPN does. |
| *does not answer, while the rest of the site works* | One address of a working site does not answer this client (an API, a tracker). Not a block; nothing to do. |
| *the server refused the connection itself* | The site, not the network, turned the connection down. Not a block. |
| *Another program changed the system proxy* | A VPN or another tool took over. Close it, or press the button to set Shroudly again. |

# FAQ

**Is Shroudly a VPN?** No. It never sends your traffic to another server and never changes your address. It only reshapes the first packet of each connection so filters on your network cannot read the site's name. That is why it is fast, and also why it cannot help when a site itself refuses your country.

**Is it free? Is it safe?** Free and open source (MIT). The whole source is on GitHub, and every release is built from it by GitHub Actions. Download it only from the [Releases](https://github.com/umutxyp/Shroudly/releases/latest) page or <https://shroudly.codeshare.me>.

**Why does Windows warn about it?** Windows code signing is being set up (SignPath Foundation). Until it is done, SmartScreen may show *"Windows protected your PC"*: More info → Run anyway.

**Does it collect data?** No personal data. The only optional report is an anonymous online count (a random id made at each launch, never stored), which can be turned off in Settings. What it remembers (which technique opened which blocked site) stays on your computer. See [Privacy](https://github.com/umutxyp/Shroudly#privacy).

**Does it need administrator rights?** No, except Advanced mode, which asks when you turn it on, and on a Standard macOS account, setting the system proxy.

**Can I use it with a VPN or another bypass tool?** Better not at the same time: they change the same connections. Use one.

**Does it change my system for good?** No. It sets the system proxy while protection is on and puts back exactly what was there before when you stop, quit or log out, and even after a crash.

**Where are the logs?** The **Logs** tab. To send them, see [[Reporting a Problem|Reporting-a-Problem]].

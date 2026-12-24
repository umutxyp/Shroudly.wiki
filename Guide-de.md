# Shroudly: Benutzerhandbuch

**Shroudly** ist eine kostenlose Open-Source-App für Windows, macOS, Linux und Android, die durch Internetzensur gesperrte Websites und Apps öffnet. Shroudly ist kein VPN-Dienst: Nichts läuft über einen Server dazwischen, es gibt kein Konto und nichts einzurichten. Wenn du Shroudly schließt, ist dein Computer oder Handy genau so wie vorher.

![Shroudly](images/app-de.webp)

## Was Shroudly macht

Die meisten Internetfilter entscheiden anhand des ersten Pakets jeder Verbindung, was sie sperren. Dieses Paket enthält den Namen der Seite, die du aufrufst (bei TLS die „SNI“, bei HTTP der „Host“). Shroudly startet auf deinem eigenen Computer einen kleinen Proxy und schickt dieses erste Paket in einer Form, die der Filter nicht lesen kann, während es bei der echten Seite unverändert ankommt. Viele Filter beantworten außerdem Namensabfragen (DNS) mit falschen Adressen; Shroudly fragt Namen über verschlüsseltes DNS ab, sodass dich diese falschen Antworten nicht mehr erreichen.

- **Dein Datenverkehr geht weiterhin direkt zur echten Seite.** Nichts läuft über fremde Server, deshalb bleibt die Geschwindigkeit gleich.
- **Shroudly findet selbst heraus, was funktioniert.** Für jede gesperrte Seite probiert es seine Techniken der Reihe nach aus, verwendet die, die funktioniert, und merkt sie sich.
- **Shroudly behebt selbst, was es beheben kann.** Wenn Shroudly sieht, was im Weg ist (Discord oder Roblox in deinem Netz gesperrt, ein Programm, das an Shroudly vorbei geöffnet wurde und hängt, eine Seite, die den Erweiterten Modus braucht), schaltet es das Nötige ein und sagt es dir in einer Zeile. Du musst in den Optionen nichts suchen.
- **Verbindungen, die nicht gesperrt sind, werden unverändert durchgereicht.**
- **Shroudly ändert nichts dauerhaft.** Solange der Schutz läuft, stellt Shroudly den System-Proxy auf sich selbst um; wenn du den Schutz beendest, Shroudly beendest oder dich abmeldest, und sogar nach einem Absturz, wird die vorherige Einstellung wiederhergestellt.
- **Auf Android läuft jede App darüber.** Auf dem Handy nutzt Shroudly die VPN-Funktion von Android, aber nur auf dem Gerät selbst: Browser, Discord (auch Sprachanrufe), Roblox und andere Spiele laufen alle über dieselbe Engine, ohne Modi zum Einschalten und ohne Server dazwischen.

## Was Shroudly öffnet

Shroudly ist nicht für eine einzelne Seite gemacht: Es kommt am Filter selbst vorbei, deshalb öffnet sich wieder alles, was dein Netz anhand des Namens sperrt, im Browser und in Apps: YouTube, Instagram, X (Twitter), Facebook, TikTok, Reddit, Telegram, WhatsApp, Discord, Twitch, Wikipedia, Medium, Wattpad, BBC, Deutsche Welle, VOA, Roblox, League of Legends, VALORANT, GitHub und vieles mehr. Es wird in Netzen wie denen in der Türkei, im Iran, in Russland, Pakistan, Ägypten, Indonesien, Vietnam, Belarus, Zentralasien und im Nahen Osten genutzt, ebenso in Schulen, Büros und öffentlichem WLAN. Ein Dienst, der dein Land selbst ablehnt (nicht der Filter deines Netzes), lehnt es weiter ab, und Shroudly sagt dir das.

## Was Shroudly nicht kann

- **Es verbirgt deine Adresse nicht.** Shroudly ist kein VPN. Ein Dienst, der Nutzer aus deinem Land von sich aus ablehnt (wegen eigener Regeln oder wegen Sanktionen), lehnt dich weiterhin ab. Shroudly sagt dir, wenn eine Seite dich von sich aus abweist, damit du es nicht weiter versuchst.
- **Eine komplett gesperrte Adresse erreicht es nicht.** Wenn das Netz nicht den Namen der Seite, sondern ihre IP-Adresse selbst sperrt, kommt nur ein VPN oder ein ähnlicher Tunnel durch. Wenn ein Netz die Serveradressen einer App selbst sperrt und nicht nur ihren Datenverkehr erkennt, sagt Shroudly das in einer Zeile; dann hilft die eigene Proxy-Einstellung der App oder ein VPN, denn Shroudly ist kein VPN.
- **Es kann keine gekappte Verbindung zurückbringen.** Funktioniert nur das eigene Netz des Landes, sagt Shroudly das; [Internet-Abschaltungen: was noch hilft](Shutdowns-de) erklärt, was noch helfen kann.

## Download und Installation

Diese Links laden immer die neueste Version herunter:

| System | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 oder neuer** | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **Windows 10 / 11 (32-bit)** | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-ia32) | |
| **Windows 7 / 8 / 8.1** | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows7) (32/64-bit) | |
| **macOS 12 oder neuer** | [Intel-Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Jede Linux-Distribution** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Linux ARM 32-bit (armhf, Raspberry Pi OS 32-bit)** | | [AppImage](https://shroudly.codeshare.me/dl/linux-armv7l) · [.deb](https://shroudly.codeshare.me/dl/linux-armhf-deb) |
| **Android 8 oder neuer** | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) |
| **App Store** (iPhone, iPad: iOS 16+ · Mac: macOS 13+) | [App Store](https://apps.apple.com/app/id6830329471) | [App Store](https://apps.apple.com/app/id6830329471) |

- **Windows:** Führe den Installer aus. Wenn Windows beim ersten Mal *„Der Computer wurde durch Windows geschützt“* anzeigt, wähle **Weitere Informationen → Trotzdem ausführen**.
- **macOS:** Öffne die `.dmg`-Datei und ziehe Shroudly in den Ordner „Programme“. Wenn macOS die App beim ersten Mal nicht öffnet, versuche es einmal, gehe dann zu **Systemeinstellungen → Datenschutz & Sicherheit** und wähle **Dennoch öffnen**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, dann die Datei starten.
- **Android:** siehe den Abschnitt Android weiter unten.

Diese Schritte bei der ersten Installation unter Windows und macOS sind nur einmal nötig. Wie die Versionen signiert werden, steht in der [Richtlinie zur Codesignierung](https://github.com/umutxyp/Shroudly#code-signing-policy).

Linux benötigt glibc 2.28 oder neuer (Debian 10, Ubuntu 18.04, Fedora 29 oder neuer). Administratorrechte sind nicht nötig, außer für den Erweiterten Modus.

**Updates installieren sich von selbst.** Shroudly sucht beim Start und danach jede halbe Stunde nach einer neuen Version, lädt sie im Hintergrund herunter und installiert sie beim nächsten Neustart. Läuft gerade ein Spiel oder ein Discord-Anruf über Shroudly, wartet Shroudly damit, bis sie beendet sind.

### Android

Shroudly für Android braucht Android 8 oder neuer und kein Root. Eine einzige APK von etwa 1 MB passt auf jedes Handy und Tablet (ARM 64 Bit, ARM 32 Bit und x86_64). Die App gibt es auch bei [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly), das sie selbst aktuell hält; [Dieser Link](https://shroudly.codeshare.me/dl/android) liefert immer die neueste APK.

1. Öffne den Link auf deinem Handy und öffne die heruntergeladene Datei `Shroudly-…-Android.apk`.
2. Beim ersten Mal bittet Android dich, Installationen aus dieser Quelle (deinem Browser) zuzulassen. Erlaube es einmal, geh zurück und tippe auf **Installieren**.
3. Öffne Shroudly und tippe auf die große Schaltfläche **Starten**.
4. Android fragt, ob Shroudly eine VPN-Verbindung einrichten darf. Erlaube es: Nur so lässt Android eine App die Verbindungen anderer Apps übernehmen. Das VPN bleibt auf dem Handy; nichts läuft über einen Server.

- **Jede App läuft über Shroudly:** Browser, Discord (auch Sprachanrufe), Roblox und andere Spiele. Es gibt keine eigenen Modi; es werden dieselben automatischen Techniken und dasselbe verschlüsselte DNS wie auf dem Computer verwendet, und auch die unverschlüsselten DNS-Anfragen, die Apps selbst stellen, werden verschlüsselt.
- **Kachel in den Schnelleinstellungen:** Füge die Shroudly-Kachel dem Bereich hinzu, den du vom oberen Bildschirmrand herunterziehst; damit schaltest du den Schutz ein und aus, ohne die App zu öffnen. Hältst du die Kachel gedrückt, öffnet sich Shroudly. **Einstellungen → Kachel in den Schnelleinstellungen** fügt sie für dich hinzu (ab Android 13 mit einem Tippen).
- **Durchgehend aktives VPN:** Öffne in den VPN-Einstellungen von Android Shroudly und schalte „Durchgehend aktives VPN“ ein; dann kommt der Schutz nach einem Neustart des Handys von selbst zurück.
- **Optionen** (das letzte Symbol im Menü): **Sprache** (die des Telefons oder eine der 31 von Shroudly), **Akzentfarbe**, **Apps, die Shroudly umgehen** (oder umgekehrt: nur die gewählten Apps gehen über Shroudly), **Kachel in den Schnelleinstellungen**, **Beim Start des Telefons starten**, **Mich bei der Live-Zahl mitzählen** und **Werbung und Tracker blockieren**. Modus, Technik (standardmäßig automatisch), DNS-Server, QUIC und IPv6 sowie Automatisierungs-Apps liegen unter **Erweitert**; der Bereich öffnet sich von selbst, wenn dort etwas eingestellt ist.
- **Nur Proxy** (Optionen → Erweitert → Modus): Statt als VPN läuft Shroudly als Proxy auf `127.0.0.1:10808` (SOCKS5 und HTTP), sodass eine andere VPN-App verbunden bleiben kann. Nur Apps, die ihn nutzen sollen, gehen über Shroudly: Stelle den Proxy des WLANs auf manuell mit Host `127.0.0.1` und Port `10808` oder nutze die Proxy-Einstellung einer App selbst. Eine VPN-Erlaubnis wird nicht verlangt.
- **Automatisierungs-Apps erlauben** (Optionen → Erweitert, standardmäßig aus): Tasker, MacroDroid und ähnliche Apps können den Schutz ein- und ausschalten, etwa ein, wenn ein Spiel geöffnet wird, und aus, wenn es endet. Sie senden einen Broadcast an das Paket `me.codeshare.shroudly` mit der Aktion `me.codeshare.shroudly.action.START`, `STOP` oder `TOGGLE`. Lässt Android den Schutz nicht im Hintergrund starten, schaltet ihn eine Benachrichtigung mit einem Tippen ein; ist Shroudlys Akkunutzung nicht eingeschränkt, startet er ohne Tippen.
- **Shroudly sagt dir, wenn der Schutz endet:** Wenn eine andere VPN-App oder Android ihn ausschaltet oder ein Fehler ihn beendet, meldet das eine Benachrichtigung, damit du weißt, dass deine Apps sich direkt verbinden.
- **Updates:** Die APK von GitHub sagt einmal Bescheid, wenn eine neue Version da ist. Tippe auf **Herunterladen und installieren**: Shroudly lädt sie herunter, prüft, ob sie mit dem eigenen Schlüssel des Projekts signiert ist, und Android fragt nach deiner Bestätigung; beim ersten Mal fragt Android, ob Shroudly Apps installieren darf. Der SHA-256 des Zertifikats ist `23:AC:01:4B:72:26:34:3B:74:C7:C9:C0:A4:FD:6F:1D:ED:97:51:8A:3B:FD:35:BC:DE:65:B6:C1:EC:A8:BD:76`. Eine Kopie aus Google Play wird von Play aktualisiert.
- **Was auf Android nicht geht:** Den Erweiterten Modus gibt es nicht (er bräuchte Root). Android erlaubt nur ein VPN gleichzeitig, deshalb können Shroudly und eine andere VPN-App nicht zusammen eingeschaltet sein. Mit **Nur Proxy** (siehe oben) überlässt Shroudly das VPN der anderen App.
- **Ab 2.6.52:** ein Widget für den Startbildschirm und **Über dieses Gerät helfen** in den Einstellungen: Shroudly hilft Menschen in zensierten Ländern, solange der Schutz an ist und das Telefon im WLAN lädt.

### Android TV und Google TV

Dieselbe APK läuft auf Android TV und Google TV (Android 8 oder neuer, ab Shroudly 2.6.50) und erfasst jede App auf dem Fernseher: YouTube, Browser, Streaming-Apps. Bring die APK mit einer Dateimanager-App oder „Send files to TV“ auf den Fernseher, öffne sie und erlaube die Installation; Shroudly steht dann in der App-Reihe des Fernsehers. Bedient wird es mit der Fernbedienung: Die Pfeile bewegen einen Rahmen zu **Starten**, OK schaltet den Schutz ein. Android fragt einmal nach der VPN-Erlaubnis: nach unten drücken, dann zu **OK** gehen.

### iPhone, iPad, Mac und Apple TV

Shroudly läuft auf iPhone und iPad (iOS 16 oder neuer), auf dem Mac (macOS 13 oder neuer) und auf Apple TV (tvOS 17 oder neuer). Für iPhone, iPad und Mac gibt es Shroudly im **[App Store](https://apps.apple.com/app/id6830329471)**, der es aktuell hält (Apple TV ist noch nicht im App Store). Ohne App Store enthält jedes [Release](https://github.com/umutxyp/Shroudly/releases/latest) `Shroudly-…-iOS.ipa` für iPhone und iPad: mit **TrollStore** installieren oder mit einem **bezahlten** Apple-Entwicklerkonto signieren (eine kostenlose Apple-ID entfernt die VPN-Berechtigung).

1. Öffne Shroudly und tippe auf den großen Knopf (auf Apple TV mit der Fernbedienung drücken).
2. Erlaube die VPN-Konfiguration, nach der das System fragt: Das VPN bleibt auf dem Gerät, nichts läuft über einen Server von uns.

- **Jede App läuft über Shroudly**, mit Live-Statistiken auf dem Hauptbildschirm.
- **Einstellungen:** die Technik, die Akzentfarbe, QUIC und IPv6 aus, **Schutz eingeschaltet lassen**, **In der Live-Zählung mitzählen**, **Werbung und Tracker blockieren**, ein eigener **DNS-Server** und **Dein eigener Server**.
- **Widgets** auf Home-Bildschirm, Sperrbildschirm und Mac-Schreibtisch, ein Schalter im **Kontrollzentrum** (iOS 18) und **Kurzbefehle** zum Starten und Stoppen.
- **Über → Über dieses Gerät helfen:** Solange die App geöffnet ist (auf dem Mac, solange sie läuft), hilft Shroudly Menschen in zensierten Ländern über Snowflake von Tor.
- **Auf Apple-Geräten nicht möglich:** der erweiterte Modus und nur einzelne Apps über Shroudly zu leiten.

## Der erste Start

1. Öffne Shroudly und klicke auf **Starten**.
2. Öffne die Seite, die gesperrt war. Beim ersten Mal braucht Shroudly eventuell einen Moment, um die Technik zu finden, die dein Netz erfordert; danach öffnet sich die Seite sofort.
3. Wenn Shroudly eine kurze Zeile zu etwas zeigt, das es eingeschaltet oder neu gestartet hat, war das die Lösung: Du musst nichts weiter tun.
4. Zum Beenden klickst du auf **Stoppen**. Alles wird wieder so, wie es war.

Wenn du das Fenster schließt, läuft Shroudly im Hintergrund weiter, mit einem Symbol im Infobereich (unter macOS in der Menüleiste). Shroudly merkt sich, ob du den Schutz eingeschaltet gelassen hast, und kommt nach einem Neustart im selben Zustand wieder. Mit **Bei Anmeldung starten** startet es zusammen mit deinem Computer.

## Die Optionen

Die Optionen haben vier Tabs: **Allgemein**, **Verbindung**, **Server und Teilen** und **Programm**.

- **Sprache:** Die App folgt deiner Systemsprache; hier kannst du sie ändern.
- **Umgehungsstrategie** (Verbindung → DPI-Umgehung): **Automatisch (empfohlen)** findet für jede gesperrte Seite selbst eine funktionierende Technik; lass es so. Eine feste Technik zu wählen schaltet das ab. Die letzte, **Aus (nur verschlüsseltes DNS)**, lässt jede Verbindung so, wie die App sie geschickt hat, und verschlüsselt nur das DNS.
- **Schutz vor DNS-Vergiftung:** fragt Namen über verschlüsseltes DNS ab, damit falsche Antworten aus deinem Netz dich nicht erreichen. Lass ihn eingeschaltet.
- **DNS-Server:** **Automatisch** nutzt das verschlüsselte DNS von Shroudly. Für einen eigenen Server wähle seine Art (DNS über HTTPS, DNS über TLS, DNS über TCP oder einfaches DNS), gib seine Adresse ein und drücke **Verwenden**: Shroudly fragt ihn einmal und zeigt die Antwort. DNS über TCP hilft, wo ein Netz UDP-Port 53 sperrt oder fälscht. Antwortet dein Server nicht mehr, antwortet das verschlüsselte DNS von Shroudly, bis er wieder da ist. Auf Android unter Optionen → Erweitert. Ist **Nur dieser Server** angehakt, wird nie ein anderer gefragt: Antwortet dein Server nicht, schlagen Namensabfragen fehl, bis er antwortet (zum Testen eines Servers, oder wenn niemand sonst deine Abfragen sehen darf).
- **Routing:** **Alle Seiten (empfohlen)** leitet jede Seite über Shroudly, sodass eine gesperrte Seite funktioniert, ohne dass du sie vorher angeben musst; Seiten, die nicht gesperrt sind, werden unverändert durchgereicht. **Nur gelistete Seiten** leitet nur die Seiten einer Liste über Shroudly; die Liste wird automatisch aktuell gehalten, und du kannst auch deine eigene schreiben.
- **Discord-App** (Windows, macOS): Die Discord-App sucht vor dem Öffnen nach Updates, und diese Prüfung ignoriert den System-Proxy. In einem gefilterten Netz kann Discord deshalb bei der Update-Suche („Checking for updates“) hängen bleiben. Diese Option leitet Discord über Shroudly, indem sie eine Zeile in die Einstellungsdatei von Discord einfügt; beim Ausschalten wird die Zeile wieder entfernt. Shroudly schaltet sie von selbst ein, wenn Discord in deinem Netz gesperrt ist, und startet ein hängendes Discord neu; ein Discord, das schon funktioniert, bleibt unberührt.
- **Spiele und Apps (Roblox)** (Windows, macOS): Manche Programme ignorieren den System-Proxy, richten sich aber nach der Einstellung `HTTPS_PROXY`, darunter Roblox, Roblox Studio und ihre Installer. Diese Option leitet sie über Shroudly. Shroudly schaltet sie von selbst ein, wenn Roblox in deinem Netz gesperrt ist, und startet den Roblox Player oder den Installer erneut über sich, wenn einer davon an Shroudly vorbei geöffnet wurde. Shroudly schließt Roblox Studio nie, weil darin ungespeicherte Arbeit stecken kann: Wenn Shroudly dich darum bittet, speichere deine Arbeit, schließe Studio und öffne es neu.
- Solange **Spiele und Apps (Roblox)** eingeschaltet ist, öffnen die Links von Roblox (die Schaltflächen auf der Website, die ein Spiel oder Roblox Studio starten, auch über Starter wie Bloxstrap) ihr Programm über Shroudly, sodass auch ein von der Website geöffnetes Roblox Studio darüber läuft; unter Windows werden sie wiederhergestellt, wenn du den Modus ausschaltest, Shroudly beendest oder deinstallierst. Programme, die den Systemproxy nie lesen, etwa Bots und Kommandozeilenwerkzeuge (auch solche in Node.js), gehen in diesem Modus ebenfalls über Shroudly: Starte die schon geöffneten neu. In einem Netz, das DNS-Antworten fälscht, schaltet Shroudly diesen Modus selbst ein.
- Unter Windows gilt die Einstellung, die der Modus Spiele und Apps für Programme vornimmt, nur für die aktuelle Windows-Sitzung: Nach dem Abmelden oder einem Neustart ist sie weg, sodass auf einem gemeinsam genutzten Computer (Internetcafé, Klassenzimmer) oder in einem Festplatten-Image nichts zurückbleibt.
- **Erweiterter Modus** (Windows x64, Linux): für Netze, die ganze Verbindungen verfolgen und nicht nur deren Aufbau. Er arbeitet direkt mit den Paketen und erreicht deshalb auch Programme, die jede Proxy-Einstellung ignorieren. Shroudly schaltet ihn von selbst ein, wenn eine Seite ihn braucht, und sagt dir vorher, warum; erlaube es, wenn dein Computer nach Administratorrechten fragt. Wenn er ausgeschaltet wird oder du Shroudly beendest, macht er alles wieder rückgängig.
- Der Erweiterte Modus lässt dein lokales Netz in Ruhe (Router, Drucker, andere Computer in der Nähe). Solange der Anti-Cheat eines Spiels läuft (Vanguard, Easy Anti-Cheat, BattlEye, FACEIT und ähnliche), schaltet Shroudly ihn nicht von selbst ein; du kannst ihn trotzdem selbst einschalten. Ein Anti-Cheat zählt nur, während sein Spiel gespielt wird: Ein Dienst davon, der ohne geöffnetes Spiel im Hintergrund weiterläuft (etwa der von Riot Vanguard), hält Shroudly nicht davon ab, ihn einzuschalten.
- Eine Option, die du selbst ausschaltest, bleibt zwei Wochen lang aus; danach kann Shroudly sie wieder einschalten, wenn dasselbe Problem zurückkommt.
- **Website testen:** Gib die Adresse einer Seite ein; Shroudly probiert alle Techniken daran aus und sagt dir, was sie sperrt, welche Technik funktioniert oder ob die Seite dich von sich aus ablehnt.
- **Updates automatisch installieren**, **Benachrichtigungen anzeigen**, **Mich bei der Live-Zahl mitzählen** (eine anonyme Zählung der laufenden Kopien; siehe Datenschutz), **In den Infobereich minimieren** und **Symbol im Infobereich anzeigen**: Ist das Symbol ausgeblendet, starte Shroudly erneut, um sein Fenster zu öffnen.
- **Werbung und Tracker blockieren** (standardmäßig aus): Namen auf einer öffentlichen Liste von Werbung und Trackern ([StevenBlack/hosts](https://github.com/StevenBlack/hosts)) bekommen keine Antwort, in jeder App, die über Shroudly geht. Die Liste wird über Shroudly heruntergeladen und wöchentlich erneuert. Wenn eine Website nicht mehr funktioniert, trag sie bei **Nie blockierte Seiten** ein. Die Zahl der blockierten Anfragen steht bei den Statistiken; darüber wird nichts protokolliert oder gesendet.
- **Eigener Server** (Server und Teilen; auf Android Optionen → Erweitert): Jede Seite läuft über einen Server, den du angibst, als `socks5://`-, `http://`- oder Shadowsocks-`ss://`-Link. Shroudly öffnet vorher eine Seite darüber und sagt, warum es nicht geht, falls es nicht geht; hört er auf zu funktionieren, sagt es das Hauptfenster. Bei einer Abschaltung ist ein Server im Land, der die Welt noch erreicht, ein Ausweg. Der Server sieht, welche Seiten du öffnest: Nutze nur einen, dem du vertraust. Auch DNS-Abfragen laufen darüber, dein Anbieter sieht also keine davon, und das Hauptfenster zeigt die Adresse, die Websites sehen.
- **Meine Verbindung teilen** (Server und Teilen, Computer; aus, bis du es einschaltest): Wem du den Link gibst, der nutzt dein Internet über Shroudly, mit **Eigener Server** oder einer beliebigen Shadowsocks-App, im selben Netz sofort, über das Internet dort, wo dein Router einen Weg herein öffnet. Sie erreichen nur Seiten, nie deinen Computer oder dein Heimnetz; was sie öffnen, geht über deine Verbindung hinaus, gib den Link also nur Leuten, denen du vertraust. **Neuer Link** beendet den alten Link sofort.
- **Shroudly teilen** (Android, Info; das APK von GitHub): schickt die App selbst per Bluetooth, einer App zum Teilen in der Nähe oder einem Messenger an ein anderes Telefon, für den Fall, dass ihre Download-Seite nicht erreichbar ist.
- **Menschen in zensierten Ländern helfen** (Server und Teilen): Solange das an ist, nutzen Menschen in Ländern, die das Internet zensieren, ein wenig der Verbindung dieses Computers, um die Sperren zu umgehen. Für dich ist es sicher: Sie erreichen weder diesen Computer noch dein Netzwerk, was sie öffnen, bleibt verschlüsselt, und die Websites, die sie öffnen, sehen nie deine Adresse. Nichts wird aufgezeichnet, und deine Verbindung wird nur genutzt, während jemandem geholfen wird. So funktioniert es: Sie kommen über Snowflake des Tor-Netzwerks, deshalb verlässt das, was sie öffnen, das Netz über Tors Server, nicht über deine.
- **Menschen in zensierten Ländern helfen** (Android, iPhone, iPad: Info): Menschen in Ländern, die das Internet zensieren, können ein wenig der Verbindung dieses Telefons nutzen, um die Sperren zu umgehen. Auf einem Telefon macht das eine kostenlose App, die dafür gemacht ist, und dort schaltest du es ein und aus: Psiphons Conduit oder Orbots Kindness Mode. Für dich ist es sicher: Sie erreichen weder dein Telefon noch dein Netzwerk, und die Websites, die sie öffnen, sehen nie deine Adresse.
- **Shroudly beenden:** beendet den Schutz und stellt alle Einstellungen wieder her.
- **Unter Android**, in **Optionen**: **Mich bei der Live-Zahl mitzählen** (siehe Datenschutz) und **Werbung und Tracker blockieren** (nicht in der Google-Play-Version); der Rest steht im Android-Abschnitt oben. Die App folgt der Sprache des Telefons (ab Android 13 kannst du in den Systemeinstellungen auch nur für Shroudly eine Sprache wählen).

## Wenn sich etwas nicht öffnet

Geh diese Punkte der Reihe nach durch; die meisten Probleme sind bei einem davon gelöst.

1. **Aktualisieren.** Vergleiche die Version auf der Seite **Info** mit der neuesten veröffentlichten Version.
2. **Immer nur ein Tool verwenden.** Andere Umgehungs-Tools und VPNs (GoodbyeDPI, zapret, SplitWire, WARP, VPN-Apps) verändern dieselben Verbindungen oder den System-Proxy. Wenn Shroudly eines davon bemerkt, steht das im **Protokoll**. Schließe die anderen und klicke dann erneut auf **Schutz starten**.
3. **Schutz eingeschaltet lassen.** Jedes Beenden und Neustarten unterbricht die verbundenen Apps.
4. **Lass Shroudly fertig werden.** Es schaltet das Nötige von selbst ein, auch für Discord, Roblox und Roblox Studio, und sagt es dir in einer Zeile. Wenn dein Computer für die Option **Erweiterter Modus** um Erlaubnis fragt, erlaube es. Wenn Shroudly dich bittet, Roblox Studio neu zu öffnen, speichere vorher deine Arbeit.
5. **Ein Programm ignoriert jede Proxy-Einstellung:** Schalte die Option **Erweiterter Modus** ein (Windows x64, Linux). Ist **Schutz vor DNS-Vergiftung** an, beantwortet der erweiterte Modus auch die DNS-Anfragen dieses Programms mit verschlüsseltem DNS, sodass auch per DNS gesperrte Namen aufgehen. Seit 2.6.16 bemerkt Shroudly selbst, wenn dein Netz ein solches Programm aufhält (etwa einen Discord-Bot), und schaltet dafür den erweiterten Modus ein; es nennt das Programm in einer Zeile.
6. **Die Seite öffnet sich in einem Browser, im anderen nicht:** Dieser Browser geht an Shroudly vorbei, meist wegen einer eigenen Proxy- oder VPN-Einstellung oder einer Erweiterung. Shroudly nennt den Browser in einer Zeile; schalte diese Einstellung oder Erweiterung aus oder nutze einen anderen Browser. Ist Firefox so eingestellt, dass er den System-Proxy nicht nutzt, stellt Shroudly das zurück, sobald du Firefox schließt.
7. **Immer noch nichts:** Nutze **Website testen**. Die Antwort sagt dir, wo das Problem liegt.

**Auf Android:**

- Achte darauf, dass keine andere VPN-App eingeschaltet ist. Android erlaubt nur ein VPN gleichzeitig, und sobald ein anderes eingeschaltet wird, endet der Schutz von Shroudly. Damit eine andere VPN-App eingeschaltet bleibt, wähle **Nur Proxy** unter Optionen → Modus.
- Wenn der Schutz beendet wurde, sagt dir eine Benachrichtigung, warum. Öffne Shroudly und tippe auf **Schutz starten**. Mit „Durchgehend aktives VPN“ kommt der Schutz nach einem Neustart von selbst zurück. Hat das Telefon Shroudly beendet (etwa bei gesperrtem Bildschirm), schaltet es sich von selbst wieder ein, sobald ein Netz da ist; aus bleibt es nur, wenn du es ausgeschaltet hast.
- Manche Handys beenden Apps im Hintergrund, um Akku zu sparen. Wenn der Schutz immer wieder endet, erlaube Shroudly, ohne Akku-Einschränkungen im Hintergrund zu laufen (die Einstellung heißt auf jedem Handy etwas anders).
- Eine App, die schon verbunden war, bevor du den Schutz gestartet hast, musst du eventuell schließen und neu öffnen.

## Was die Meldungen bedeuten

| Meldung | Bedeutung |
|----|----|
| *hier gesperrt, mit … geöffnet* | Die Seite ist in deinem Netz gesperrt, und Shroudly hat die Technik gefunden, die sie öffnet. Du musst nichts tun. |
| *… the browser refused the certificate the server sent after …* | Manche Schutzdienste vor Websites (etwa DDoS-Guard) lesen eine Technik falsch und antworten mit einem Zertifikat, das nicht zur Website gehört; der Browser zeigt dann einen Zertifikatsfehler. Shroudly hat die Website schon auf eine andere Technik umgestellt: Lade die Seite einmal neu. |
| *Discord ist in diesem Netz gesperrt …* / *Roblox ist in diesem Netz gesperrt …* | Shroudly hat von selbst eingeschaltet, was diese App braucht. Du musst nichts tun. |
| *Roblox kam nicht durch …* | Shroudly hat Roblox über sich neu gestartet. Tritt deinem Spiel erneut bei. |
| *Roblox Studio wurde geöffnet, bevor Shroudly es über sich leiten konnte …* | Speichere deine Arbeit, schließe Roblox Studio und öffne es neu. |
| *… braucht in diesem Netz den erweiterten Modus …* | Erlaube ihn, wenn dein Computer um Erlaubnis fragt. |
| *ließ sich mit keiner Methode öffnen* | Alle Techniken wurden abgewiesen. In Netzen, die so tief filtern, hilft meist die Option **Erweiterter Modus**. |
| *verbindet sich, dann trennt das Netz die Verbindung* | Das Netz lässt den Verbindungsaufbau zu und bricht die Verbindung dann ab. Die Option **Erweiterter Modus** kann helfen. Wenn die Adresse der Seite selbst gesperrt ist, kommt nur ein VPN durch. |
| *Die Server von … antworten in diesem Netz überhaupt nicht* | Das Netz sperrt die Server dieses Dienstes anhand ihrer Adresse (in manchen Netzen die von Roblox). Daran kommt keine Technik auf deinem Computer vorbei, nur ein VPN. |
| *antwortet nicht, während der Rest der Seite über Shroudly funktioniert* | Eine einzelne Adresse einer Seite, die ansonsten funktioniert (eine API, ein Tracker), antwortet nicht. Keine Sperre; du musst nichts tun. |
| *der Server hat die Verbindung selbst abgelehnt* | Die Seite, nicht das Netz, hat die Verbindung abgelehnt. Keine Sperre. |
| *Läuft ebenfalls: …* | Gleichzeitig läuft ein anderes Umgehungs-Tool oder VPN. Schließe eines davon. |
| *Ein anderes Programm hat den System-Proxy geändert* | Ein VPN oder ein anderes Tool hat den System-Proxy übernommen. Schließe es oder klicke auf die Schaltfläche, die Shroudly wieder als System-Proxy einträgt. |
| *Verschlüsseltes DNS ist in diesem Netz gesperrt* | Shroudly probiert von selbst weiter andere Wege aus; bis einer durchkommt, können manche Seiten langsam sein. |
| *Dein DNS-Server … antwortet nicht …* | Der in den Einstellungen gewählte DNS-Server antwortet nicht; solange antwortet das verschlüsselte DNS von Shroudly. Prüfe seine Adresse oder stelle **DNS-Server** wieder auf **Automatisch**. |
| *… wo nichts läuft* | Ein Proxy-Werkzeug, das nicht mehr läuft (ByeDPI, ein altes VPN), hat eine Einstellung hinterlassen, die auf es zeigt. Shroudly behebt selbst, was es kann (es schiebt die Dateien von Discord Drover beiseite und startet Discord neu); bei einem anderen Programm entferne den Proxy aus dessen Einstellungen oder starte das Werkzeug wieder. Bietet Shroudly an, den WinHTTP-Proxy von Windows zu entfernen, erlaube es. |
| *… läuft nicht über Shroudly: Eine eigene Proxy- oder VPN-Einstellung oder eine Erweiterung ist im Weg …* | Dieser Browser geht an Shroudly vorbei. Schalte seine eigene Proxy- oder VPN-Einstellung oder die Erweiterung aus oder nutze einen anderen Browser. |
| *Firefox ist so eingestellt, dass er den System-Proxy nicht nutzt, und läuft deshalb nicht über Shroudly …* | Schließe Firefox; Shroudly stellt ihn wieder auf den System-Proxy um. Einen Proxy, den du selbst eingetragen hast, ändert Shroudly nie. |
| *Android hat den Schutz beendet, meist weil eine andere VPN-App eingeschaltet wurde* (Android) | Schalte die andere VPN-App aus, öffne dann Shroudly und tippe auf **Schutz starten**. |
| *Der Schutz wurde wegen eines Fehlers beendet, deine Apps verbinden sich jetzt direkt …* (Android) | Öffne Shroudly und tippe erneut auf **Schutz starten**. Bis dahin verbinden sich deine Apps direkt. |
| *Zurückgebliebener Proxy in den WLAN-Einstellungen* (Android) | Der Proxy deines WLANs zeigt auf eine App, die nicht mehr läuft. Öffne in den WLAN-Einstellungen das Netzwerk und setze Proxy auf Keiner. |

## Datenschutz

Shroudly sammelt keine personenbezogenen Daten, und es gibt kein Konto. Die einzigen Stellen, mit denen Shroudly Verbindung aufnimmt, sind:

- **Die Live-Zahl**, nur wenn **Mich bei der Live-Zahl mitzählen** eingeschaltet ist und nur, solange der Schutz läuft: eine Zufallszahl, die sich bei jedem Start des Schutzes ändert (in den Optionen, am Computer wie auf Android). Weder eine Adresse noch andere Angaben werden gespeichert. Die Karte in der App entsteht aus dieser Zahl: wie viele Apps gerade in jedem Land und jeder Stadt offen sind. Das Land und die ungefähre Stadt stehen nur im Arbeitsspeicher unseres Servers, solange die App mitgezählt wird, ohne Adresse, und eine Stadt zeigt erst ab drei offenen Apps eine Zahl.
- **GitHub**, für Updates und für die Liste der gesperrten Seiten. Mit eingeschaltetem **Werbung und Tracker blockieren** auch für die Liste von Werbung und Trackern, einmal pro Woche.
- **Verschlüsselte DNS-Resolver** (etwa Cloudflare, Google und Quad9), um Namen abzufragen, solange **Schutz vor DNS-Vergiftung** eingeschaltet ist. Oder der Server, den du unter **DNS-Server** gewählt hast. Das eigene DNS deines Systems wird nur zu Namen gefragt, die diese nicht kennen (etwa ein Intranet-Name). Er wird auch zu einer Website gefragt, deren Adressen aus verschlüsseltem DNS gar nicht erreichbar sind, weil ihr Cache in deinem Land erreichbar sein kann; nie mit **Nur dieser Server**.
- **Die Update-Server von Discord**, nur wenn **Discord-App** eingeschaltet ist; dabei wird genau das abgefragt, was Discord selbst abfragen würde.
- **Die Seite selbst**, einmalig, wenn du **Website testen** verwendest oder wenn die Verbindung zu einer Seite immer wieder getrennt wird: eine gewöhnliche Anfrage nach ihrer Startseite, um zu sehen, ob die Seite dich von sich aus abweist.
- **Discord oder Roblox**, nur solange der Schutz läuft und nur, wenn die jeweilige App installiert ist, höchstens alle sechs Stunden, um festzustellen, ob dein Netz sie sperrt: eine Namensabfrage und eine Verbindung zu ihrem Server, also genau das, was die App selbst auch tut. Dabei wird nichts über dich gesendet.
- **Eigener Server**, falls du einen eingestellt hast: Jede Seite läuft über diesen Server, er sieht also, welche Seiten du öffnest (was du dort liest, bleibt verschlüsselt).
- **Dein Router**, nur solange **Meine Verbindung teilen** an ist: Er wird (per UPnP) gebeten, einen Port an deinen Computer weiterzuleiten, und damit aufzuhören, wenn das Teilen endet. Shroudly zeichnet nichts über die Leute auf, die sich verbinden, oder darüber, was sie öffnen, nur wie viele gerade verbunden sind.

Welche Technik welche gesperrte Seite geöffnet hat, wird nur auf deinem Computer und nur für begrenzte Zeit gespeichert und nie irgendwohin gesendet. Die vollständige Beschreibung mit Links zu den Datenschutzerklärungen der einzelnen Dienste steht im [README](https://github.com/umutxyp/Shroudly#privacy).

**Die Android-App** sammelt ebenfalls nichts. Sie wird in derselben Live-Zahl auf genau dieselbe Weise mitgezählt (nur solange der Schutz läuft, über die geschützte Verbindung; abschalten unter Optionen → **Mich bei der Live-Zahl mitzählen**) und nimmt sonst nur Verbindung zu den Seiten und Apps auf, die du nutzt, zu den verschlüsselten DNS-Resolvern und höchstens alle sechs Stunden zu GitHub, um nachzusehen, ob es eine neue Version gibt (in der aus der APK installierten Version; sie lädt nie von selbst etwas herunter und installiert nichts). Nichts davon wird gesichert oder auf ein anderes Gerät kopiert, weil zu ihren Daten auch gehört, welche gesperrten Seiten geöffnet wurden. Mit eingeschaltetem **Werbung und Tracker blockieren** lädt sie außerdem einmal pro Woche die Liste von Werbung und Trackern von GitHub.

**Die App-Store-App** (iPhone, iPad, Mac, Apple TV) sammelt ebenfalls nichts. Sie wird genauso mitgezählt, wenn **In der Live-Zählung mitzählen** an ist, lädt die Werbeliste nur bei eingeschaltetem **Werbung und Tracker blockieren** einmal pro Woche und verbindet sich nur bei **Über dieses Gerät helfen** mit Snowflake von Tor. Die vollständige Richtlinie: [codeshare.me/projects/shroudly/privacy](https://codeshare.me/projects/shroudly/privacy).

## Ein Problem melden

1. Stelle sicher, dass du die neueste Version hast und kein anderes Umgehungs-Tool oder VPN läuft.
2. Lass das Problem auftreten, öffne dann **Protokoll** und drücke **Protokoll kopieren** (auch im Menü des Symbols im Infobereich): Deine Version, dein System und der neueste Teil des Protokolls kommen in die Zwischenablage, kurz genug für eine Nachricht. **Protokoll speichern** speichert das ganze Protokoll als Textdatei in deinem Download-Ordner, zum Anhängen an ein Issue. Unter Android öffne **Info** und tippe auf **Protokoll teilen**. Nichts wird von selbst irgendwohin gesendet.
3. Eröffne ein Issue unter <https://github.com/umutxyp/Shroudly/issues/new>. Gib an, welche Seite oder welches Programm nicht funktioniert, welches Betriebssystem du nutzt und wer dein Internetanbieter ist, und füge das Protokoll ein. Das Protokoll enthält die Namen der Seiten, die du geöffnet hast; entferne alle, die du nicht teilen möchtest.

**Sicherheitsprobleme** (alles, was Nutzern schaden könnte) solltest du nicht öffentlich melden. Melde sie vertraulich unter <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Sicherheit und offizielle Quellen

Shroudly wird ausschließlich auf der [Releases-Seite](https://github.com/umutxyp/Shroudly/releases) dieses Projekts und unter <https://codeshare.me/projects/shroudly> veröffentlicht. Jede Version wird von GitHub Actions aus dem öffentlichen Quellcode gebaut, und jedes Paket wird vor der Veröffentlichung auf seinem jeweiligen System installiert und gestartet. Lade Shroudly niemals woanders herunter. Niemand aus dem Projekt wird dich jemals nach einem Passwort oder einem Token fragen oder dich bitten, eine Datei auszuführen, die er dir schickt.

Die Android-APK wird immer mit demselben Schlüssel des Projekts signiert; ihr Fingerabdruck steht oben im Abschnitt Android, und die [Richtlinie zur Codesignierung](https://github.com/umutxyp/Shroudly#code-signing-policy) beschreibt, wie die Versionen signiert werden.

## Über Shroudly

Shroudly stammt von **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), einem Unternehmen, das Software für Online-Communities baut und den Kern dieser Software kostenlos hält. Entwickelt wird es von **[Umut Bayraktar](https://github.com/umutxyp)**. Der Quellcode steht unter der MIT-Lizenz.

Die Engine, `shroudly-core`, ist von Grund auf in C geschrieben. Ihre Techniken stützen sich auf die öffentliche Forschung hinter GoodbyeDPI und zapret, wurden aber unabhängig neu implementiert; die Sperrseiten von Zensoren erkennt sie anhand der offenen Daten von [OONI](https://ooni.org/). Die Projektseite findest du unter <https://codeshare.me/projects/shroudly>.

*Shroudly — Unsichtbar. Unaufhaltsam.*

## Shroudly folgen

Neuigkeiten über Sperren, neue Versionen und Wege hindurch zuerst. Folgen und Teilen bringt Shroudly zu den Menschen, die es brauchen, und kostet nichts.

- **Umut Bayraktar, der Entwickler von Shroudly:** [Instagram](https://instagram.com/umutxyp) · [YouTube](https://youtube.com/@umutxyp) · [TikTok](https://tiktok.com/@umutxyp) · [X](https://x.com/devbayraktar) · [Telegram](https://t.me/umutxyp) · [GitHub](https://github.com/umutxyp) · [LinkedIn](https://linkedin.com/in/umutxyp) · [Facebook](https://facebook.com/umutxyp)
- **Codeshare, die Macher von Shroudly:** [Instagram](https://instagram.com/codeshareme) · [X](https://x.com/codeshareme) · [Discord](https://discord.gg/BhdgVfsFVC) · [LinkedIn](https://www.linkedin.com/company/codeshareme) · [Facebook](https://www.facebook.com/codeshareme) · [GitHub](https://github.com/codeshareme) · [codeshare.me](https://codeshare.me)

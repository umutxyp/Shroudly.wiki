# Shroudly: Benutzerhandbuch

**Shroudly** ist eine kostenlose Open-Source-Desktop-App für Windows, macOS und Linux, die durch Internetzensur gesperrte Websites und Apps öffnet. Shroudly ist kein VPN: Es gibt keinen Server dazwischen, kein Konto und nichts einzurichten. Wenn du Shroudly schließt, ist dein Computer genau so wie vorher.

## Was Shroudly macht

Die meisten Internetfilter entscheiden anhand des ersten Pakets jeder Verbindung, was sie sperren. Dieses Paket enthält den Namen der Seite, die du aufrufst (bei TLS die „SNI“, bei HTTP der „Host“). Shroudly startet auf deinem eigenen Computer einen kleinen Proxy und schickt dieses erste Paket in einer Form, die der Filter nicht lesen kann, während es bei der echten Seite unverändert ankommt. Viele Filter beantworten außerdem Namensabfragen (DNS) mit falschen Adressen; Shroudly fragt Namen über verschlüsseltes DNS ab, sodass dich diese falschen Antworten nicht mehr erreichen.

- **Dein Datenverkehr geht weiterhin direkt zur echten Seite.** Nichts läuft über fremde Server, deshalb bleibt die Geschwindigkeit gleich.
- **Shroudly findet selbst heraus, was funktioniert.** Für jede gesperrte Seite probiert es seine Techniken der Reihe nach aus, verwendet die, die funktioniert, und merkt sie sich.
- **Shroudly behebt selbst, was es beheben kann.** Wenn Shroudly sieht, was im Weg ist (Discord oder Roblox in deinem Netz gesperrt, ein Programm, das an Shroudly vorbei geöffnet wurde und hängt, eine Seite, die den Erweiterten Modus braucht), schaltet es das Nötige ein und sagt es dir in einer Zeile. Du musst in den Optionen nichts suchen.
- **Verbindungen, die nicht gesperrt sind, werden unverändert durchgereicht.**
- **Shroudly ändert nichts dauerhaft.** Solange der Schutz läuft, stellt Shroudly den System-Proxy auf sich selbst um; wenn du den Schutz beendest, Shroudly beendest oder dich abmeldest, und sogar nach einem Absturz, wird die vorherige Einstellung wiederhergestellt.

## Was Shroudly nicht kann

- **Es verbirgt deine Adresse nicht.** Shroudly ist kein VPN. Ein Dienst, der Nutzer aus deinem Land von sich aus ablehnt (wegen eigener Regeln oder wegen Sanktionen), lehnt dich weiterhin ab. Shroudly sagt dir, wenn eine Seite dich von sich aus abweist, damit du es nicht weiter versuchst.
- **Eine komplett gesperrte Adresse erreicht es nicht.** Wenn das Netz nicht den Namen der Seite, sondern ihre IP-Adresse selbst sperrt, kommt nur ein VPN oder ein ähnlicher Tunnel durch.

## Download und Installation

Diese Links laden immer die neueste Version herunter:

| System | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 oder neuer** | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Installer (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 oder neuer** | [Intel-Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Jede Linux-Distribution** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** Führe den Installer aus. Wenn Windows warnt, dass die App von einem unbekannten Herausgeber stammt, wähle **Weitere Informationen → Trotzdem ausführen**.
- **macOS:** Öffne die `.dmg`-Datei und ziehe Shroudly in den Ordner „Programme“. Wenn macOS die App nicht öffnet, versuche es einmal, gehe dann zu **Systemeinstellungen → Datenschutz & Sicherheit** und wähle **Dennoch öffnen**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, dann die Datei starten.

Linux benötigt glibc 2.28 oder neuer (Debian 10, Ubuntu 18.04, Fedora 29 oder neuer). Administratorrechte sind nicht nötig, außer für den Erweiterten Modus.

**Updates installieren sich von selbst.** Shroudly sucht beim Start und danach jede halbe Stunde nach einer neuen Version, lädt sie im Hintergrund herunter und installiert sie beim nächsten Neustart. Läuft gerade ein Spiel oder ein Discord-Anruf über Shroudly, wartet Shroudly damit, bis sie beendet sind.

## Der erste Start

1. Öffne Shroudly und klicke auf **Schutz starten**.
2. Öffne die Seite, die gesperrt war. Beim ersten Mal braucht Shroudly eventuell einen Moment, um die Technik zu finden, die dein Netz erfordert; danach öffnet sich die Seite sofort.
3. Wenn Shroudly eine kurze Zeile zu etwas zeigt, das es eingeschaltet oder neu gestartet hat, war das die Lösung: Du musst nichts weiter tun.
4. Zum Beenden klickst du auf **Schutz beenden**. Alles wird wieder so, wie es war.

Wenn du das Fenster schließt, läuft Shroudly im Hintergrund weiter, mit einem Symbol im Infobereich (unter macOS in der Menüleiste). Shroudly merkt sich, ob du den Schutz eingeschaltet gelassen hast, und kommt nach einem Neustart im selben Zustand wieder. Mit **Bei Anmeldung starten** startet es zusammen mit deinem Computer.

## Die Optionen

- **Sprache:** Die App folgt deiner Systemsprache; hier kannst du sie ändern.
- **Automatikmodus:** findet für jede gesperrte Seite selbst eine funktionierende Technik. Lass ihn eingeschaltet. **Umgehungsstrategie** ist die Technik, mit der begonnen wird; ändern musst du sie nur selten.
- **Schutz vor DNS-Vergiftung:** fragt Namen über verschlüsseltes DNS ab, damit falsche Antworten aus deinem Netz dich nicht erreichen. Lass ihn eingeschaltet.
- **Routing:** **Alle Seiten (empfohlen)** leitet jede Seite über Shroudly, sodass eine gesperrte Seite funktioniert, ohne dass du sie vorher angeben musst; Seiten, die nicht gesperrt sind, werden unverändert durchgereicht. **Nur gelistete Seiten** leitet nur die Seiten einer Liste über Shroudly; die Liste wird automatisch aktuell gehalten, und du kannst auch deine eigene schreiben.
- **Discord-App** (Windows, macOS): Die Discord-App sucht vor dem Öffnen nach Updates, und diese Prüfung ignoriert den System-Proxy. In einem gefilterten Netz kann Discord deshalb bei der Update-Suche („Checking for updates“) hängen bleiben. Diese Option leitet Discord über Shroudly, indem sie eine Zeile in die Einstellungsdatei von Discord einfügt; beim Ausschalten wird die Zeile wieder entfernt. Shroudly schaltet sie von selbst ein, wenn Discord in deinem Netz gesperrt ist, und startet ein hängendes Discord neu; ein Discord, das schon funktioniert, bleibt unberührt.
- **Spiele und Apps (Roblox)** (Windows, macOS): Manche Programme ignorieren den System-Proxy, richten sich aber nach der Einstellung `HTTPS_PROXY`, darunter Roblox, Roblox Studio und ihre Installer. Diese Option leitet sie über Shroudly. Shroudly schaltet sie von selbst ein, wenn Roblox in deinem Netz gesperrt ist, und startet den Roblox Player oder den Installer erneut über sich, wenn einer davon an Shroudly vorbei geöffnet wurde. Shroudly schließt Roblox Studio nie, weil darin ungespeicherte Arbeit stecken kann: Wenn Shroudly dich darum bittet, speichere deine Arbeit, schließe Studio und öffne es neu.
- **Erweiterter Modus** (Windows x64, Linux): für Netze, die ganze Verbindungen verfolgen und nicht nur deren Aufbau. Er arbeitet direkt mit den Paketen und erreicht deshalb auch Programme, die jede Proxy-Einstellung ignorieren. Shroudly schaltet ihn von selbst ein, wenn eine Seite ihn braucht, und sagt dir vorher, warum; erlaube es, wenn dein Computer nach Administratorrechten fragt. Wenn er ausgeschaltet wird oder du Shroudly beendest, macht er alles wieder rückgängig.
- Eine Option, die du selbst ausschaltest, bleibt zwei Wochen lang aus; danach kann Shroudly sie wieder einschalten, wenn dasselbe Problem zurückkommt.
- **Website testen:** Gib die Adresse einer Seite ein; Shroudly probiert alle Techniken daran aus und sagt dir, was sie sperrt, welche Technik funktioniert oder ob die Seite dich von sich aus ablehnt.
- **Updates automatisch installieren**, **Benachrichtigungen anzeigen**, **Mich bei der Live-Zahl mitzählen** (eine anonyme Zählung der laufenden Kopien; siehe Datenschutz), **In den Infobereich minimieren** und **Symbol im Infobereich anzeigen**: Ist das Symbol ausgeblendet, starte Shroudly erneut, um sein Fenster zu öffnen.
- **Shroudly beenden:** beendet den Schutz und stellt alle Einstellungen wieder her.

## Wenn sich etwas nicht öffnet

Geh diese Punkte der Reihe nach durch; die meisten Probleme sind bei einem davon gelöst.

1. **Aktualisieren.** Vergleiche die Version auf der Seite **Info** mit der neuesten veröffentlichten Version.
2. **Immer nur ein Tool verwenden.** Andere Umgehungs-Tools und VPNs (GoodbyeDPI, zapret, SplitWire, WARP, VPN-Apps) verändern dieselben Verbindungen oder den System-Proxy. Wenn Shroudly eines davon bemerkt, steht das im **Protokoll**. Schließe die anderen und klicke dann erneut auf **Schutz starten**.
3. **Schutz eingeschaltet lassen.** Jedes Beenden und Neustarten unterbricht die verbundenen Apps.
4. **Lass Shroudly fertig werden.** Es schaltet das Nötige von selbst ein, auch für Discord, Roblox und Roblox Studio, und sagt es dir in einer Zeile. Wenn dein Computer für die Option **Erweiterter Modus** um Erlaubnis fragt, erlaube es. Wenn Shroudly dich bittet, Roblox Studio neu zu öffnen, speichere vorher deine Arbeit.
5. **Ein Programm ignoriert jede Proxy-Einstellung:** Schalte die Option **Erweiterter Modus** ein (Windows x64, Linux). Wenn die Namen des Programms auch per DNS gesperrt sind, stelle das DNS deines Systems auf ein verschlüsseltes um, zum Beispiel `1.1.1.1` mit eingeschaltetem DNS über HTTPS.
6. **Immer noch nichts:** Nutze **Website testen**. Die Antwort sagt dir, wo das Problem liegt.

## Was die Meldungen bedeuten

| Meldung | Bedeutung |
|----|----|
| *hier gesperrt, mit … geöffnet* | Die Seite ist in deinem Netz gesperrt, und Shroudly hat die Technik gefunden, die sie öffnet. Du musst nichts tun. |
| *Discord ist in diesem Netz gesperrt …* / *Roblox ist in diesem Netz gesperrt …* | Shroudly hat von selbst eingeschaltet, was diese App braucht. Du musst nichts tun. |
| *Roblox kam nicht durch …* | Shroudly hat Roblox über sich neu gestartet. Tritt deinem Spiel erneut bei. |
| *Roblox Studio wurde geöffnet, bevor Shroudly es über sich leiten konnte …* | Speichere deine Arbeit, schließe Roblox Studio und öffne es neu. |
| *… braucht in diesem Netz den erweiterten Modus …* | Erlaube ihn, wenn dein Computer um Erlaubnis fragt. |
| *ließ sich mit keiner Methode öffnen* | Alle Techniken wurden abgewiesen. In Netzen, die so tief filtern, hilft meist die Option **Erweiterter Modus**. |
| *verbindet sich, dann trennt das Netz die Verbindung* | Das Netz lässt den Verbindungsaufbau zu und bricht die Verbindung dann ab. Die Option **Erweiterter Modus** kann helfen. Wenn die Adresse der Seite selbst gesperrt ist, kommt nur ein VPN durch. |
| *antwortet nicht, während der Rest der Seite über Shroudly funktioniert* | Eine einzelne Adresse einer Seite, die ansonsten funktioniert (eine API, ein Tracker), antwortet nicht. Keine Sperre; du musst nichts tun. |
| *der Server hat die Verbindung selbst abgelehnt* | Die Seite, nicht das Netz, hat die Verbindung abgelehnt. Keine Sperre. |
| *Läuft ebenfalls: …* | Gleichzeitig läuft ein anderes Umgehungs-Tool oder VPN. Schließe eines davon. |
| *Ein anderes Programm hat den System-Proxy geändert* | Ein VPN oder ein anderes Tool hat den System-Proxy übernommen. Schließe es oder klicke auf die Schaltfläche, die Shroudly wieder als System-Proxy einträgt. |
| *Verschlüsseltes DNS ist in diesem Netz gesperrt* | Shroudly probiert von selbst weiter andere Wege aus; bis einer durchkommt, können manche Seiten langsam sein. |

## Datenschutz

Shroudly sammelt keine personenbezogenen Daten, und es gibt kein Konto. Die einzigen Stellen, mit denen Shroudly Verbindung aufnimmt, sind:

- **Die Live-Zahl**, nur wenn **Mich bei der Live-Zahl mitzählen** eingeschaltet ist und nur, solange der Schutz läuft: eine Zufallszahl, die sich bei jedem Start der App ändert. Weder eine Adresse noch andere Angaben werden gespeichert.
- **GitHub**, für Updates und für die Liste der gesperrten Seiten.
- **Verschlüsselte DNS-Resolver** (etwa Cloudflare, Google und Quad9), um Namen abzufragen, solange **Schutz vor DNS-Vergiftung** eingeschaltet ist.
- **Die Update-Server von Discord**, nur wenn **Discord-App** eingeschaltet ist; dabei wird genau das abgefragt, was Discord selbst abfragen würde.
- **Die Seite selbst**, einmalig, wenn du **Website testen** verwendest oder wenn die Verbindung zu einer Seite immer wieder getrennt wird: eine gewöhnliche Anfrage nach ihrer Startseite, um zu sehen, ob die Seite dich von sich aus abweist.
- **Discord oder Roblox**, nur solange der Schutz läuft und nur, wenn die jeweilige App installiert ist, höchstens alle sechs Stunden, um festzustellen, ob dein Netz sie sperrt: eine Namensabfrage und eine Verbindung zu ihrem Server, also genau das, was die App selbst auch tut. Dabei wird nichts über dich gesendet.

Welche Technik welche gesperrte Seite geöffnet hat, wird nur auf deinem Computer und nur für begrenzte Zeit gespeichert und nie irgendwohin gesendet. Die vollständige Beschreibung mit Links zu den Datenschutzerklärungen der einzelnen Dienste steht im [README](https://github.com/umutxyp/Shroudly#privacy).

## Ein Problem melden

1. Stelle sicher, dass du die neueste Version hast und kein anderes Umgehungs-Tool oder VPN läuft.
2. Lass das Problem auftreten, öffne dann das **Protokoll** und kopiere alles vom Beginn der Sitzung bis nach dem Problem.
3. Eröffne ein Issue unter <https://github.com/umutxyp/Shroudly/issues/new>. Gib an, welche Seite oder welches Programm nicht funktioniert, welches Betriebssystem du nutzt und wer dein Internetanbieter ist, und füge das Protokoll ein. Das Protokoll enthält die Namen der Seiten, die du geöffnet hast; entferne alle, die du nicht teilen möchtest.

**Sicherheitsprobleme** (alles, was Nutzern schaden könnte) solltest du nicht öffentlich melden. Melde sie vertraulich unter <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Sicherheit und offizielle Quellen

Shroudly wird ausschließlich auf der [Releases-Seite](https://github.com/umutxyp/Shroudly/releases) dieses Projekts und unter <https://shroudly.codeshare.me> veröffentlicht. Jede Version wird von GitHub Actions aus dem öffentlichen Quellcode gebaut, und jedes Paket wird vor der Veröffentlichung auf seinem jeweiligen System installiert und gestartet. Lade Shroudly niemals woanders herunter. Niemand aus dem Projekt wird dich jemals nach einem Passwort oder einem Token fragen oder dich bitten, eine Datei auszuführen, die er dir schickt.

## Über Shroudly

Shroudly stammt von **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), einem Unternehmen, das Software für Online-Communities baut und den Kern dieser Software kostenlos hält. Entwickelt wird es von **[Umut Bayraktar](https://github.com/umutxyp)**. Der Quellcode steht unter der MIT-Lizenz.

Die Engine, `shroudly-core`, ist von Grund auf in C geschrieben. Ihre Techniken stützen sich auf die öffentliche Forschung hinter GoodbyeDPI und zapret, wurden aber unabhängig neu implementiert; die Sperrseiten von Zensoren erkennt sie anhand der offenen Daten von [OONI](https://ooni.org/). Die Projektseite findest du unter <https://codeshare.me/projects/shroudly>.

*Shroudly — Unsichtbar. Unaufhaltsam.*

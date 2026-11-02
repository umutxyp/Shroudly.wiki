# Internet-Abschaltungen: was noch hilft

Manchmal sperrt ein Land nicht einzelne Seiten, sondern kappt die Verbindung zum Rest der Welt, während Seiten im eigenen Land weiter funktionieren. Shroudly bemerkt das von selbst und sagt **„Nur das Netz dieses Landes funktioniert“**. Diese Seite erklärt, was das bedeutet, was Shroudly dann kann und was nicht, und was du vorbereiten kannst.

## Was eine Abschaltung ist

- **Filterung:** Manche Seiten und Apps sind gesperrt, der Rest des Internets funktioniert. Daran kommt Shroudly jeden Tag vorbei.
- **Nur das nationale Netz:** Die Verbindung zum Rest der Welt ist gekappt. Seiten und Apps im Land (Banken, lokale Nachrichten, lokale Messenger) öffnen sich noch, alles im Ausland nicht. Shroudly prüft das, indem es bekannte Seiten im Land mit ihren echten Zertifikaten öffnet; die Anmeldeseite eines Hotels oder Cafés wird so nicht damit verwechselt.
- **Vollständige Abschaltung:** Nichts funktioniert, nicht einmal Seiten im Land.

Keine App kann eine Verbindung herstellen, die es nicht gibt. Shroudlys Techniken kommen an Filtern vorbei, die den Verkehr untersuchen; einen gekappten Weg können sie nicht wieder öffnen. Kommt die Welt zurück, macht Shroudly von selbst weiter: Du musst nichts neu starten.

## Was noch hilft, wenn nur das nationale Netz funktioniert

Eine Abschaltung kappt die gewöhnlichen Verbindungen des Landes zur Welt, aber selten alle: Manche Rechenzentren, Firmen und Anschlüsse (und Satellitenverbindungen) erreichen sie vielleicht noch. Über einen davon erreichst auch du die Welt.

### Eigener Server

Hast du die Adresse eines Servers, der die Welt noch erreicht, kann Shroudly alles darüber senden.

1. Hol dir seinen Link von jemandem, dem du vertraust. Shroudly nimmt `socks5://…`-, `http://…`- und Shadowsocks-`ss://…`-Links, wie sie dafür weitergegeben werden.
2. **Computer:** Optionen → Server und Teilen → **Eigener Server**. **Android:** Optionen → Erweitert → **Eigener Server**. **iPhone, iPad:** Optionen → **Eigener Server**.
3. Füge den Link ein und drücke **Verwenden**. Shroudly öffnet zuerst eine Seite darüber und sagt dir, ob es funktioniert, und wenn nicht, warum (keine Antwort, falsches Passwort, ein Server, der keine Seiten durchlässt).

Solange er eingestellt ist, läuft jede Seite über diesen Server, und Shroudlys eigene Techniken wirken auf dem Weg dorthin weiter. Hört der Server auf zu funktionieren, sagt das Hauptfenster es; **Nicht mehr verwenden** schaltet ihn ab.

Der Server kann sehen, welche Seiten du öffnest (nicht, was du dort liest; das bleibt verschlüsselt). Nutze nur einen Server, dessen Betreiber du vertraust.

### Meine Verbindung teilen

Erreicht **deine** Verbindung die Welt noch (ein anderer Anbieter, ein Arbeitsplatz, ein Rechenzentrum, eine Satellitenverbindung), kannst du Leute, denen du vertraust, sie über Shroudly nutzen lassen.

1. Computer: Optionen → Server und Teilen → **Meine Verbindung teilen** und einschalten. Dein System fragt vielleicht, ob Shroudly Verbindungen annehmen darf: Erlaube es.
2. Shroudly zeigt einen Link (`ss://…`). Kopiere ihn und gib ihn den Leuten, denen du vertraust: über einen Messenger, der im Land funktioniert, persönlich oder auf einem Zettel.
3. Sie tragen ihn in Shroudly (Computer oder Android) unter **Eigener Server** ein oder in einer beliebigen Shadowsocks-App (v2rayNG, Hiddify, Shadowrocket, sing-box und andere).

- **Im selben Netz** (dasselbe WLAN, dasselbe Gebäude) funktioniert der Link sofort.
- **Über das Internet** funktioniert er nur, wenn dein Router einen Weg herein öffnet (Shroudly bittet ihn per UPnP darum) und dein Anbieter dir eine eigene Adresse gibt. Viele Mobil- und manche Festnetzanschlüsse teilen eine Adresse unter vielen Kunden; dann können ihn nur Leute im selben Netz nutzen, und Shroudly sagt das.
- **Neuer Link** erstellt einen neuen Link und beendet den alten sofort, falls ein Link an jemanden gegangen ist, an den er nicht gehen sollte.

Was sie öffnen, geht über **deine** Verbindung hinaus. Gib den Link nur Leuten, denen du vertraust: Du könntest für das verantwortlich gemacht werden, was damit getan wird. Shroudly zeichnet nichts darüber auf, was sie öffnen, nur wie viele Leute gerade verbunden sind. Wer den Link nutzt, erreicht nie deinen Computer oder dein Heimnetz (Router, Drucker, andere Geräte), nur Seiten im Internet.

## Vor einer Abschaltung vorbereiten

- **Installiere Shroudly jetzt und halte es aktuell.** Während einer Abschaltung ist seine Download-Seite im Ausland nicht erreichbar.
- **Bewahre das Installationsprogramm auf.** Speichere das Android-APK und das Installationsprogramm für deinen Computer auf deinem Telefon, deinem Computer und einem USB-Stick. Gib Familie und Freunden Kopien: Ein APK kann ohne Internet von Telefon zu Telefon gehen (Bluetooth, Kabel, eine App zum Teilen in der Nähe). Auf Android erledigt das Info → **Shroudly teilen** für dich (beim APK von GitHub).
- **Halte Links bereit.** Betreibt jemand, dem du vertraust, einen Server, hol dir seinen Link, bevor du ihn brauchst.
- **Wisse, wer teilen kann.** Freunde mit einer Verbindung, die bestehen bleiben könnte (ein anderer Anbieter, die Arbeit, ein Rechenzentrum), können **Meine Verbindung teilen** für dich einschalten.
- **Nachrichten ohne Internet:** [Briar](https://briarproject.org/) sendet Nachrichten über Bluetooth und WLAN zwischen Telefonen in der Nähe, ganz ohne Internet. Installiere es, solange es geht.
- **Speichere, was du brauchen könntest:** Offline-Karten, wichtige Dokumente, Kontakte.

## Wenn gar nichts funktioniert

- **Briar** hält Telefone in der Nähe ohne Internet in Verbindung.
- **Toosheh** ([toosheh.org](https://www.toosheh.org/)) sendet Nachrichten und Dateien über gewöhnliches Satellitenfernsehen: Mit einer Satellitenschüssel und einem Receiver empfängst du ohne jede Internetverbindung. Es empfängt nur; zurücksenden kannst du damit nichts.
- **Radio und Satellitenfernsehen** bringen weiter Nachrichten von außen.

## Satelliteninternet

Satelliteninternet (Starlink und andere) läuft nicht über das Netz des Landes, deshalb kappt eine nationale Abschaltung es nicht. Aber die Schüssel und ihre Nutzung können dort, wo du lebst, verboten sein, ihr Signal kann geortet werden, und Terminals und „Satelliten-VPNs“ werden oft zu hohen Preisen verkauft, manchmal von Betrügern. Wenn du darüber nachdenkst, kenne zuerst das Gesetz und das Risiko; zahle wenig und teste, bevor du mehr zahlst. Wer eine Satellitenverbindung hat, kann mit **Meine Verbindung teilen** ein paar vertrauten Leuten in der Nähe die Nutzung erlauben.

## Andere Werkzeuge

[Tor Browser](https://www.torproject.org/) (mit Snowflake-Brücken), [Psiphon](https://psiphon.ca/) und [Lantern](https://lantern.io/) sind kostenlose Werkzeuge gegen Zensur aus anderen Projekten. Wie Shroudly brauchen sie irgendeine Verbindung nach außen; während einer Abschaltung, in der nur das nationale Netz läuft, funktionieren sie nur dort, wo es eine solche Verbindung noch gibt.

## Menschen in zensierten Ländern helfen

- **Windows, macOS, Linux** (Optionen → Server und Teilen → **Menschen in zensierten Ländern helfen**): Solange das an ist, nutzen Menschen in Ländern, die das Internet zensieren, ein wenig der Verbindung dieses Computers, um die Sperren zu umgehen. Für dich ist es sicher: Sie erreichen weder diesen Computer noch dein Netzwerk, was sie öffnen, bleibt verschlüsselt, und die Websites, die sie öffnen, sehen nie deine Adresse. Nichts wird aufgezeichnet, und deine Verbindung wird nur genutzt, während jemandem geholfen wird. So funktioniert es: Sie kommen über Snowflake des Tor-Netzwerks, deshalb verlässt das, was sie öffnen, das Netz über Tors Server, nicht über deine.
- **Android** (Info → **Menschen in zensierten Ländern helfen**): Menschen in Ländern, die das Internet zensieren, können ein wenig der Verbindung dieses Telefons nutzen, um die Sperren zu umgehen. Auf einem Telefon macht das eine kostenlose App, die dafür gemacht ist, und dort schaltest du es ein und aus: Psiphons Conduit oder Orbots Kindness Mode. Für dich ist es sicher: Sie erreichen weder dein Telefon noch dein Netzwerk, und die Websites, die sie öffnen, sehen nie deine Adresse.
- **iPhone, iPad** (Info → **Menschen in zensierten Ländern helfen**): Menschen in Ländern, die das Internet zensieren, können ein wenig der Verbindung dieses Geräts nutzen, um die Sperren zu umgehen. Auf iPhone und iPad macht das Psiphons kostenlose App Conduit, und dort schaltest du es ein und aus. Für dich ist es sicher: Sie erreichen weder dein Gerät noch dein Netzwerk, und die Websites, die sie öffnen, sehen nie deine Adresse.

## Sicherheit

- Das Internet im Land wird während einer Abschaltung genau überwacht. Was du über inländische Apps und Seiten sendest, können die Behörden lesen.
- Shroudly sendet niemandem etwas über dich (siehe die [Anleitung](Guide-de#datenschutz)). Der Server, den du unter **Eigener Server** wählst, sieht, welche Seiten du öffnest; die Leute, mit denen du teilst, nutzen deine Verbindung.
- Lade Shroudly nur von seinen [offiziellen Seiten](Guide-de#sicherheit-und-offizielle-quellen) herunter, oder nimm es von jemandem, dem du vertraust und der das getan hat.

[← Zurück zur Anleitung](Guide-de)

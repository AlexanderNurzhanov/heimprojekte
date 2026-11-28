---
name: project-firetv-kinderzimmer-2026-11-17
description: "Fire TV Stick 3. Gen. (192.168.178.86) fuer den Samsung im Kinderzimmer entruempeln: Stand, Backup, Rueckweg, was auf Fire OS nicht geht."
metadata:
  node_type: memory
  type: project
  originSessionId: 38cff32b-6ad3-425e-b49e-2be471662c4b
  modified: 2026-11-17T09:47:30.317Z
---

Heimprojekt, nichts mit MiOS. Begonnen 17.11.2026, parallel zu [[project-vaha-spiegel-entruempeln-2026-11-17]]. Vorgehen wie bei [[project-philips-tv-debloat-2026-11-15]].

## Anlass
- Samsung UE49MU6199 im Kinderzimmer (Tizen, Firmware T-KTMDEUC-1410.1) haengt und verliert das WLAN. Tizen laesst sich nicht per ADB entruempeln, kein Launcher-Tausch. Loesung: Fire TV Stick des Users am HDMI, Samsung nur noch als Bildschirm.

## Geraet (17.11.2026 ausgelesen)
- Fire TV Stick 3. Gen. 2020, Modell `AFTSSS`, Codename `sheldonp`, Fire OS 7.7.1.7 (Build PS7717.5746N), Android 9. IP `192.168.178.86`, ADB Port 5555, Rechner am Stick freigegeben.
- Nur 922 MB RAM, Swap schon kurz nach dem Start fast voll. Das Geraet bleibt knapp, egal was man abschaltet.
- Installiert u. a.: Netflix, Disney+, waipu, YouTube, Apple TV, discovery+, ZDF, Sky/WOW, Pluto, Netzkino.

## Grenzen auf Fire OS
- `com.amazon.tv.launcher` ist geschuetzt und behaelt die Home-Taste. Der werbefreie Launcher vom Philips geht hier nicht; Werbebanner und Prime-Reihen des Amazon-Startbildschirms bleiben. Nur Entruempeln.
- Laut Repo auf Fire OS 7 geschuetzt, nicht versuchen: `com.amazon.minerva.client.api`, `com.amazon.device.logmanager`, `com.amazon.device.crashmanager`, `com.amazon.diode`, `com.fireos.usagestats.proxy`, `com.amazon.ftvads.deeplinking`, `com.amazon.device.metrics`, `com.amazon.tv.csapp`.

## Referenz
- Erprobte Liste fuer genau dieses Modell und denselben Fire-OS-Stand: `~/philips-tv-backup/cleanyourtv/examples/amazon-fire-tv-stick-2020/debloat.txt`.

## Backup und Rueckweg
- `~/firetv-kinderzimmer-backup/2026-11-17_vorher/` (Paketlisten, Einstellungen, getprop, meminfo), Protokoll `aenderungen.txt`, Rueckweg `wiederherstellen.sh [IP]` (nur Syntax geprueft).

## Durchgefuehrt
- 17.11.2026 Stufe 1: 29 Pakete deaktiviert (Amazon-Telemetrie, Inhaltserkennung ACR, WLAN-Passwort-Upload `wifilocker`, Werbe-/Empfehlungsdienste, Shopping, Fire-TV-Channels, Games-Hub, Tutorials, Hinweis-Popups). Startbildschirm lief danach, keine Abstuerze. Noch kein Neustart, noch keine Rueckmeldung des Users.

- 17.11.2026 Stufe 2 nach Ansage des Users: Amazon Music, Photos, Silk-Browser, website_launcher, Live-Reiter (`livetv`, `franktvinput`) deaktiviert. Insgesamt 35 Pakete. Home-Taste und Startbildschirm ok, keine Abstuerze.
- **Vorgabe des Users: Alexa bleibt komplett, Streamen vom Handy bleibt** (`com.amazon.cast.sink`, `awvflingreceiver`, `dialservice` sind aktiv, nicht anfassen; ebenso alle Alexa-Extras).
- Der User fragte, warum trotz ADB kein Launcher-Tausch geht: ADB laeuft als Nutzer `shell` (uid 2000), nicht als root; der Amazon-Launcher ist geschuetzt. Umweg ueber Bedienungshilfe/Home-Tasten-Abfang (z. B. `HOME_KEY_SERVICE=1` des Repo-Launchers) waere ein Versuch, kostet aber RAM (beide Launcher laufen) und ist auf Fire OS nicht erprobt. Nicht gemacht, nur angeboten.

- 17.11.2026 Neustart-Test: alle 35 Pakete blieben deaktiviert, ADB blieb an. User hat am Stick selbst automatische Vorschau und die Datenschutz-Schalter ausgeschaltet.
- 17.11.2026 Stufe 3, auf ausdruecklichen Wunsch des Users (ihn stoerte der volle Amazon-Bildschirm): **eigener Launcher als Umweg laeuft.** `tvhome-3.5-mit-wetter.apk` installiert, Bedienungshilfe `com.gathin.tvhome/.HomeKeyService` per `settings put secure enabled_accessibility_services` eingeschaltet, Theme `~/firetv-kinderzimmer-backup/theme-kinderzimmer/config.json` mit `"stock_home_redirect": "com.amazon.tv.launcher"` und `"key_filter": true`. Sobald der Amazon-Startbildschirm nach vorn kommt, oeffnet der Helfer den eigenen Launcher. Getestet nur mit simuliertem Tastendruck (`input keyevent HOME`): dort rund 5 s Verzoegerung (Android-Sperre fuer Hintergrundstarts nach Home). Mit echter Fernbedienung und nach Neustart noch NICHT getestet.
- Lehre: der Helfer liest das Theme beim Binden. Nach `adb install -r` oder Theme-Aenderung die Bedienungshilfe aus- und wieder eintragen, dann den Launcher einmal starten. Erster Versuch scheiterte vermutlich daran; Diagnose ueber eine temporaere Log-Zeile im Helfer (wieder entfernt, Quelltext per `git checkout` zurueck, Build identisch mit der gesicherten APK).
- Kosten: Launcher belegt am Stick rund 93 MB zusaetzlich zum Amazon-Launcher, der weiterlaeuft. Rueckweg: `adb uninstall com.gathin.tvhome`.

- **17.11.2026 Stufe 3 zurueckgenommen.** Test des Users mit der echten Fernbedienung: Home-Taste fuehrt zum Amazon-Launcher, der eigene kam nicht nach vorn. User wollte ihn weg. `com.gathin.tvhome` deinstalliert, Bedienungshilfe geleert. Ergebnis fuer kuenftige Versuche: der Umweg ueber `stock_home_redirect` funktioniert auf Fire OS 7.7.1.7 nur mit simuliertem Tastendruck, nicht mit der echten Home-Taste. Nicht erneut vorschlagen, ausser der User fragt.
- Endstand: 35 Pakete deaktiviert, Amazon-Launcher unveraendert, Alexa und Casting aktiv. User raeumt Apps selbst auf.

- 17.11.2026 Apps nach Ansage des Users: deinstalliert Disney+, waipu, discovery+, ZDF Mediathek, Sky/WOW, Pluto TV, Netzkino und eine Amazon-Web-App (rialto, Name nicht ermittelt). **Soll-Bestand laut User: Netflix, YouTube, YouTube Kids, Jellyfin, Apple TV, spaeter der Browser vom Philips-TV (`com.internet.tvbrowser`, wegen Adblocker).** Jellyfin aus dem Amazon Appstore installiert (Seite per `am start -a android.intent.action.VIEW -d "amzn://apps/android?p=<paket>"` geoeffnet). YouTube Kids ist im deutschen Amazon Appstore "in diesem Land nicht verfuegbar", nicht installiert. waipu wurde eine Minute nach dem Deinstallieren vom Appstore (`com.amazon.venezia`) neu installiert, vermutlich ein noch laufendes Update; nach dem zweiten Entfernen blieb es 75 s weg. Beim naechsten Mal pruefen, ob es wieder da ist.

## Offen (Entscheidung des Users)
- YouTube Kids: nur per Sideload einer APK aus fremder Quelle moeglich, Entscheidung des Users offen. Browser `com.internet.tvbrowser`: im Appstore suchen oder APK vom Philips-TV ziehen (dort muss Debugging an sein).
- Amazon Kids (`com.amazon.tahoe`): User hat dazu nichts gesagt, bleibt aktiv. Ebenfalls unberuehrt: Geraete-Einrichtungshelfer (`whisperjoin`, `ffsprovisioneeclient`, `kindleconnect`), Matter.
- Im Menue per Fernbedienung: Datenschutz-Schalter und automatische Videovorschau abschalten.
- Danach Neustart-Test und ADB am Stick wieder ausschalten.

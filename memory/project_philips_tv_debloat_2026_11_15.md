---
name: project-philips-tv-debloat-2026-11-15
description: "Philips-TV 65PUS8548/12 per ADB entruempeln (Werbung weg, schneller, aufgeraeumter Launcher). Stand, Backup-Ort, Rueckweg, Tabu-Pakete (Ambilight)."
metadata:
  node_type: memory
  type: project
  originSessionId: 38cff32b-6ad3-425e-b49e-2be471662c4b
  modified: 2026-11-15T16:35:54.287Z
---

Heimprojekt, nichts mit MiOS. Begonnen 15.11.2026. Ziel des Users: keine Werbung auf dem Startbildschirm, weniger Haenger beim Start, aufgeraeumter Look "wie Apple TV", keine unnoetigen Apps. **Harte Bedingung: Ambilight muss wie gewohnt funktionieren.** Alles muss rueckholbar sein.

## Geraet (am 15.11.2026 ausgelesen, vor Nutzung neu pruefen)
- IP `192.168.178.29`, ADB ueber `adb connect 192.168.178.29:5555`, Rechner ist am TV dauerhaft freigegeben.
- Modell meldet sich als `Philips Google TV TA1` / `PH1M_WW_9972`, Hersteller TPV, MediaTek (`merak`), **Google TV auf Android 14**, Build `UKN2.241117.001`.
- 2,8 GB RAM, Swap war zu 90 % voll (551 von 614 MB), Load 16 bei 4 Kernen. Speicherdruck ist die wahrscheinliche Ursache der Haenger (meine Einschaetzung, nicht gemessen gegen Nachher-Zustand).
- Groesste Speicherfresser vorher: Google-Launcher `launcherx` (250 + 100 MB), GMS, Netflix und Prime im Hintergrund, Play Store, Google Assistant `katniss` (280 MB), Samba TV `tv.samba.ssm` (Sehverhalten-Erkennung).
- Nicht verwechseln: `192.168.178.68` ist ein Rockchip-Geraet (rk3399_mid, Android 7.1.2) mit ADB ohne Bestaetigung, vermutlich der Vaha-Spiegel, siehe [[feedback-adb-device-caution]]. Dort nichts aendern.

## Backup und Rueckweg
- Ordner `~/philips-tv-backup/2026-11-15_vorher/`: Paketlisten (alle, aktiv, deaktiviert, System, Nutzer), `settings_global/secure/system.txt`, `getprop.txt`, Launcher-Zuordnung, Auslastung vorher.
- **Alles zurueck:** `~/philips-tv-backup/wiederherstellen.sh [IP]` aktiviert jedes Paket wieder, das im Backup aktiv war, setzt den Google-Launcher als Startbildschirm und die Animationen auf 1.0. Danach `adb -s 192.168.178.29:5555 reboot`.
- Einzelnes Paket zurueck: `adb -s 192.168.178.29:5555 shell pm enable --user 0 <paket>`.
- Wenn ADB nicht mehr geht: Werksreset am TV stellt ebenfalls alles her (nichts wird deinstalliert, System-Partition bleibt unveraendert).
- Vor dem Eingriff waren schon 23 Pakete ab Werk deaktiviert (Regionskonfigurationen, ATSC/ISDB-Tuner, `ru.ivi.client` usw.), die bleiben aus und sind kein Fehler.

## Regeln fuer den Eingriff
- Nur `pm disable-user --user 0`, nie `pm uninstall`. Keine App-Dateien roh bearbeiten.
- **Tabu (Ambilight und TV-Grundfunktion):** `org.droidtv.ambiair`, `org.droidtv.ambisvc`, `org.droidtv.ambihuecommon`, `org.droidtv.alhuewizard`, `org.droidtv.aurora`, `org.droidtv.sunrise*`, Dienst `vendor.tpv.ambilightmanager`, dazu `org.droidtv.tv.*`, `org.droidtv.xtv*`, `org.droidtv.playtv`, `org.droidtv.channels`, `org.droidtv.hdmiservice`, `org.droidtv.tvsystemui`, `org.droidtv.GlobalKey`, Tuner/Installer (`euinstaller*`, `com.mediatek.dtv.*`, `com.mediatek.tis`), alle `*overlay*`/`*rro*`.
- Pakete mit unklarer Funktion (z. B. `contentexplorer`, `whalefit`, `sam`, `icp`, `gel`, `eum`, `oemtabprovider`, `leanbackcustomizer`, `homeintentresolver`) nicht anfassen, solange die Funktion nicht geklaert ist.
- Google-Launcher erst abschalten, wenn der Ersatz-Launcher (Projectivy, aus dem Play Store am TV) stabil laeuft. Nach jeder Stufe Ambilight vom User pruefen lassen.
- Ein Firmware-Update kann Aenderungen zuruecksetzen, dann Liste unten erneut anwenden.

## Durchgefuehrt
- User nutzt: Netflix, Prime Video, AirPlay, Chromecast, Alexa, waipu, Jellyfin. Kein Tuner (nur Apps), keine Google-Sprachsuche, kein Play-Fi. Will Projectivy als Launcher.
- 15.11.2026 Stufe 1: 18 Pakete deaktiviert (Samba TV, NFT-Galerie, Demo, 4x Control4, HD+, M7, HbbTV-Operator-App, MHEG, Play Games, YouTube Music, Feedback, Druckdienst, 2x Play-Fi-App, Google Assistant `katniss`). Genaue Liste: `~/philips-tv-backup/aenderungen.txt`. Ambilight-Prozesse liefen danach weiter; Bestaetigung des Users am Geraet (Ambilight, Ton) stand noch aus.
- Noch NICHT geaendert: Launcher, Animationen, `playFiAudioService`, Mimi, Bildschirmschoner (`dreamx/.service.Backdrop`).

- 15.11.2026 Stufe 2: Projectivy 4.73 (`com.spocky.projengmenu`, vom User aus dem Play Store) per `cmd package set-home-activity` als Startbildschirm; `com.google.android.apps.tv.launcherx` und `com.google.android.tungsten.setupwraith` deaktiviert (setupwraith uebernimmt sonst die Home-Taste). Neustart ueberstanden, WLAN blieb (Eigentuemer des WLAN-Eintrags war `android.uid.system`, nicht setupwraith).
- 15.11.2026 Stufe 3: 9 Tracking-/Werbedienste aus der Repo-Liste fuer genau dieses Modell deaktiviert (candeebug, gel, customautologservice, partnersetup, gtvpai, adservices, ondevicepersonalization, federatedcompute, feedbackconsent).
- Messung nach Neustart (14 min Laufzeit, vor Stufe 3): MemAvailable 1,21 GB (vorher 1,07), Swap belegt 319 MB (vorher 551). Load blieb bei 16, taugt auf diesem Geraet offenbar nicht als Massstab.

## Erkenntnisse (15.11.2026)
- **Debugging geht bei jedem Neustart aus.** `persist.adb.tcp.port` ist leer; der User muss USB-/WLAN-Debugging danach am TV neu einschalten. Vor jedem `adb reboot` ansagen.
- **Referenz fuer genau dieses Modell:** github.com/Gathin23/cleanyourtv, Ordner `examples/philips-google-tv-ta1/` (gleiches Geraet PH1M_WW_9972, gleicher Build). Dort dokumentiert: ohne launcherx sind Zahnrad-Taste (Google-Dashboard) und Apps-Taste der Fernbedienung tot; Chromecast kann nach Neustart mit deaktiviertem setupwraith ausfallen; `dreamx` nur abschalten, wenn ein anderer Bildschirmschoner gewaehlt ist; Mimi anlassen (HBO Max ruckelte ohne).
- `pm list packages -e` ohne `--user 0` zeigt launcherx als aktiv, weil es ein zweites Profil (User 10, laeuft nicht) gibt. Zustand immer mit `--user 0` oder `dumpsys package` pruefen.
- Projectivy: 13,6 MB, rund 185 MB RAM, hat Internet- und Werbe-ID-Rechte, Premium-Hinweise stoeren den User. Repo-Launcher `com.gathin.tvhome`: kein Internet-Recht, keine Dienste, 2 Abhaengigkeiten, muss gebaut werden (JDK 17 + Android SDK fehlen lokal, Docker-Build `tools/docker-build.sh` vorhanden).

## Launcher-Wechsel (15.11.2026, Stufe 4)
- User stoerten die Premium-Hinweise von Projectivy, er will "weniger ist mehr". Deshalb Repo-Launcher `com.gathin.tvhome` 3.5 aus dem Quellcode uebersetzt, per `adb install -r` installiert, als Home gesetzt (`cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity`). Home-Taste landet dort, keine Abstuerze. Gemessen: 50 MB PSS (Projectivy 76 MB PSS).
- Repo-Kopie: `~/philips-tv-backup/cleanyourtv/` (Stand ddc3b2c). Werkzeug ohne Root: `~/philips-tv-backup/toolchain/` (JDK 17, Android SDK 34, 1,4 GB, loeschbar). Docker geht auf dem Rechner nur mit sudo. Neu uebersetzen: `JAVA_HOME=.../toolchain/jdk17 ANDROID_HOME=.../toolchain/android-sdk GRADLE_USER_HOME=.../toolchain/gradle-home ./gradlew --no-daemon assembleRelease` in `cleanyourtv/launcher`.
- Anpassung = `~/philips-tv-backup/theme-wohnzimmer/config.json` (Dock: Netflix, YouTube, Prime, waipu, Jellyfin, Disney+; flach dunkel, 6 Spalten). Aufspielen: Datei nach `/data/local/tmp/` pushen, dann `content write --uri content://com.gathin.tvhome.theme/config.json < datei`, danach `am force-stop com.gathin.tvhome` und Home druecken. Schluessel-Doku: `cleanyourtv/themes/README.md`.
- Nicht vergeben: `WRITE_SECURE_SETTINGS` und Standort-Recht (nur fuer WLAN-Namen noetig), keine Bedienungshilfe-Dienste aktiv.
- Projectivy ist noch installiert und aktiv (Rueckfall, startet sich selbst im Hintergrund, rund 100 MB). `wiederherstellen.sh` setzt weiterhin den Google-Launcher als Home.

- User fand den flachen schwarzen Hintergrund zu kahl. Jetzt: Aerial-Hintergrundbilder aus dem Repo (10 ISS-Fotos, Wechsel alle 15 min, in `theme-wohnzimmer/wallpapers/`, je Datei per `content write --uri .../wallpapers/<name>`), Glas-Dock, App-Name ueber dem Dock. Ausgeblendete Kacheln (Apps bleiben aktiv): Projectivy, Aurora, Vewd-Browser, Philips-Hilfe (eum), Mimi, Sunrise, Sender (channels). **Sichtbar bleiben muss `com.internet.tvbrowser` ("Browser"), den nutzt der User wegen des Adblockers.** Aurora nur als Kachel ausblenden, nie deaktivieren (Ambilight).
- Vom User am 15.11.2026 bestaetigt: Chromecast (YouTube vom Handy), Ton, Ambilight und Zahnrad funktionieren nach Stufe 1-4.

- 15.11.2026 Stufe 5: User ist zufrieden ("gefaellt mir alles"), Apps-Taste funktioniert laut User. Projectivy auf seinen Wunsch deinstalliert. `com.gathin.tvhome` ist damit der einzige aktive Startbildschirm; faellt er aus, hilft nur ADB (Debugging vorher am TV einschalten) oder Werksreset.

- 15.11.2026 abgeschlossen: User hat selbst neu gestartet, der neue Startbildschirm kam von allein, laut User "definitiv fluessiger". Eine saubere Nachher-Messung nach frischem Start gibt es nicht (Debugging war danach aus), die Verbesserung ist also Eindruck des Users, nicht gemessen.

- 15.11.2026 Stufe 6 (User meldete Ruckeln in den TV-Einstellungen kurz nach dem Start): 7 weitere Pakete aus (Kalender-Sync, Google TTS, onetimeinitializer, Multi View, HID-Wizard, Calman, Screenshot-Share), Fenster-/Uebergangsanimation 1.0 -> 0.5. Gemessen 2-3 min nach Boot: MemAvailable 1,36-1,39 GB, aber schon rund 370 MB im Swap; Einstellungen oeffnen kalt in 0,6-0,8 s. Ursache des Ruckelns nicht belegt; meine Vermutung: Startphase, in der viele Dienste gleichzeitig hochfahren (7TV-App startet von selbst mit, 140 MB).
- Korrektur: Debugging blieb beim zweiten Neustart AN (User hat nachgesehen). Verhalten also nicht verlaesslich, vor jedem Neustart trotzdem ansagen.
- Naechster Hebel, noch NICHT angewendet, braucht User-Entscheidung: Rundfunk-Gruppe aus der Repo-Liste (`com.mediatek.browservice`, `dvbtuner`, `euinstallersat/tc`, `teletext`, `epgdata`, `ci`, zusammen grob 400-500 MB). Nur wenn kein Tuner genutzt wird; auf dem TA5-Geraet im Repo liefen HDMI-Eingaenge danach weiter, hier ungetestet. `org.droidtv.channels` und `org.droidtv.playtv` anlassen (Eingangsliste, HDMI-Wiedergabe).

- 15.11.2026 Stufe 7: User schaut nur Streams/IPTV, Ton teils per Bluetooth, am TV haengt nur die Switch seiner Frau (er sagte "am USB", Bild kommt vermutlich per HDMI). Rundfunk-Gruppe deaktiviert (browservice, teletext, epgdata, ci, euinstallersat, euinstallertc, dvbtuner). `channels`, `playtv`, `hdmiservice`, `com.mediatek.tis` bleiben an; HDMI-Eingaenge standen danach weiter in `dumpsys tv_input`. Speichergewinn sofort nur rund 20-50 MB, echter Effekt erst nach Neustart. **Switch-Bild vom User noch nicht geprueft.**
- 15.11.2026 Stufe 8, eigene Aenderung am Launcher: User wollte Wetter fuer Kiel-Mettenhof neben Uhr und Datum. Das Repo kann das nicht (nur Wetter-App als Kachel). Eingebaut als neue Datei `WeatherHeader.java` (Open-Meteo, feste Koordinaten 54.318/10.065, alle 30 min nur solange Home sichtbar, zwei Zeilen "5° REGEN / KIEL-METTENHOF" hinter dem Datum) plus 5 Zeilen in `MainActivity.java` und Internet-Recht im Manifest. Der Launcher hat damit Internet-Recht, anders als Upstream. Sicherung: `~/philips-tv-backup/WeatherHeader.java`, `wetter-patch.diff`, fertige App `tvhome-3.5-mit-wetter.apk`. Ort/Koordinaten sind Konstanten oben in der Datei; aendern heisst neu uebersetzen. Bei einem Upstream-Update des Repos muss der Patch neu angewendet werden.
- Fallstrick: `TextView.setSingleLine()` nach `setAllCaps()` hebt die Grossschreibung auf, Reihenfolge beachten. Nach jedem `adb install -r` Home neu setzen (`set-home-activity`) und pruefen.

- 15.11.2026 vom User bestaetigt nach Stufe 7/8: Switch ueber HDMI bringt Bild und Ton, Einstellungen laufen wieder fluessiger, Wetterzeile gefaellt. **Projekt abgeschlossen**, 43 Pakete deaktiviert.

- Firmware-Updates: User fragte, ob man sie abstellen kann. Update-Pakete `org.droidtv.upgradeapp` und `com.mediatek.tv.systemupdater` sind bewusst NICHT deaktiviert (Sicherheits-Patches, App-Kompatibilitaet); eine ADB-Einstellung fuer "automatisch" habe ich nicht gefunden. Empfehlung an den User: Automatik im TV-Menue ausschalten, von Hand aktualisieren. User hat sich am 15.11.2026 dafuer entschieden: nur die Automatik im Menue aus, Update-Dienste bleiben aktiv. Debugging hat er am Sessionende selbst ausgeschaltet.
- `~/philips-tv-backup/erneut-anwenden.sh [IP]` stellt den Stand nach einem Update mit einem Befehl wieder her (liest die 43 Pakete aus `aenderungen.txt`, installiert bei Bedarf `tvhome-3.5-mit-wetter.apk`, schaltet den Google-Launcher erst ab, wenn der neue startet, prueft Home). Nur auf Syntax und Paketliste geprueft, noch nie gegen den TV gelaufen.

## Offen
- Nichts Zwingendes. Nach einem Philips-Firmware-Update `erneut-anwenden.sh` laufen lassen.
- Folgeprojekt, vom User fuer "demnaechst" angekuendigt: Vaha-Spiegel (192.168.178.68) entruempeln. Dort passt der TV-Launcher nicht (minSdk 26, Spiegel hat Android 7.1.2). Vorgehen: erst nur lesen und messen, Backup, ueberfluessige Launcher/Altlasten per `pm disable-user`, Fully Kiosk als einziger Startpunkt; pruefen, ob das Haengen eher an MagicMirror/Chromium 96 liegt; am Ende offenes Root-ADB absichern. Siehe [[project-magicmirror-vaha-overview]] und [[feedback-adb-device-caution]]. AirPlay und Alexa hat der User nach den Aenderungen nicht ausdruecklich getestet. Debugging ist seit dem Neustart aus; fuer weitere Eingriffe muss der User es am TV wieder einschalten.
- Optional: `~/philips-tv-backup/toolchain/` (1,4 GB) loeschen, Platte des Rechners war zu 89 % voll.
- Optional: Animationen auf 0.5, weitere Kandidaten aus der Repo-Liste (Multi View, HID-Wizard, Calman, Matter, dreamx).

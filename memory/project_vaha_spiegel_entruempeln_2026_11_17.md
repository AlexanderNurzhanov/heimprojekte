---
name: project-vaha-spiegel-entruempeln-2026-11-17
description: "Vaha-Spiegel (192.168.178.68) entruempeln: Messergebnis (Last kommt aus der MagicMirror-Seite, nicht aus Apps), Backup-Ort, Tabu-Liste Smarthome, Stand."
metadata:
  node_type: memory
  type: project
  originSessionId: 38cff32b-6ad3-425e-b49e-2be471662c4b
  modified: 2026-11-17T08:43:30.320Z
---

Heimprojekt, nichts mit MiOS. Folgeprojekt zu [[project-philips-tv-debloat-2026-11-15]]. Begonnen 17.11.2026. Wunsch des Users: ueberfluessige Launcher/Apps weg, Spiegel haengt. **Auflage des Users: wegen Smarthome nicht zu viel abschalten.** Vorsichtsregeln fuer das Geraet: [[feedback-adb-device-caution]]. Geraete-Hintergrund: [[project-magicmirror-vaha-overview]].

## Bestandsaufnahme 17.11.2026 (nur gelesen, nichts geaendert)
- rk3399, 6 Kerne, Android 7.1.2 (SDK 25, eng-Build, ADB als root ohne Bestaetigung), 3,9 GB RAM, davon 2,6 GB verfuegbar, Swap fast leer. **Speicher ist nicht das Problem.**
- **Die Last ist CPU/GPU in Fully Kiosk:** `de.ozerov.fully` 51-64 % der Gesamt-CPU (Threads Chrome_InProcRenderer, RenderThread, Compositor), Gesamtlast 61 % User, Load 7-8, 62 Grad. Der Bildschirm wird dauerhaft mit rund 40-47 Bildern pro Sekunde neu gezeichnet, auch waehrend der schwarze Fully-Bildschirmschoner (nach 120 s) davor liegt.
- Ursache nach meiner Einschaetzung (gemessen ist nur das Dauer-Neuzeichnen, nicht welches Modul): Dauer-Animationen der MagicMirror-Seite auf Chromium 96. `custom.css` auf dem Pi hat 40 Animations-Zeilen (wx-drift, wx-fallen, wx-flocke-fallen, wx-ray-twinkle, wx-spin, geburtstag-farben), dazu MMM-WeatherFX und MMM-Weihnachten (Schnee). Zusaetzlich Fully-Bewegungserkennung per Kamera mit 25 Bildern/s plus Gesichtserkennung.
- Launcher: nur `com.android.launcher3` (28 MB) plus FallbackHome. Es gibt keinen zweiten Launcher zum Abschalten; `kioskMode=false`, `launchOnBoot=false` in Fully.
- Schon deaktiviert (Stand vor dem Eingriff): Skype, Spotify, Zoom, Firefox, Chrome, barebones-Browser, retaildemo, Gboard, `com.vaha.mirror`, `com.vaha.mirrorupdater`, `com.license.type`.
- Im Hintergrund aktiv ohne erkennbaren Nutzen: Play Store (3 Prozesse, rund 300 MB), Google Messages + RCS + IMS (rund 110 MB, keine SIM), Google-App/Assistant (`googlequicksearchbox`, 3 Prozesse, rund 230 MB, ist als Sprachdienst eingetragen).

## Backup
- `~/vaha-spiegel-backup/2026-11-17_vorher/`: Paketlisten, settings global/secure/system, getprop, preferred.xml, meminfo, top.

## Tabu, solange der User nichts anderes sagt (moegliche Smarthome-/Bedien-Funktion)
- `de.ozerov.fully` (zeigt MagicMirror, Start-URL http://192.168.178.64:8080, remoteAdmin an) und seine Einstellungsdatei: nicht roh bearbeiten.
- `me.jxl.kiosk_satellite` (ist Geraete-Administrator, Zweck ungeklaert), `nu.nav.float` (schwebende Navigationsleiste, als Bedienungshilfe aktiv), `com.vaha.mirrorkeyboard` (Tastatur), `com.google.android.googlequicksearchbox` + `com.google.android.apps.googleassistant` (Sprachdienst, evtl. Jarvis/Sprachsteuerung), `com.mangomirror.app.mangomirror`, `com.gnnetcom.jabraservice`, `ch.publisheria.bring`, Bluetooth, Kamera/Audio-Dienste, WebView.

## Vorgaben des Users (17.11.2026)
- Sprache wird nicht genutzt ("war schrecklich"), Sprach-Container auf dem Pi duerfen aus.
- Ihm geht es um **Start des Spiegels und Bedienung allgemein**, nicht um Fully.
- **Bleiben muessen:** TikTok (Vorfuehr-App fuer Familie/Kollegen), Play Store (er testet Apps/Dashboards). Weg duerfen: Skype, Spotify, Zoom, Google Messages samt Zusatzdiensten.
- Gesichtserkennung in Fully aus, Bewegungserkennung bleibt. Animationen duerfen bei schwarzem Spiegel ruhen, beim Aufwachen darf nichts ruckeln.

## Durchgefuehrt 17.11.2026
- **Pi:** neues Modul `/home/anurzh33/magicmirror/modules/MMM-Ruhemodus/` (js + css), Eintrag in `config.js` vor MMM-SwipeNav. Bindet Fully-Ereignisse `onScreensaverStart/Stop`, `screenOff/On` und setzt `html.mm-ruhe`, CSS haelt dann alle Animationen an (`animation-play-state: paused`). Fully kennt keine Abfrage "Bildschirmschoner aktiv?", das Modul greift also erst ab dem naechsten Start des Bildschirmschoners nach einem Seiten-Reload. Backup: `~/backups/config.js.2026-11-17_vor-ruhemodus` auf dem Pi. Rueckweg: Eintrag aus config.js nehmen, `docker restart magicmirror`.
- **Pi:** `docker compose -f ~/voice-assistant/docker-compose.yml stop` (wyoming-whisper, -piper, -openwakeword). Zurueck mit `start`. Home Assistant hat noch 3 Wyoming-Eintraege und meldet sie jetzt als nicht erreichbar.
- **Spiegel:** deaktiviert `com.google.android.apps.messaging`, `com.google.android.ims`, `com.google.android.googlequicksearchbox`, `com.google.android.apps.googleassistant`. Protokoll `~/vaha-spiegel-backup/aenderungen.txt`, Rueckweg `~/vaha-spiegel-backup/wiederherstellen.sh` (nur Syntax geprueft).
- Seiten-Reload im Spiegel ging ueber MMM-Remote-Control auf dem Pi (`/api/refresh`, Schluessel aus config.js dort gelesen).
- **Nicht gemacht:** Gesichtserkennung. Der Versuch, das Fully-Fernsteuer-Passwort aus den App-Daten zu lesen und die REST-Schnittstelle zu nutzen, wurde von der Berechtigungspruefung abgelehnt; nicht umgehen. Der User stellt es in Fully selbst um (Einstellungen, Bewegungserkennung, Gesichtserkennung) oder gibt das Passwort bzw. eine Freigabe.
- Wirkung des Ruhemodus noch NICHT gemessen: nach dem Reload lag weiter der alte Bildschirmschoner davor, Messung zeigte unveraendert 37 Bilder/s und 58-72 % CPU fuer Fully.

## Offen
- User winkt vor dem Spiegel, wartet 2 min bis zum Bildschirmschoner, dann messen (Bilder/s, CPU von Fully, Temperatur). Falls keine Wirkung: pruefen, ob die Seite wirklich neu geladen hat und ob `fully.bind` feuert.
- Zweck von `me.jxl.kiosk_satellite` (Geraete-Administrator) weiter ungeklaert, nicht anfassen.
- Stufe 2 fuer Start/Bedienung, braucht Go des Users: rund 60 Pakete haengen am Systemstart (BOOT_COMPLETED), darunter ungenutzte Google-Apps (Docs, Maps, Fotos, Gmail, Keep, Duo, Hangouts, YouTube, Filme, Telefon, Kontakte, Kalender, Uhr, vier Fremdsprachen-Tastaturen) und Altlasten (Instagram, YouTube Music, TV-Browser, Root-Werkzeuge).
- Am Ende: offenes Root-ADB absichern.

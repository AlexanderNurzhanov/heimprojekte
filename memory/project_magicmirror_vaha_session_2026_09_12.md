---
name: project_magicmirror_vaha_session_2026_09_12
description: "Vaha-Spiegel Session 12.09.2026: Motion-Detection-Screensaver-Bug gefixt, com.license.type Werksbloatware deaktiviert, Fully-Kiosk-HA-Integration eingerichtet inkl. Live-Kamera"
metadata:
  node_type: memory
  type: project
  originSessionId: 3bf0e720-cd01-4644-904d-95ecb5633f57
  modified: 2026-09-12T15:10:18.551Z
---

Teil von [[project_magicmirror_vaha_overview]] - separates Heimprojekt, nichts mit MIOS zu tun.

## 1. Screensaver reagierte nicht mehr auf Bewegung (geloest, empirisch mehrstufig diagnostiziert)
**Symptom:** Screensaver ging an, aber Bewegung im Raum hat ihn nicht mehr beendet (nur Antippen half).
**Ursache Stufe 1:** `stopScreensaverOnMotion=false` in Fully-Kiosk-Settings (Ursache unbekannt, evtl. App-Update oder versehentlicher Tap). Gefixt via Fully Remote-Admin-API (`cmd=setBooleanSetting`, Port 2323, Passwort `admin`) - offizieller Weg statt rohes XML-Editieren (siehe [[feedback_adb_device_caution]]).
**Ursache Stufe 2 (Nebenwirkung des Fixes):** Mit `stopScreensaverOnMotion=true` + `motionSensitivity=100%` (Maximalwert) ging der Screensaver danach GAR NICHT mehr an - empirisch durch Live-Polling von `deviceInfo.isInScreensaver` ueber die Remote-Admin-API bewiesen (>150s kein Wechsel trotz 120s-Timer). Ursache: bei aktivem Motion-Exit ist die kontinuierliche Kamera-Ueberwachung an den Idle-Timer gekoppelt, bei zu hoher Sensitivitaet (Umgebungslicht/Kamerarauschen) wird der Timer perma-zurueckgesetzt.
**Ursache Stufe 3 (Flackern):** Bei `motionSensitivity=50%` ging der Screensaver zwar an, aber nach nur ~40s (statt erwarteten Minuten) wieder aus - Ursache war `motionDetectionAcoustic=true` mit `motionSensitivityAcoustic=90%` (User hatte das selbst hochgedreht, weil die Kamera-Erkennung vorher nur auf Winken statt normales Davorstehen reagierte). Mikrofon-Umgebungsgeraeusche (Lueftung etc.) loesten Fehlalarme aus.
**Finaler Fix:** `motionDetectionAcoustic=false` (Mikrofon-Kanal komplett aus) + `motionSensitivity=75%` (Kamera hochgedreht als Ersatz). Sauber verifiziert: aktiviert nach 120s wie erwartet, blieb >70s stabil ohne Flackern. Reale Annaeherung im Live-Test durch User bestaetigt (Exit funktionierte).
**Wichtige Lesson:** `motionSensitivity=100%` (Maximum) blockiert den Screensaver-Start komplett sobald `stopScreensaverOnMotion=true` aktiv ist - als Obergrenze meiden, eher 75-90% Bereich. Bei kuenftigen Problemen: `deviceInfo.isInScreensaver` per Remote-Admin-API (`cmd=deviceInfo&type=json`) ueber mehrere Minuten pollen, DAS ist der zuverlaessigste Weg um Aktivierung/Flackern zu diagnostizieren (schneller als Logcat, da Fully kaum eigene Logcat-Tags fuer Motion-Events schreibt).

## 2. com.license.type Absturz bei jedem Neustart (geloest)
System-Bloatware `com.license.type` (intern "FacesdkType", Launcher-Scheme `com.smdt.test.basic`) - ein Werks-Test-/Kalibrierungstool des OEM-Board-Herstellers SMDT (Geraet laeuft auf Rockchip-SoC, `RKUpdateService` vorhanden), NICHTS mit Fully/MagicMirror zu tun. Stuerzte bei JEDEM Boot ab (`Unable to create service com.license.type.MyService: Resources$NotFoundException: String resource ID #0x7f0b002a`, `MyService.onCreate():61`) - zeigte Androids generischen "App wurde beendet"-Dialog ohne erkennbaren App-Namen. Verifiziert per `dumpsys package`: kein `installerPackageName` (nie ueber Play Store installiert, reines Vorinstall), `Starts: 117, launches: 0` (jedes Mal gecrasht). **Fix:** `adb shell pm disable-user --user 0 com.license.type` (offizielles, reversibles Android-Tool, gleiches Muster wie bei Skype/Spotify/Zoom/Firefox aus fruehere Session). Nach Reboot verifiziert: Crash-Puffer komplett leer, kein Fehler mehr.

## 3. Fully Kiosk eigenes App-Menue ist NICHT auf Deutsch umstellbar (verifiziert)
Systemsprache UND Fullys `appLocale`-Setting stehen beide auf `de-DE`, `appLocale` betrifft aber nur geladene Webinhalte (MagicMirror selbst ist ja schon deutsch). Per Screenshot (Swipe-Geste `input swipe 5 1000 400 1000 300` oeffnet das Seitenmenue) empirisch bestaetigt: Fullys eigenes Menue ("Settings", "Exit Fully" etc.) ist komplett Englisch, folgt nicht dem Systemlocale - App hat schlicht keine deutsche UI-Uebersetzung fuer die eigene Oberflaeche. Nicht behebbar.

## 4. Home-Assistant-Integration "Fully Kiosk Browser" eingerichtet (User hat es selbst gemacht)
Offizielle eingebaute HA-Integration (Domain `fully_kiosk`, kein HACS noetig), Config-Entry-Titel "VAHA". Voraussetzungen alle erfuellt: Motion Detection an, Remote Admin an, PLUS-Lizenz aktiv (`isLicensed:true`). Legt u.a. an: `camera.vaha`, `image.vaha_bildschirmfoto` (Screenshot des Displays, nicht verwechseln), `switch.vaha_bewegungserkennung`, `button.vaha_bewegungsaktivitat_auslosen`, diverse Sensoren (Batterie, Speicher, aktuelle Seite).
**Kamera-Verhalten:** `camera.py`-Quellcode im HA-Container zeigt `async_camera_image()` ruft nur `getCamshot()` (Einzelbild-Snapshot) auf, KEINE `stream_source()`-Methode vorhanden - kein echter Video-Stream in der Integration selbst.
**Aber:** User hat in den Entity-Einstellungen der Kamera "Kameraansicht" auf "Live" gestellt (HA-Frontend-Feature `camera_view: live` in Picture-Entity/Karten-Konfiguration) - das laesst HA deutlich haeufiger pollen (Sekunden statt selten/on-demand), wirkt dadurch quasi wie Live-Bild, ist technisch aber weiterhin Schnappschuss-Polling, kein echter Stream. User-bestaetigt funktionierend fuer den gewuenschten Zweck (Bewegung im Raum sehen).

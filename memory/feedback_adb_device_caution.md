---
name: feedback-adb-device-caution
description: "Vorsicht bei ADB-Eingriffen auf dem Vaha-Android-Geraet - direktes Editieren von App-Settings-Dateien + Force-Restart-Zyklen kann das Geraet in einen kaputten Zustand bringen, der nur per physischem Power-Cycle behebbar ist."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: f79e26f2-adf2-4e2e-9503-bfd650b9e1d0
  modified: 2026-07-23T11:23:44.536Z
---

Beim Debuggen von Fully Kiosk auf dem Vaha-Smartspiegel (siehe [[project_magicmirror_airplay_cast_status]]) direktes Editieren der App-eigenen `shared_prefs`-XML-Datei (`webviewDebugging`, `remoteAdmin` Einstellungen) kombiniert mit `am force-stop`/`am start`-Zyklen hat das Geraet in einen haengenden Zustand gebracht (Splashscreen-Loop, Phantom-Tastatur-Overlay). Der User musste das Geraet manuell per Power-Cycle neu starten, um es zu reparieren. Der User reagierte locker/humorvoll darauf ("Claudii, konntest mal wieder nicht die Finger davon lassen"), aber es war trotzdem ein echter, vermeidbarer Zwischenfall auf physischer Hardware.

**Warum:** Android-App-Settings ueber rohe Dateibearbeitung statt ueber die offizielle App-UI/API zu aendern, gefolgt von erzwungenen Prozess-Neustarts, ist riskanter als es aussieht - der App-Lifecycle (besonders bei Kiosk-Apps mit Autostart/Watchdog-Verhalten) reagiert nicht immer sauber auf sowas.

**Wie anwenden:** 
- Bei zukuenftigen Aenderungen an Fully-Kiosk-Einstellungen (oder aehnlichen Apps) auf dem Vaha-Geraet: wenn moeglich den User selbst in der App-UI klicken lassen, statt per ADB-Root-Zugriff Config-Dateien direkt zu editieren.
- Falls ADB-Dateibearbeitung wirklich noetig ist: nur EINE Einstellung auf einmal aendern, Ergebnis pruefen, bei Problemen sofort zuruecksetzen statt weitere Aenderungen draufzusetzen.
- Reine LESE-Operationen per ADB (Screenshots via `screencap`, `logcat`, `dumpsys`, `ps`, Datei-Inhalte lesen) sind unproblematisch und wurden in derselben Session mehrfach unauffaellig genutzt - das Risiko liegt spezifisch bei SCHREIB-Operationen (Settings-Dateien, Force-Restart, `input tap`/`keyevent` Befehle die versehentlich falsche UI-Elemente treffen koennen wie das Phantom-Tastatur-Problem).
- `pm disable-user` / `pm enable` / `appops set` (offizielle, dokumentierte Android-Package-Manager-Befehle) sind dagegen unproblematisch verlaufen (Apps deaktivieren) - der Unterschied ist offizielle, gut getestete Systemwerkzeuge vs. direktes rohes Editieren interner App-Datendateien.

---
name: project-magicmirror-weihnachten-modul
description: "Eigenbau-Modul MMM-Weihnachten auf dem Spiegel (Schnee + Tannenzweig mit Kugeln + Tannenbaum unten rechts seit 18.11.), datumsgesteuert, Vorschau per ?weihnachten=1; Update-Check 15.11.2026 (2.38 bewusst nicht eingespielt)"
metadata:
  node_type: memory
  type: project
  originSessionId: 7d900dc7-edec-4b9d-a597-26f6e5f80719
  modified: 2026-11-15T12:22:08.612Z
---

Teil von [[project-magicmirror-vaha-overview]], Heimprojekt, nichts mit MiOS.

**MMM-Weihnachten (gebaut 15.11.2026):** `/home/anurzh33/magicmirror/modules/MMM-Weihnachten/` (JS + CSS, kein node_helper, kein Git). Fester Layer ueber der Seite mit `pointer-events: none`: 30 Schneeflocken ueber den ganzen Bildschirm, Tannenzweig mit 5 Kugeln und 4 Lichtern als SVG rechts ab 47vh (freie Flaeche unter der Wettervorhersage). Zweig nur auf MMM-pages-Seite 0 (`NEW_PAGE`), Schnee ueberall.
- Schaltet sich selbst per Datum: seit 15.11.2026 auf Owner-Wunsch `von: "11-15"`, `bis: "01-01"` in config.js (Zeitraum ueber den Jahreswechsel wird unterstuetzt), stuendliche Pruefung, kein Neustart noetig. Owner und Frau haben die Deko am Spiegel gesehen und fuer gut befunden.
- Fully-Links zum Umschalten am Spiegel: `http://192.168.178.68:2323/?cmd=loadURL&url=<kodierte URL>&password=<siehe zugangsdaten.local.md, fully-kiosk>` und `cmd=loadStartURL`. Der Spiegel darf NICHT dauerhaft auf `?weihnachten=1` stehen, sonst bleibt die Deko nach dem Stichtag an.
- Vorschau ausserhalb des Zeitraums: `http://192.168.178.64:8080/?weihnachten=1` (nur der aufrufende Browser).
- Geprueft nur in aktuellem Chromium per Screenshot, NICHT auf dem Vaha (Chromium 96). Erste echte Sichtpruefung am Spiegel steht aus.

**Tannenbaum 18.11.2026:** Option `baum: true` (Default), SVG unten rechts (`.xmas-baum`, right 1.5vw, bottom 2vh, Hoehe 31vh), Stern, 14 stille Kugeln, Geschenke, LED-Kette in 3 opacity-animierten Gruppen (nur 3 animierte Elemente, Spiegel-Last). Nur Seite 0 wie der Zweig. Teilt sich die Ecke mit MMM-Bring (bottom_right): auf Owner-Wunsch blendet sich der Baum aus, sobald die Liste Eintraege hat (`baumWeichtBring: true`, MutationObserver auf `.module.MMM-Bring`, Signal `.bring-list-item-content`, Klasse `xmas-baum--bring`), im Testbrowser mit Probe-Karte geprueft. Backup `~/backups/magicmirror/MMM-Weihnachten.vor-baum-20261118`. Nur in aktuellem Chromium gesehen, Seite am Spiegel per /api/refresh neu geladen.

**Sonstiges 15.11.:** Familienkalender-Symbol `heart` -> `calendar-days`. Config-Sicherung in `~/backups/magicmirror/config.js.vor-weihnachten-20261115`.

**Update-Check 15.11.2026:** Spiegel laeuft 2.37.0, aktuell 2.38.0. Owner hat entschieden, NICHT zu aktualisieren. Risiken von 2.38: Browser-Start komplett auf ES-Module (Chromium 96 ungeprueft), Wetter-Vorlage umgebaut (trifft MMM-WeatherFX-Selektoren), MMM-Remote-Control 6.x verlangt 2.38 (Cast-Watcher haengt an dessen API). Image steht ungepinnt auf `karsten13/magicmirror:latest`: ein `docker compose pull` wuerde ungefragt auf 2.38 heben. Pinnen wurde vorgeschlagen, Antwort offen.

**Agenda-Termine hervorgehoben (15.11.2026):** Block am Ende von `config/custom.css`. Kalender "Familie" (Klasse `calendar_Familie`) = tuerkise Marke `#2dd4bf`, Titel mit "Geburtstag" (`[data-title*="geburtstag" i]`) = bunter wandernder Farbverlauf mit Torte und Ballon. Rein CSS, kein Neustart noetig, nur Seite neu laden (Fully `loadStartURL`). Vorschau neuer CSS ohne Pi-Aenderung: im Testbrowser `page.addStyleTag` plus geklonte Probe-Termine.

**MMM-Fuel Zeitgeber-Fehler (behoben 15.11.2026):** `node_helper.js` startete bei jedem CONFIG (jedes Laden der Seite) einen weiteren 15-Minuten-Zeitgeber, nach 4 Wochen rund eine Tankerkoenig-Abfrage pro Minute, Historie 12,5 MB und jedes Mal komplett neu geschrieben. Fix: genau ein Zeitgeber (`this.timer`), spaetere Seitenaufrufe bekommen `this.lastData`; `priceHistory.js` speichert gleichen Preis fruehestens nach 10 min erneut (`MIN_GAP_MS`). Historie einmalig ausgeduennt (416.430 -> 32.419 Eintraege, Min/Max unveraendert). Lesson fuer Eigenbau-Module: `setInterval` im node_helper nie ungeschuetzt in `socketNotificationReceived`.

**Compose 15.11.2026:** magicmirror-Image auf Digest `karsten13/magicmirror@sha256:2f3ef276...` (= 2.37.0) festgenagelt, `TZ=Europe/Berlin` gesetzt. Neu erstellen nur mit `cd ~/magicmirror/config && docker compose up -d magicmirror` (Compose-Projekt heisst `config`). Sicherungen und Hilfsskripte in `~/backups/magicmirror/` (+ `werkzeug/`).

Zweite MMM-pages-Seite im Testbrowser ansehen, ohne den echten Spiegel umzuschalten: `MM.getModules().filter(m => m.name === "MMM-SwipeNav")[0].sendNotification("PAGE_INCREMENT")` (wirkt nur im eigenen Browser; `MM.sendNotification` direkt tut nichts).

Screenshot-Weg, wenn das Playwright-Plugin belegt ist: eigenes Skript mit `playwright-core` aus dem mios-`node_modules` und dem Chromium unter `~/.cache/ms-playwright/`, Wartezeit rund 10 s.

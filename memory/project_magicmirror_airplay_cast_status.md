---
name: project-magicmirror-airplay-cast-status
description: "AirPlay-Cast auf MagicMirror/Vaha-Spiegel (frueher Seite 3) - PROJEKT EINGESTELLT 12.09.2026 nach erneutem Debug-Versuch. Container/Config entfernt, Quellcode bleibt liegen falls spaeter nochmal gebraucht."
metadata: 
  node_type: memory
  type: project
  originSessionId: 3bf0e720-cd01-4644-904d-95ecb5633f57
  modified: 2026-09-12T15:58:30.777Z
---

Teil von [[project_magicmirror_vaha_overview]] - separates Heimprojekt, nichts mit MIOS zu tun.

## STATUS 12.09.2026: EINGESTELLT (User-Entscheidung, informiert)
Nach dem Durchbruch vom 23.07.2026 (siehe Historie unten) blieben Cache- und Sync-Probleme offen. Session am 12.09.2026 versuchte diese final zu loesen, deckte aber ein tieferes Problem auf. **User hat sich entschieden aufzugeben und stattdessen spaeter eine echte Apple-TV-Box zu kaufen** (loest AirPlay nativ in Hardware, kein Software-Relay noetig).

### Was am 12.09.2026 gefunden/gefixt wurde
1. **cast-relay lief seit 26.07. ununterbrochen (7 Wochen), nie neugestartet** - Root Cause: GStreamer `udpsrc` erkennt kein "Verbindung beendet", Pipeline haengt bei normalem Disconnect fuer immer im Leerlauf statt zu terminieren. Die im Skript dokumentierte Aufraeum-Logik am Schleifenende wurde dadurch nie erreicht.
2. **Fix-Versuch 1 (zu aggressiv):** Watcher (`watch.sh`) bekam Docker-Socket-Mount + sofortigen `docker restart cast-relay` bei JEDER erkannten Trennung. Fuehrte zu einer NEUEN Race Condition: schneller Reconnect (5s spaeter) traf auf einen noch nicht fertig durchgestarteten Container, `watch.sh`s manuelles `rm -f` der Segment-Dateien kollidierte mit hlssink2s eigener interner max-files-Rotation ("Failed to delete fragment file ... No such file or directory"), Pipeline stuerzte mitten in aktiver Session ab.
3. **Fix-Versuch 2 (entzerrt, funktioniert technisch):** Neustart erst nach `RESTART_DEBOUNCE=10s` OHNE Rueckverbindung (nicht sofort), manuelles `rm -f` in watch.sh komplett entfernt (Entrypoint-Skript raeumt beim tatsaechlichen Neustart selbst auf, race-frei da streng NACH Prozess-Ende). Mit simulierten DACP-Datei-Toggles verifiziert: kein Neustart bei schnellem Reconnect, Neustart nach 10s Timeout, keine Fragment-Fehler mehr.
4. **ABER das eigentliche Kernproblem blieb ungeloest:** Trotz Fix 2 blieb bei echten Live-Tests vom Handy: Bild extrem verzoegert/ruckelig, dann kompletter Stopp, Ton kam gar nicht.

### Root-Cause-Suche fuers Kernproblem (ergebnisoffen, nicht abgeschlossen)
- **Hardware verifiziert:** Pi 5 hat KEINEN Hardware-H.264-Encoder (nur `rpi-hevc-dec`, ein HEVC-Decoder, fuer H.264 nutzlos). Pipeline macht Decode+Encode von H.264 komplett in Software (`avdec_h264` + `x264enc`) - anders als Pi 4, der noch einen dedizierten H.264-Encoder-Chip hatte.
- **CPU waehrend Live-Test gemessen (docker stats, 1s-Intervall):** cast-relay Spitze nur 66% (von moeglichen 400% bei 4 Kernen), meist 25-50% - **kein eindeutiger CPU-Engpass**, widerlegt die einfache "Pi zu schwach"-Theorie zumindest als alleinige Erklaerung.
- **Nicht weiter verfolgt:** Netzwerk-/WLAN-Paketverlust zwischen Handy und Pi, tiefere GStreamer-Debug-Traces auf Element-Ebene, Audio-Pipeline-Verifikation (kam nie messbar Ton raus, trotz korrekt erkanntem `AAC-ELD 44100/2`-Format von UxPlay).
- **HLS-Latenz ist teilweise erwartbares Verhalten, kein Bug:** `target-duration=2` + `liveSyncDurationCount:2` in hls.js bedeutet mehrere Sekunden Puffer-Latenz SIND normal fuer HLS, nicht behebbar ohne komplett andere Technologie (WebRTC waere die technisch passende Loesung fuer echtes Low-Latency-Mirroring, aber ein eigenes, deutlich groesseres Engineering-Projekt, keine kleine Anpassung).
- **Home Assistant wurde als Alternative geprueft und verworfen:** HAs Cast-Integration ist fuer die umgekehrte Richtung (HA-Dashboard AUF Chromecast), das Community-Add-on "AirCast" bridged nur AirPlay-Audio zu Chromecast-Lautsprechern - beides loest nicht "iPhone-Video auf fremdes Android-Tablet spiegeln".

### Cleanup durchgefuehrt (12.09.2026)
- `docker compose down` in `/home/anurzh33/airplay-cast` - alle 3 Container (`uxplay`, `cast-relay`, `cast-watcher`) gestoppt+entfernt, Docker-Images geloescht.
- `MMM-CastView`-Block + zugehoeriger `page2`-Eintrag aus `config.js` entfernt (MMM-pages hat jetzt nur noch `page0`+`page1`). Backup als `config.js.bak-20260912` auf dem Pi.
- **NICHT geloescht** (bewusst, reversibel falls User doch nochmal will): Quellcode unter `/home/anurzh33/airplay-cast/` (docker-compose.yml, relay/watcher/uxplay Dockerfiles+Skripte) und der Modulordner `/home/anurzh33/magicmirror/modules/MMM-CastView/` liegen weiterhin auf der Platte, nur inaktiv.
- **Falls jemals reaktiviert wird:** `docker-compose.yml` hat jetzt einen `/var/run/docker.sock`-Mount im watcher-Service (Privileg-Hinweis: gibt dem Container Docker-Kontrolle) und `watch.sh` den entzerrten Restart-Mechanismus - beides sollte beim naechsten Versuch als Ausgangspunkt dienen, nicht nochmal neu erfinden.

### User-Workaround-Plan
User will sich stattdessen eine dedizierte Apple-TV-Box anschaffen (loest AirPlay in Hardware/nativ, kein Pi-Relay noetig). Kein Zeitdruck, "fuer spaeter" vermerkt.

## Aeltere Historie (23.07.2026, vor der Einstellung)
Nach ca. 15 Debug-Runden: Bild und Ton liefen erstmals durch, Vollbild erreicht. Zwei Hauptbugs damals gefunden+gefixt: fehlendes `position`-Feld verhinderte `getDom()`-Aufruf; `rtpbin` brach bei SSRC-Wechsel ab (durch direktes `rtpjitterbuffer` an `udpsrc` ersetzt, ohne `rtpbin`). Cache-Problem (RUN_ID-Segmentnamen, no-cache-Header, Video-Element-Neuerzeugung) und Bild/Ton-Sync blieben damals schon als offene Politur-Punkte - wurden nie final geloest, siehe oben.

## Fully Kiosk Remote-Admin (bleibt nuetzliches Werkzeug, unabhaengig vom Cast-Thema)
- URL: `http://192.168.178.68:2323/`, Login per Passwort (Wert steht in zugangsdaten.local.md, Stichwort fully-kiosk) (bewusst schwach gelassen, User-Entscheidung 12.09.2026: vertrauenswuerdiges Heimnetz, Zugriff soll fuer Claude einfach bleiben).
- Web-Console-API fuer Live-Logcat-aehnliche Diagnose: `curl -X POST 'http://192.168.178.68:2323/getWebConsoleEvents?type=json&startTime=<ms>&password=<siehe zugangsdaten.local.md, fully-kiosk>'`.
- Settings lesen/schreiben per REST: `?cmd=getStringSetting`/`setStringSetting`/`setBooleanSetting&key=X&value=Y&password=<siehe zugangsdaten.local.md, fully-kiosk>` - offizieller Weg statt rohes XML-Editieren.

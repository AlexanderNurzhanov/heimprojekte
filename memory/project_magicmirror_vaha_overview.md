---
name: project-magicmirror-vaha-overview
description: "Separates Heimprojekt (NICHT MIOS) - MagicMirror2 auf Raspberry Pi 5, angezeigt auf einem Vaha-X-Smartspiegel via Fully Kiosk Browser. Session-Uebersicht 23.07.2026."
metadata: 
  node_type: memory
  type: project
  originSessionId: f79e26f2-adf2-4e2e-9503-bfd650b9e1d0
  modified: 2026-09-12T16:17:23.445Z
---

WICHTIG: Dieses Projekt hat NICHTS mit MIOS zu tun. Reines privates Heimprojekt des Users (Smart Mirror). Wird aber ueber dieselbe Claude-Code-Session/denselben Projektordner verwaltet, daher Memory hier abgelegt.

## Infrastruktur
- **Raspberry Pi 5** unter `anurzh33@192.168.178.64` (SSH-Key hinterlegt, kein Passwort). Hostname `raspberry-pi-5` via mDNS manchmal nicht aufloesbar -> dann direkt IP nutzen.
- Laeuft als Docker-Host fuer mehrere Services: `magicmirror`, `adguardhome`, `jellyfin`, `homeassistant`, `portainer`, plus neu (siehe [[project_magicmirror_airplay_cast_status]]): `uxplay`, `cast-relay`, `cast-watcher`.
- Haupt-Compose-Datei: `/home/anurzh33/magicmirror/config/docker-compose.yml` (verwaltet magicmirror + homeassistant + adguard + portainer zusammen - vorsichtig editieren, nur den jeweils eigenen Service-Block anfassen).
- MagicMirror-Config: `/home/anurzh33/magicmirror/config/config.js`, Module: `/home/anurzh33/magicmirror/modules/`, beide bind-gemountet in den Container (Aenderungen wirken nach `docker restart magicmirror`).
- **Vaha X Smart Mirror**: separates Android-7.1.2-Geraet, IP `192.168.178.68`, zeigt MagicMirror nur als Webseite via **Fully Kiosk Browser** (WebView-Engine tatsaechlich Chromium 96.0.4664.104, NICHT die neuere 119 die an anderer Stelle auf dem Geraet auch installiert ist). ADB-Zugriff moeglich: `adb connect 192.168.178.68:5555`, Shell laeuft als **root** (`context=u:r:su:s0`). Ist ein wiederverwendetes/gebrauchtes Android-Geraet, keine originale Vaha-Firmware pur (siehe unten).

## Seiten-Layout (config.js, MMM-pages, class-basiert)
- **Seite 0 (Start)**: Radio (MMM-Radio), Uhr, Kalender-Agenda (MMM-CalendarExt3Agenda), Wetter aktuell+Vorhersage, MMM-Remote-Control (jetzt unsichtbar, kein `position` mehr)
- **Seite 1**: MMM-Fuel (Diesel+E5+E10, echter Tankerkoenig-Key `f91543c0-6f01-48f9-ac6a-e4bfb60d83ec` aktiv), MMM-SystemStats
- **Seite 2**: MMM-CastView (AirPlay-Cast-Anzeige, siehe [[project_magicmirror_airplay_cast_status]])
- **Navigation**: Doppel-Tipp (nicht mehr Wischen!) auf linke/rechte Bildschirmhaelfte via `MMM-SwipeNav` (Name blieb, Logik ist jetzt Doppel-Tipp-Erkennung, `maxTapGap: 400`ms). Grund fuer den Wechsel: Wischen reagierte unzuverlaessig und verschmutzte den Spiegel durchs haeufige Putzen.
- Kein Auto-Rotate zwischen Seiten (`timings.default: 0`).

## In dieser Session gebaute/reparierte Custom-Module (alle unter `/home/anurzh33/magicmirror/modules/`)
- **MMM-CastView**: siehe [[project_magicmirror_airplay_cast_status]] - noch nicht fertig.
- **MMM-SwipeNav**: Doppel-Tipp-Navigation (s.o.), umgeschrieben von urspruenglich Wisch-Geste.
- **MMM-WeatherFX**: Ersetzt statische Wetter-Icons durch animierte CSS-Szenen (Sonne+Strahlen, Wolken die an der Sonne vorbeiziehen, Nebel-Streifen, Regen-Tropfen, Gewitter mit Blitz, Schneeflocken). Alle 6 Kategorien fertig gebaut. Icon-Groesse per `font-size` auf `.wx-scene`/`.wx-scene--klein` skaliert (em-Einheiten), dieselbe CSS gilt fuer grosses Haupt-Icon und kleine Vorhersage-Tabellen-Icons. CSS liegt in `config/custom.css`. Fallback-Timer war urspruenglich 15000ms (Animation erschien bis zu 15s verspaetet) -> auf 1000ms reduziert. Ersetzt ein fruehes, simpleres `MMM-WeatherColors` (nur Farbe, keine echten Szenen) - das wurde geloescht.
- **MMM-StatColors** (bereits vor dieser Session vorhanden): RAM-Anzeige-Bug gefixt - `node_helper.js` nutzte `free`-Spalte $4 (echter sofort-freier RAM) statt $7 (verfuegbar inkl. Cache), zeigte faelschlich kritisch wirkende niedrige Werte obwohl der Pi eigentlich 6 von 7,9GB frei hatte. Live-Fix im gemounteten Modul-Ordner (persistiert).
- **MMM-EmojiFix**: GEBAUT UND WIEDER GELOESCHT. JS-Ansatz (twemoji.parse() per MutationObserver) hat NICHT funktioniert, auch nicht nach Shadow-DOM-Recherche (die war ein Holzweg - MMM-CalendarExt3Agenda nutzt fuer Text KEIN Shadow DOM, nur `iconify-icon`-Custom-Element fuer Icons tut das). Ersetzt durch reine CSS-Loesung (s.u.).

## Emoji-Fix (funktioniert, CSS-basiert)
- Root Cause: Alte Chromium-96-Engine hat fuer manche neuere Emoji (z.B. Party-Gesicht 🥳) keine Glyphen.
- Loesung: `@font-face` mit "Twemoji Mozilla" (TTF, ~1.4MB, von `github.com/mozilla/twemoji-colr` Release v0.7.0 heruntergeladen), liegt unter `/home/anurzh33/magicmirror/config/fonts/Twemoji-Mozilla.ttf`. `unicode-range` beschraenkt die Schrift NUR auf Emoji-Codepoints, normaler Text bleibt in der Theme-Schrift (`var(--font-primary)`). Angewendet auf `.CX3A` in `custom.css`. Funktioniert unabhaengig von DOM-Struktur, das war der entscheidende Vorteil ggue. dem JS-Ansatz.

## Wetter-Modul (openmeteo Provider)
- **DWD-ICON-D2-Modell-Fix wurde versucht und WIEDER RUECKGAENGIG GEMACHT**: Override der Provider-Datei `defaultmodules/weather/providers/openmeteo.js` per Docker-Bind-Mount (`overrides/openmeteo.js`) um `models: "dwd_icon_d2"` zu erzwingen. Ergebnis: **ICON-D2 hat nur ~48h Vorhersage-Reichweite**, dadurch verschwand die Mehrtage-Vorhersage (nur noch 2 Tage statt 5-6) UND die Werte aenderten sich kaum. Fix wieder entfernt (Mount-Zeile aus docker-compose.yml geloescht, Override-Datei geloescht, Container neu erstellt). Zurueck auf Open-Meteos automatische "best_match"-Modellwahl.
- Koordinaten in allen 3 Modulen (Wetter x2, MMM-Fuel) auf praezise Werte aktualisiert: `54.31886763558007, 10.052763164556014` (Kiel-Gegend) - war aber schon vorher fast identisch, keine echte Fehlerquelle.
- `maxNumberOfDays: 6` bei der Vorhersage-Instanz explizit gesetzt (Default war eh 5).
- **Restliche Wetter-Abweichung zur Handy-App ist normale Anbieter-Varianz** (andere Datenquelle/Modell/gefuehlte-Temperatur-Formel), nicht klar behebbar ohne komplett anderen bezahlten Provider.

## Vaha-Android-Geraet: Bereinigung Hintergrund-Apps
- Geraet ist ein wiederverwendetes/gebrauchtes Android-Geraet mit Restmuell von vorheriger Nutzung: Skype, TikTok, Instagram, Spotify, Firefox, YouTube Music, Zoom, TV-Browser, plus Root-Tools (RootCheck, DeviceInfoHW, ActivityLauncher, TermOnePlus - vermutlich vom Rooten/Einrichten).
- **Deaktiviert** (`pm disable-user --user 0 <pkg>`, reversibel via `pm enable`): `com.skype.raider`, `com.spotify.music`, `us.zoom.videomeetings`, `org.mozilla.firefox`.
- **Hintergrundbetrieb unterbunden, App bleibt nutzbar** (`appops set <pkg> RUN_IN_BACKGROUND ignore` - `RUN_ANY_IN_BACKGROUND` existiert auf dieser Android-Version NICHT, gibt Fehler): `com.zhiliaoapp.musically` (TikTok), `com.instagram.android`, `com.google.android.apps.youtube.music`, `com.internet.tvbrowser`.
- **Entdeckt, nicht angefasst**: `com.vaha.mirror` + `com.vaha.mirrorupdater` (die eigentliche native Vaha-App) sind installiert aber deaktiviert - der User nutzt bewusst Fully Kiosk + eigenen Pi statt der nativen Vaha-Cloud-Loesung. Koennte relevant werden falls native AirPlay/Cast-Unterstuetzung der Vaha-App mal gecheckt werden soll.

## MMM-Remote-Control
- `secureEndpoints: true` + `apiKey (Wert steht in zugangsdaten.local.md, Stichwort magicmirror-apikey)` gesetzt (wurde noetig fuer den Cast-Watcher, siehe [[project_magicmirror_airplay_cast_status]]).
- QR-Code UND komplettes sichtbares Panel deaktiviert (kein `position` mehr im Modul-Config-Block) - lief vorher mit falscher, nur intern gueltiger Docker-Bridge-IP (172.18.x.x) in der Anzeige, war eh nutzlos. Steuerung erfolgt direkt per echter LAN-IP vom Handy.
- REST-API-Syntax fuer Notifications mit garantiert korrektem Integer-Payload (wichtig fuer MMM-pages PAGE_SELECT): `curl -H "Authorization: apiKey <KEY>" http://<ip>:8080/api/notification/PAGE_SELECT/<N>` - Query-Param-Variante (`?apiKey=`) FUNKTIONIERT NICHT fuer strikte Int-Payloads, macht daraus ein Objekt `{param, apiKey}` statt reinem Int, MMM-pages lehnt das dann ab. Immer Header-Variante nutzen.

## Bring!-Einkaufsliste (fertig, funktioniert)
- Modul `MMM-Bring` (Fork `rkorell/MMM-Bring`, aktiv gepflegt, Touch-faehig) installiert, Seite 0 unten rechts (`position: "bottom_right"`, `classes: "page0"`).
- Echte Zugangsdaten hinterlegt (User-eigener Account, `listName: "Einkaufsliste"`). Anfangs 401 "email password combination not existing" trotz korrekter Daten - lag NICHT an falschen Credentials (User hat in echter Bring-App erfolgreich eingeloggt, direkter curl-Test von Zugangsdaten war ebenfalls erfolgreich) sondern das Modul hatte nach den fruehen 401-Fehlversuchen (Account war zu dem Zeitpunkt noch nicht fertig eingerichtet) offenbar aufgegeben zu pollen - einfacher `docker restart magicmirror` hat es gefixt.
- Sicherheitshinweis notiert: Bring-Passwort liegt im Klartext in config.js (Modul bietet keine Token-Alternative) - akzeptabel da Pi nur im Heimnetz erreichbar ist.

## Sprachassistent (Backend fertig, Mikrofon auf dem Geraet blockiert - offenes Hardware/OS-Problem)
Ziel: "Okay Nabu, wie ist das Wetter/stelle Timer" per Home Assistant Assist, lokal, kein Cloud-Dienst (Google/Amazon-eigene Assistent-SDKs sind 2026 fuer Selbstbau nicht mehr verfuegbar).

**Backend komplett aufgebaut, laeuft stabil**: 3 neue Docker-Container auf dem Pi (`wyoming-whisper` Spracherkennung Deutsch `tiny-int8`, `wyoming-piper` Sprachausgabe deutsche Stimme `de_DE-kerstin-low`, `wyoming-openwakeword`), alle unter `/home/anurzh33/voice-assistant/docker-compose.yml`, restart-policy `unless-stopped`. Home-Assistant-Integrationen darueber verkabelt (Wyoming x3), Assist-Pipeline "Deutsch Lokal" erstellt (Wakeword "Okay Nabu", STT/Conversation/TTS alle auf Deutsch). HACS installiert (Docker-Container-Variante: `docker exec homeassistant bash -c 'wget -O - https://get.hacs.xyz | bash -'`), "Voice Satellite" Integration darueber (`jxlarrea/voice-satellite-card-integration`), Satellit "Spiegel Flur" registriert (`assist_satellite.spiegel_flur`).

**Client-App "Kiosk Satellite"** (`jxlarrea/kiosk-satellite`, APK-Install per `adb install` - reine Installation ist unproblematisch, siehe [[feedback_adb_device_caution]]) auf dem Vaha installiert, mit Home Assistant verbunden (per Long-Lived Access Token, NICHT Login), Satellit zugewiesen. Hat eigene Remote-Admin-Web-Console auf Port 2324 (analog Fully Kiosk Port 2323, gleicher `getWebConsoleEvents`-API-Mechanismus, siehe [[project_magicmirror_airplay_cast_status]]).

**Warum es trotzdem nicht funktioniert**: Native Wakeword-Engine (`microWakeWord`, TensorFlow-Lite-JNI) scheitert mit `dlopen failed: cannot locate symbol "strtod_l"` - bekanntes, dokumentiertes Kompatibilitaetsproblem (TFLite ab v2.13 braucht eine libc-Funktion die erst mit Android 8 eingefuehrt wurde, Vaha laeuft auf Android 7.1.2). Kein App-Bug, hartes Versions-Limit. Kiosk Satellite nutzt IMMER die native Engine wenn es die App selbst ist (kein Browser-WASM-Fallback dafuer, das waere nur bei Nutzung OHNE Kiosk-Satellite-Wrapper der Fall).
Danach zusaetzlich entdeckt: das **eingebaute Mikrofon des Vaha liefert (in der Kiosk-Satellite-App) nur Stille** (`peak_rms=0.0000` durchgehend, obwohl Android es technisch als aktiv/aufnehmend meldet). Ein extern angeschlossenes USB-Mikrofon ("CMedia USB PnP Audio Device") wurde nach Umstecken erkannt und lieferte ECHTE (aber sehr leise, `peak_rms≈0.0005-0.0007`) Werte - Pegel liegt aber ~100x unter der Wakeword-Schwelle (`wakeRms=0.06`).

**KORREKTUR 12.09.2026 (Diagnose war zu voreilig):** User wies zurecht darauf hin, dass "Okay Google" (Google-App) UND Fully Kiosks eigene Akustik-Bewegungserkennung (`motionDetectionAcoustic`, siehe [[project_magicmirror_vaha_session_2026_09_12]]) beide zuverlaessig auf echten Umgebungston reagieren - beide nutzen dieselbe physische Mikrofon-Hardware. Das widerlegt die urspruengliche "Hardware-Defekt"-Hypothese fuer das eingebaute Mikrofon. **Wahrscheinlichere Erklaerung:** Ein App-spezifischer Bug in der Kiosk-Satellite-App selbst (falscher Audio-Source-Parameter o.ae.), nicht defekte Hardware. Fuer ein zukuenftiges eigenes Sprachassistenten-Setup (eigenes Skript statt Kiosk-Satellite-App) ist das eingebaute Mikrofon also vermutlich nutzbar, ohne extra Hardware kaufen zu muessen - nur halt nicht ueber den kaputten Kiosk-Satellite-Pfad.

**Fazit/Status**: Backend-Infrastruktur (Whisper/Piper/openWakeWord) ist ein voller Erfolg und wiederverwendbar. Mikrofon-Hardware-Frage jetzt eher entschaerft (s.o.) als noch im Juli angenommen - naechster Schritt waere ein eigener, direkter Audio-Capture-Test am eingebauten Mikro (z.B. via `tinycap` mit korrekten Geraeteparametern - erster Versuch am 12.09. scheiterte an falschen PCM-Device-Args, kein Beweis in irgendeine Richtung) statt vorschnell neue Hardware zu kaufen.

## MMM-Fuel Preis-Ampel (18.08.2026, eigene Erweiterung)
Neue Datei `modules/MMM-Fuel/priceHistory.js`: speichert bei jedem API-Abruf die Preise pro Station+Sorte mit Zeitstempel in `modules/MMM-Fuel/data/price-history.json` (7-Tage-Retention, aeltere Eintraege werden verworfen). `node_helper.js` ruft `updateAndClassify()` nach jedem Fetch auf, haengt `.priceColors = {diesel/e5/e10: 'green'|'yellow'|'red'|'neutral'}` an jede Station. Klassifizierung: Position im eigenen 7-Tage-Min/Max-Bereich, unteres Drittel=gruen, oberes Drittel=rot, Mitte=gelb, `min===max` (noch keine Bandbreite)=neutral. Template (`templates/MMM-Fuel.njk`) + CSS (`MMM-Fuel.css`, Klassen `.price-ampel-*`) entsprechend angepasst. MMM-Fuel ist KEIN Git-Repo (statischer Ordner, kein Update-Konflikt-Risiko). Backups der Originale liegen als `*.backup-vor-ampel-20260818`. Getestet per manuellem Node-Aufruf (Testdaten danach wieder geloescht) - Logik funktioniert. Braucht mehrere Tage echte Nutzung bis die Ampel aussagekraeftig wird (Bootstrap zeigt neutral).

**Erweiterung 06.09.2026:** Zusaetzlich 7-Tage-Min/Max pro Station+Sorte sichtbar gemacht (`station.priceRange[type] = {min, max}` in priceHistory.js, kleine gedimmte Zeile unter dem Preis im Template, ausgeblendet wenn min===max). Backups als `*.backup-vor-minmax-20260906`.

## Modul-Update-Vorfall 18.08.2026 (Lesson fuers naechste Mal)
Radio-Sender-Aenderung + Docker-Compose-Restart hatte scheinbar nicht gewirkt - Ursache war NICHT die Config, sondern der Container lief seit 3 Wochen (29.07) durch, `docker compose restart` (vermutlich falsches Verzeichnis/falscher Service-Name bei der Multi-Service-compose.yml) hatte ihn nie wirklich neu gestartet. Gezielter `docker restart magicmirror` hat sowohl Radio-Sender als auch einen (unabhaengigen) haengenden MMM-Fuel-Netzwerkfehler auf einen Schlag gefixt. **Lesson**: bei "Aenderung wirkt nicht" IMMER zuerst `docker inspect <container> --format {{.State.StartedAt}}` gegen die aktuelle Zeit checken, bevor tiefer debuggt wird.
Danach Modul-Updates gezogen (MMM-Bring per `git pull --rebase` wegen lokalem Commit "Eigene Anpassungen: kleinere Icons, weniger aggressives Rot" - WICHTIG: `git status --short` allein reicht nicht, IMMER auch volles `git status` pruefen ob Branch divergiert ist, sonst uebersieht man lokale Commits; MMM-CalendarExt3 42 Commits nachgezogen inkl. toSorted-Polyfill-Stash-Reapply in CX3_Shared-Submodul, s. [[project_magicmirror_airplay_cast_status]]-Nachbarschaft; MMM-Remote-Control+MMM-pages einfache Fast-Forwards). Alle npm-Installs liefen direkt auf dem Pi-Host (Node v24 dort installiert), kein AppArmor-Problem wie beim Oracle-Server.

## Offene Punkte fuer naechste Session (User will nahtlos weitermachen)
1. **AirPlay-Cast: GROSSER DURCHBRUCH heute** - Bild+Ton funktionieren erstmals! Zwei Kernbugs gefunden+gefixt (fehlendes `position`-Feld verhinderte `getDom()`-Aufruf; `rtpbin` brach bei SSRC-Wechsel mitten in der Session ab). Vollbild + Debug-Overlay-Ausblendung erledigt. **Noch offen**: Cache-Problem beim Neuverbinden (letzter Fix noch ungetestet) + Bild/Ton-Sync (Video hinkt hinterher). Voller Stand + naechste Schritte in [[project_magicmirror_airplay_cast_status]].
2. **Sprachassistent**: Backend fertig, Mikrofon-Hardware-Frage offen (siehe oben) - naechstes Mal entweder besseres USB-Mikrofon testen oder auf Push-to-Talk-Ansatz wechseln.
3. User wollte noch 1-2 weitere Module ansprechen (Details nicht genannt, im naechsten Gespraech erfragen).

---
name: project-pi-jellyfin-startzeit-2026-09-29
description: "Jellyfin/YummyKodik auf dem Pi - vollstaendiger Stand 29.09.2026 (laufender Build, Repo-Branches, Deploy/Rollback, Messergebnisse, Fallen) plus TODO fuer naechste Session. Vor jeder Jellyfin-Arbeit lesen, nichts davon neu pruefen."
metadata:
  node_type: memory
  type: project
  originSessionId: ee96ae02-8c8c-44e1-ab46-084ec8a72af6
  modified: 2026-10-01T16:38:19.693Z
---

Heimprojekt, nichts mit MIOS. Pi-Zugang: [[reference_home_assistant_pi_access]] (`raspberry-pi-5.local`!).

## Ergebnis-Stand 29.09.2026 (Ende)
Kodik-Start per Stoppuhr **14,1 s** (Apothekerin/Folge 5). Vorher 14,9 s, am Nachmittag ~13 s ueber Alloha. User frustriert: viel Aufwand, kaum Gewinn.
Test-Anime: "Kusuriya no Hitorigoto" / Apothekerin (Shikimori 54492, Yummy animeId 10531), Stimme "Дубляж StudioBand".

## Was auf dem Pi laeuft
- Plugin: eigener Build **2.2.5.0** in `/config/plugins/YummyKodik_2.2.5.0/` (DLL+PDB). NICHT upstream (queukat endet bei 2.0.1.0)! Upstream-Builds drueber = Player-Wahl weg (am 29.09. passiert). Unterschied zu upstream auf Typ-Ebene: `SeriesProviderPreference`, `UserSeriesProviderPreference`, `StreamProviderOverride` (= Player-Wahl Alloha/CVH/Kodik im Widget) + Activity-Log-Feature.
- Darin aktiv (Branch `cache-on-2.2.5.0`):
  1. Kodik-Link-Cache 3 Min (Direktpfad + Kodik-Fallback-Pfad), Flight-Dedup mit CancellationToken.None. Nachweis: pro Klick nur 1x "KodikTokenProvider cache hit" statt ~9x. Bringt nur ~1-3 s.
  2. Alloha: nach "Alloha manifest request failed" (403) 10 Min Skip pro Episode/Stimme (`RecentManifestRejections` in AllohaPlaybackService).
  3. `playbackBuffer.js` TARGET_SECONDS 60 -> 15. **Wirkungslos**: Gate greift nur, wenn Browser die Plugin-URL direkt spielt; bei Remux ueber Jellyfin (`/videos/.../master.m3u8`) nie. Overlay wurde nie gesehen.
- ffmpeg/ffprobe-Wrapper (erzwingt `-f hls`, weil Plugin-Manifest text/plain): **dauerhaft**. Dateien `~/jellyfin/yummykodik-ffmpeg-wrapper/{ffmpeg,ffprobe}` -> Mount `/opt/yk-wrapper:ro`, Installschleife im Compose-Entrypoint (mv Original -> `.real`, cp Wrapper; `$$` wegen Compose). Mit `docker compose up -d --no-deps jellyfin` verifiziert. Compose-Backup: `docker-compose.yml.bak-20260929-232006-vor-wrapper`.

## Quellcode (lokale /tmp-Kopien sind weg!)
Privates Repo des Users `yummi` (SSH-Key dieses Rechners hat Push-Zugriff; URL beim User erfragen bzw. `git remote -v` eines Clones - Account-Namen nicht notieren, Privacy-Wunsch):
- `v2.2.5.0-restored` = aus laufender DLL per ilspycmd 11.1 + PDB zurueckgewonnen (1 ILSpy-Artefakt in RefreshStateManager von Hand gefixt). Gegenprobe: Version, Ressourcen byte-identisch, 1193/1193 Signaturen, Literale identisch.
- `cache-on-2.2.5.0` = laufender Stand (3 Commits oben drauf).
- `main` + `kodik-link-resolution-cache` = upstream-2.0.1.0-Basis, FALSCHE Basis, nicht deployen. Enthaelt u.a. einen CVH-Resolve-Cache, der NICHT auf 2.2.5.0 portiert ist.
Build: `export PATH=$HOME/.dotnet:$PATH; dotnet build -c Release` im Branch-Root (.NET SDK 10.0.401 unter ~/.dotnet, net10.0, Jellyfin-Pakete 12.0.0-rc6). ilspycmd global installiert (`DOTNET_ROLL_FORWARD=Major`).

## Deploy / Rollback
Deploy: `scp YummyKodik.dll YummyKodik.pdb pi:/tmp/` -> `docker cp` nach `/config/plugins/YummyKodik_2.2.5.0/` -> `docker restart jellyfin` -> Log pruefen "Loaded assembly YummyKodik, Version=2.2.5.0" ohne ERR. Vorher Backup: `docker exec jellyfin tar -C /config/plugins -czf - YummyKodik_2.2.5.0 > ~/jellyfin_plugin_backups/<name>.tar.gz`.
Rollback aufs Original: `~/jellyfin_plugin_backups/YummyKodik_2.2.5.0-pre-cache-patch-20260929-214842.tar.gz` (DLL sha256 f5dd5c0c...624c).
Nach Aenderung an eingebetteten JS: Versionsparameter in `/jellyfin/jellyfin-web/index.html` aendert sich automatisch (Cache-Busting ok), User trotzdem Hard-Refresh.

## Gemessen - NICHT nochmal pruefen
- ffprobe-Analyse 0,6-1,8 s, unabhaengig von `-analyzeduration 200M -probesize 1G` (= Jellyfin-Default aus Emby.Server.Implementations, ENV `JELLYFIN_FFmpeg__analyzeduration`) -> keine Bremse.
- Pi remuxt 6-10x Echtzeit (20 s Video in 2-3 s inkl. Proxy) -> keine Bremse.
- Upstream hat nichts Neueres (Stand 29.09.).
- Alloha: seit 29.09. ~20:15 (Pi-Zeit UTC) CDN `vkvideo.cloud` -> 403 aufs Manifest, auch nach WebSocket-Token-Retry. Website im Browser laeuft sofort. Grund unklar (Drosselung durch viele Testaufrufe vs. Aenderung bei Alloha). Log-Text "does not carry the locked widget voice" ist IRREFUEHREND, echte Exception nur auf Debug sichtbar.
- Einmaliger GetTranslations-Timeout 19:54 war Netzwerk-Haenger, kein Bug.

## Wo die ~14 s stecken
~8 s VOR ffmpeg-Start: Browser<->Jellyfin-Abstimmung, ~6x `YummyKodikMediaSourceProvider: Provided 16 CVH media sources` (GetMediaSources) + ~5 Probe-Streamaufrufe, 2-4 s Luecken. Danach ~5-9 s bis Bild.

## Mess-Fallen
- Media-Segment-Warmup: ~50 s nach jedem Neustart und alle 30 Min, ~20 s lang, flutet Log mit "KodikTokenProvider cache hit" (andere Anime-IDs). Vor Tests auf "warmup finished" warten.
- "started playback" im Log != sichtbarer Start -> nur Stoppuhr des Users zaehlt; immer neue Folge nehmen (Cache).
- Debug-Logs nur via `~/jellyfin/config/config/logging.json` mit Override `"YummyKodik": "Debug"` + Restart; danach Datei wieder loeschen (aktuell geloescht).
- Browser-Konsole: `HLS Error: Type: otherError Details: internalException Fatal: false` - Ursache offen, vermutlich schon vorher da.

## Code-Befunde 01.10.2026 (Branch cache-on-2.2.5.0 gelesen, nichts geaendert)
- Remux-Grund belegt: ALLE MediaSources haben `SupportsDirectPlay = false` hart codiert, Path = `GetApiUrlForLocalAccess(Loopback)` = 127.0.0.1 -> fuer Clients unerreichbar. Die text/plain/timed_id3-Verdachte aus TODO 0 sind damit hinfaellig.
- Alloha braucht Header (Authorizations Bearer, Accepts-Controls, Origin, Referer), CVH Cookies+Referer+Origin+UA -> Proxy auf Pi zwingend. Kodik-Proxy sendet nur Accept-Header, Kodik-MP4-Pfad ist schon heute reiner 302-Redirect aufs Kodik-CDN (`KodikClient.BuildMp4Url`).
- Starker Verdacht fuer die ~8 s (unbelegt, messen!): `GetMediaSources` loest bei JEDEM der ~6 Aufrufe Alloha komplett auf (`HlsPlaybackManifestResolver.ResolveAsync` auf eigenen Loopback-Stream-Endpunkt), auch wenn Kodik gewaehlt ist.

## Messung 01.10.2026 17:05 (Folge 16, Kodik): 1:58 min (!)
- Log: ~9x GetMediaSources ("Provided 16 CVH"), jede 5-22 s; ffmpeg erst nach 82 s. KEINE Alloha-Logzeilen -> Alloha-Mehrfachaufloesung war NICHT der Haupttreiber (bei Player=Kodik leitet der alloha-Stream-Endpunkt auf Kodik um).
- Hauptursache Netz: Pi haengt nur per WLAN (eth0 DOWN, 5 GHz Kanal 120, -52 dBm, Power save ON, rx bitrate 7,2 Mbit). Download Pi ~0,6 MB/s vs. Desktop ~22 MB/s im selben Netz.
- Code-Verstaerker: `LoadYummyVideoCatalogAsync` laedt `api.yani.tv/anime/{id}?need_videos=true` (771 KB) OHNE Cache, 2x pro GetMediaSources (CVH+Alloha-Task) -> ~18 Downloads pro Klick. Desktop 0,4 s, Pi 3-13 s. need_videos=false waeren nur 17 KB. Alloha-API-Katalog hat dagegen 10-Min-Cache.

## Seit 01.10.2026 ~17:25: Pi am LAN
eth0 1 Gbit, DHCP `192.168.178.80` (Default-Route metric 100), wlan0 `.64` bleibt parallel (AdGuard-DNS des ganzen Netzes zeigt auf .64!, `raspberry-pi-5.local` loest auf .64 auf). Download 0,6 -> 27 MB/s, Yummy-Katalog 0,3 s.
Stoppuhr Folge 22 (Kodik): **15,3 s** (WLAN-Messung davor 1:58 min). Log: Klick ~:01 -> erster Kodik-Redirect :03,4 -> ffprobe "Unsupported codec 98313" :08,6 -> AniDB-Metadaten-Provider laeuft :10 (!) -> 1. GetMediaSources fertig :11,8 -> 5 weitere GetMediaSources a 0,2-2 s -> ffmpeg :14,4 -> started playback :16,7. 9 "Stream redirect" = 9 neue Kodik-Proxy-Sessions pro Klick. Feinzerlegung braucht Debug-Log.

## Debug-Messung 01.10.2026 17:41 (Folge 21, Browser .80): 15,5 s - logging.json danach wieder GELOESCHT
- Gesamtbild aus 4 Messungen (Browser + Moonfin iOS, beide gleich langsam; Player-/Stimmenwahl gilt serverseitig auch in Moonfin, `tr=3084`):
  1. ~1 s Kodik-Link (Cache greift).
  2. **~5 s = erstes Kodik-Segment 4,65 MB bei ~1 MB/s.** Reproduziert per curl ueber Proxy (ep17/18: 4,75 s, ttfb 40 ms -> Proxy streamt, puffert nicht). Kodik-CDN direkt: Pi 1,37 MB/s, Desktop 1,39 MB/s -> Kodik drosselt pro Verbindung, NICHT Pi/Proxy. Folgesegmente 0,5-2 MB.
  3. ~4-5 s: 6-13x GetMediaSources + je neue Kodik-Proxy-Session, dazu bei Erst-Abspielen einer Folge AniDB-Metadaten-Refresh mitten im Start (vermutlich durch Laufzeit-NFO-Write `PersistEpisodeRunTimeToNfoAsync` -> LibraryMonitor). Folge 24 ohne AniDB: 12,9 s, mit: 15,3/15,5 s.
  4. ~2 s ffmpeg bis Bild.
- Range-/Parallel-Download-Test gegen Kodik NICHT aussagekraeftig (404/leere Manifeste nach vielen Abrufen, evtl. Drosselung) -> nicht weiter haemmern.
- Hebel-Kandidaten: PreferredQuality 720->480 (nur Config, kleineres 1. Segment), Media-Sources/Kodik-Session pro Item kurz cachen, NFO-Write/AniDB-Refresh beim Abspielen vermeiden, ggf. Range-Parallel-Download im Proxy (erst testen ob Kodik das erlaubt).

## Stand Ende 01.10.2026: User frustriert, Optimierung vorerst gestoppt
User lehnt 480p ab (TV/Beamer), findet Vorladen (Weg A) und Vorwaermen (Weg B, geschaetzt 4-8 s Gewinn) "zu doof". Ziel war nur: werbefrei + Fortschritt geraeteuebergreifend. Erwaegt, wieder direkt die Website zu nutzen (<2 s). NICHT ungefragt neue Optimierungsrunden vorschlagen. Offen bleibt unabhaengig davon: AdGuard-DNS haengt an WLAN-IP .64, Pi laeuft jetzt per LAN (.80).

## CVH als Standard-Player LIVE seit 01.10.2026 18:37 (Branch `cvh-default` = cache-on-2.2.5.0 + Commit 5ae2471, gepusht; ab jetzt DIESER Branch = laufender Stand)
- Messung vorher: CVH-Folge (Schwerer Ritter, Folge 10) 5,3 s vs. Kodik 13-15 s.
- Befund: In `TryResolveProviderPreferenceOverrideAsync` stand ohne Serienwahl hart `preference = "kodik"` -> fast alles lief ueber Kodik (NICHT Alloha-403-Kaskade, wie ich zuerst behauptete).
- Aenderung (einzige): ohne Serienwahl -> `"cvh"`; Kodik-native .strm (type=shikimori, 101 von 1647) bleiben bei Kodik (`return null`). Bibliothek: 945 provider=alloha, 601 provider=cvh, 101 Kodik-native.
- Fallback-Realitaet: alloha-native ohne Wahl -> CVH -> Kodik (Alloha per excludedFallbackProvider raus); cvh-native -> CVH -> Kodik -> Alloha. Serienwahl (6 Serien: 4 cvh, 2 kodik inkl. Apothekerin) unveraendert vorrangig.
- Verifiziert: alloha-native Folge (animeId 24394) liefert Content-Location `/YummyKodik/cvh-proxy/...`. Laufende DLL sha256 6feb85d1...9e52. Backup davor: `~/jellyfin_plugin_backups/YummyKodik_2.2.5.0-cache-vor-cvh-default-20261001-183727.tar.gz`.
- Offen fuer spaetere Session: Widget-Umbau (Stimme waehlen -> schnellster Player mit dieser Stimme, Reihenfolge CVH->Kodik->Alloha), evtl. PreferredQuality 1080 fuer CVH testen.

## TODO naechste Session (in dieser Reihenfolge)
0. **User-Idee (Prioritaet): Direct Play statt Remux.** Plugin ist offenbar dafuer gebaut (playbackBuffer.js-Gate greift nur bei Direct Play der Plugin-URL). Erst klaeren WARUM Jellyfin remuxt: `TranscodeReasons` in der PlaybackInfo-Antwort (Browser-Netzwerk-Tab). Verdacht, unbelegt: text/plain-MIME des Plugin-Manifests (derselbe Grund wie fuer den ffmpeg-Wrapper) oder `timed_id3`-Datenspur. Bei Direct Play greift dann das Puffer-Gate wirklich -> TARGET_SECONDS bewusst waehlen (Punkt 4 dann neu bewerten).
1. Messplan zuerst: Browser-DevTools Netzwerk-Timeline (HAR) beim Klick + Log + Stoppuhr -> welche Requests die ~8 s vor ffmpeg fuellen.
2. Untersuchen: warum GetMediaSources ~6x pro Klick, ob 16 CVH-Quellen (Versionen) pro Folge noetig sind (MediaSourceProvider/`CreateStrmPerVoiceTranslation`), `SupportsProbing = !runTimeTicks.HasValue` (Probe nur ohne Laufzeit).
3. Erst nach Beleg (Hypothese pruefen, ob Codepfad ueberhaupt greift!) aendern, mit Backup, dann Stoppuhr-Test.
4. `TARGET_SECONDS` in playbackBuffer.js wieder auf 60 (wirkungslos, nur Abweichung vom Original).
5. Alloha-403 erneut testen (Player-Wahl Alloha). Wenn weiter 403 -> Alloha-Aenderung, Upstream-Problem.
6. Optional: Stack-Trace der HLS-internalException aus der Konsole holen.

**Why:** User will ~Website-Tempo; am 29.09. wurden 2 h mit falschen Hypothesen verbracht (falsche Plugin-Basis, Puffer-Theorie ungeprueft).
**How to apply:** Keine Deploys ohne vorherigen Beleg und Nutzerfreigabe; laufende DLL-Version vor jedem Tausch pruefen.

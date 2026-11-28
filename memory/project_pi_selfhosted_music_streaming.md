---
name: project-pi-selfhosted-music-streaming
description: "Selbstgehosteter Musik-Stream auf raspberry-pi-5 (Navidrome + gepatchtes music-play), Status und offene Punkte"
metadata:
  node_type: memory
  type: project
  originSessionId: 807f52d4-2e73-4ba0-8c5e-8307d959659d
  modified: 2026-09-27T10:50:12.457Z
---

Ziel: YouTube-Music-Premium-Erlebnis (sofortiges Abspielen, echte CarPlay-Warteschlange
statt nur "Weiter"-Skip) selbst hosten, ohne die komplette Musikbibliothek lokal zu
bunkern. Ausgangspunkt: YT Music in CarPlay erlaubt keine freie Songauswahl/Queue.

## Architektur
- **Navidrome** auf dem Pi (`/home/anurzh33/navidrome/`, Port 4533): Bibliotheks-Backend,
  Multi-User nativ (eigene Accounts fuer den User und seine Frau + spaeter ggf. Kind).
  Musik-Ordner: `/home/anurzh33/music` (ro fuer Navidrome).
- **music-play** (Fork von github.com/PaulG67/music-play, eigenes privates Repo
  `github.com/AlexanderNurzhanov/music-play`, `upstream`-Remote zeigt aufs Original) auf
  dem Pi (`/home/anurzh33/music-play/`, Port 5080): Subsonic-API-Bruecke, streamt neue
  YouTube-Music-Songs live (yt-dlp, kein Download-first) und cached sie im Hintergrund;
  importierte "Keeper"-Songs landen dauerhaft in Navidromes Musikordner.
- Beide Container per Docker Compose, `/home/anurzh33/<service>/`-Konvention wie die
  anderen Dienste auf dem Pi (Jellyfin, HA, etc.). LAN-IP des Pi: `192.168.178.64`.

## Eigener Patch (Multi-User)
music-play war urspruenglich Ein-Personen-Tool (ein festes Subsonic-Passwort, keine
Owner-Zuordnung bei Favoriten/Playlists/Verlauf). Patch (Commits in unserem Fork):
- Subsonic-Login wird nicht mehr lokal geprueft, sondern per `ping.view` live an
  Navidrome delegiert (`app/navidrome/client.py::verify_credentials`) - neuer
  Navidrome-Account funktioniert automatisch, kein eigener Userstore mehr noetig.
- `Star`, `Rating`, `Playlist`, `PlayEvent` haben eine `owner`-Spalte, alle Repo-Funktionen
  und Subsonic-Handler sind pro Nutzer skaliert. Playlists nutzen das vorhandene
  `public`-Feld fuer geteilte (Auto-)Playlists.
- Bewusst NICHT angefasst: die Browser-PWA (`app/api/web.py`) - bleibt beim alten
  Ein-Identitaet-Modell, kein eigener Login-Screen (haette komplett neu gebaut werden
  muessen, war nicht Teil des Scopes).
- Service-Account fuer music-plays Hintergrundarbeit (Scan/Import/Suche gegen Navidrome):
  eigener separater Navidrome-Account `music-play-service` (bewusst nicht der
  Admin-Account des Users - Least-Privilege, Passwort liegt im Klartext in der
  Compose-Datei auf dem Pi).

## Gefundene/gefixte Bugs (alle im Fork gepatcht + gepusht)
- **browser.json-Kontamination**: Chromium/Brave "view source" beim Header-Kopieren
  fuegt ungueltige HTTP/2-Pseudo-Header als eigene JSON-Keys hinzu (z.B. der komplette
  Request-Pfad als Key). Fuehrte zu "400 Bad Request" bei jeder YTM-Suche. Fix: diese
  Keys aus der Datei entfernen (Skript direkt im Container ausgefuehrt).
- **YTM_LANGUAGE=de bricht gefilterte ytmusicapi-Suchen**: Unfiltered Search lieferte
  Songs ohne Interpret-Feld ("Unbekannter Interpret"), die vorhandene Nachlade-Logik
  (`app/ytm/client.py::search_all`) prüfte nur die Anzahl, nicht ob Interpret-Daten
  fehlen - Fix im Code (Nachlade-Bedingung erweitert + korrektes Ersetzen statt nur
  Anhaengen). ZUSAETZLICH: `language='de'` selbst bricht ytmusicapi's gefilterte
  (`filter=songs/albums/artists`) Suche komplett (0 Treffer), nur bei `language='en'`
  funktioniert sie. Config auf `YTM_LANGUAGE=en` umgestellt - das hat auch das "Suche
  findet nur meine Listen"-Symptom in Amperfy mit geloest (war derselbe Bug).
- **Reale YouTube-Personalisierung ist server-weit, nicht pro Navidrome-User**:
  `YTM_AUTH_FILE` (der eingehaengte `browser.json`-Cookie-Export) ist eine einzige
  geteilte Verbindung fuer die ganze music-play-Instanz - die Frau sieht dieselben
  YouTube-Empfehlungen/Playlists wie der User, das ist NICHT wie die sauber getrennten
  Navidrome-Favoriten/Playlists. Bewusst so akzeptiert, kein Fix geplant.

## Sicherheitsvorfall (Kenntnis, kein Blocker)
Amperfy sendet Subsonic-Auth per Klartext-`p=`-Parameter in der URL - das echte
Navidrome-Passwort des Users landete dadurch in den Docker-Access-Logs auf dem Pi
(sichtbar via `docker logs`). User wurde gebeten, das Passwort zu aendern.

## Client-App-Saga (Stand: Session vom 2026-09-23)
- **Amperfy** (kostenlos, Open Source): Server-seitig alles korrekt verifiziert
  (Live-Suche liefert nachweislich richtige Daten fuer exakt Amperfys Anfragemuster),
  trotzdem zeigt die App in der Praxis nur die bereits bekannte Bibliothek bei der
  Suche - Ursache liegt clientseitig, von hier aus nicht weiter debuggbar. Verworfen.
- **play:Sub** (5,99€, iOS): Von Anfang an bester verifizierter Kandidat (CarPlay-Queue
  + Crossfade + Gapless, vom music-play-Autor selbst als kompatibel gelistet). Kosten
  bei Mehrfachnutzung: eigene Geraete unter gleicher Apple-ID = einmal zahlen; Frau
  braucht eigenen Kauf falls andere Apple-ID UND kein Family Sharing (unklar ob
  unterstuetzt, User soll das direkt im App Store pruefen).
- **Substreamer** (kostenlos, Open Source, aktuell v8.0.91): Suche funktioniert sofort
  und sauber, UI besser als Amperfy laut User. CarPlay + Crossfade + Gapless + Graphical
  EQ mit ReplayGain alle bestaetigt im echten App-Store-Eintrag (nicht auf der
  Marketing-Website substreamer.org, die ist veraltet/unvollstaendig - Lesson: bei
  App-Feature-Checks immer den App-Store-Eintrag selbst pruefen, nicht nur die
  Projekt-Website). Crossfade/Gapless erst seit v8.0.89 (frisch), moegliche
  Kinderkrankheiten nicht auszuschliessen. **User testet CarPlay im Auto real am
  24.09.2026** - Ergebnis noch offen. Fallback play:Sub bleibt jederzeit moeglich,
  reine App-Wahl, Backend ist identisch fuer beide.
- **Wichtig, separates Thema:** music-plays eigenes "AutoEq-Profil importieren" (PWA-
  Einstellungen) betrifft NUR den eingebauten Browser-Player (Web-Audio-API), nicht
  Substreamer/Amperfy/play:Sub - die haben ihre eigene native EQ, komplett getrennt und
  nicht server-synchronisiert. Ausserdem ist die PWA-EQ-Einstellung (`Setting`-Tabelle)
  bewusst nicht Teil des Multi-User-Patches, also geraete-/personenuebergreifend geteilt
  falls doch mal genutzt.

## Weitere gefixte Bugs (Session 23.09., nach CarPlay-Test-Vorbereitung)
- **yt-dlp Bot-Check ("Sign in to confirm you're not a bot")**: yt-dlp lief komplett
  anonym, YouTube blockte intermittierend. Fix: eigene `cookies.txt` (Netscape-Format,
  via Browser-Extension "Get cookies.txt LOCALLY" exportiert - ANDERES Format als die
  `browser.json` fuer ytmusicapi!) unter `/config/ytdlp_cookies.txt` eingehaengt,
  `YTDLP_COOKIE_FILE` in Compose gesetzt. Seitdem 4/4 frische Songs sauber aufgeloest.
- **Falsche Dauer-Anzeige im Client (Substreamer, vermutlich generell)**: `DEFAULT_BITRATE`
  war auf 128kbps hardcodiert, YouTube Musics tatsaechliche bestaudio-Selektion liegt
  aber empirisch bei ~256-257kbps (an mehreren frischen Live-Streams verifiziert, Real-
  Groesse/echte-Dauer-Ruckrechnung stimmte exakt). Clients, die Dauer aus
  (empfangene Bytes / deklarierte Bitrate) neu berechnen, liefen dadurch weit ueber die
  echte Songlaenge hinaus ("6 Minuten bei jedem Song"-Symptom). Fix: Default auf 256
  angehoben + `song_entity()` nutzt jetzt die echte Bitrate/Groesse aus dem Stream-Cache
  (`streams.cached_entry()`), sobald ein Song einmal gespielt wurde.
- **Lesson:** App-Feature-Behauptungen (CarPlay, Crossfade) nur ueber offizielle
  App-Store-Eintraege ODER GitHub-Changelogs verifizieren, nicht ueber Projekt-
  Marketing-Websites - die hinken bei kleineren Open-Source-Apps oft hinterher
  (Substreamer-Website nannte weder CarPlay noch Crossfade, obwohl beides laengst
  im Store-Eintrag stand).

## Offener Bug: falsche Dauer-Anzeige in Substreamer (Session 23.09. Abend, ungeloest)
Der Bitrate-Fix (siehe oben, 128->256 + Cache-Wert-Nutzung) hat das Problem NICHT
geloest, obwohl er server-seitig nachweislich korrekt ist:
- Fuer den exakten Song aus dem echten User-Test ("AKON" von Jazeek, `t_s9aGh3ZuWYY`)
  ist die Server-Antwort 100% in sich stimmig: deklarierte Dauer 139s, Groesse/
  Bitrate rechnen sich exakt auf dieselben 139s zurueck. Trotzdem zeigt Substreamer
  ~4 Minuten statt 2:19.
- **Entscheidender Test:** `STREAM_MODE` testweise auf `redirect` gestellt (Client
  laedt Audio DIREKT von Googles CDN, unser Server ist komplett aus dem Audio-Pfad
  raus) - Fehler blieb IDENTISCH bestehen. Das beweist zweifelsfrei: Der Bug liegt
  NICHT in unserem Code/Proxy, sondern entweder in Substreamers eigener Dauer-
  Erkennung (z.B. iOS-AVPlayer-Heuristik bei progressiv gestreamten M4A-Dateien)
  oder ist inhaerent an dem, was Googles CDN selbst ausliefert.
- `STREAM_MODE` wurde am Ende der Session wieder zurueck auf `proxy` gestellt
  (Standard/empfohlen laut music-play-Doku, noetig fuer zuverlaessige Offline-
  Downloads/Caching).
- **GELOEST/EINGEGRENZT (Session 26.09.):** `ffprobe` direkt auf die gecachte Audiodatei
  (`/cache/audio/s9aGh3ZuWYY.m4a`) angesetzt - Container-Metadaten sind zu 100% korrekt
  (Dauer 138,35s, Bitrate ~257kbps, Groesse 4.456.240 Bytes, alles konsistent mit dem
  echten Song). Damit ist die komplette Kette bewiesen fehlerfrei: Server-Metadaten
  korrekt, rohe YouTube-Datei korrekt (ffprobe), Redirect-Modus (Server raus aus dem
  Pfad) zeigt trotzdem den Fehler. **Schlussfolgerung: 100% ein Substreamer-App-Bug,
  nicht reparierbar von unserer Seite.**
- **BESTAETIGT GELOEST (26.09.):** play:Sub gekauft, Dauer-Anzeige funktioniert dort
  korrekt - bestaetigt zweifelsfrei: war ein reiner Substreamer-App-Bug, kein Backend-
  Problem. User-Feedback: play:Sub funktioniert, ist UI-technisch aber "nicht schoen"
  im Vergleich zu Substreamer - bewusster Trade-off (Zuverlaessigkeit vor Design),
  akzeptiert. Substreamer bleibt evtl. als Zweit-App fuers Sofa/Browsing nutzbar
  (Suche/UI dort besser), play:Sub fuer echtes Abspielen/CarPlay.
  CarPlay-Live-Test im Auto mit play:Sub steht noch aus (Stand 26.09., Rueckfrage
  gestellt).

## Jellyfin-Nebenprojekt: YummyKodik Qualitaets-/Tonspur-Fallback (Session 26.09.)
Getrenntes Heimprojekt (nicht music-play), aber gleiche Pi. User wollte: automatischer
Fallback statt Fehler, wenn gewaehlte Qualitaet/Tonspur fuer eine Episode nicht
existiert, plus Anzeige der pro Episode tatsaechlich verfuegbaren Optionen.

**Befund:** YummyKodik 1.2.1.0 (installiert) hat dieses Feature schlicht nicht, kam
erst mit 2.0.0.0 ("Backup-Quelle"-Fallback). Voraussetzung: Jellyfin 12 (User lief auf
10.11.11). Das war ein grosser, ungeplanter Nebenschauplatz.

**Durchgefuehrt (mit Backup vorher, `/home/anurzh33/backups/jellyfin-config-backup-*.tar.gz`):**
- Recherche ergab: TMDb Box Sets Plugin crasht nachweislich auf Jellyfin 12.1
  (GitHub-Issues #133/#137) - User liess es komplett entfernen (nutzt Boxsets eh nicht).
  Skin Manager (danieladov-Fork, targetAbi 10.7.0.0, seit 2024 unmaintained) ebenfalls
  entfernt.
- Jellyfin 10.11.11 -> 12.1.0 upgrade (Docker-Image, Service liegt in
  `/home/anurzh33/homeassistant/docker-compose.yml`, Projekt "homeassistant", NICHT im
  eigenen Ordner trotz `/home/anurzh33/jellyfin/config` als Volume-Pfad - ungewoehnliche
  Struktur, beim naechsten Mal dort suchen). AniDB/Fanart/TheTVDB/Trakt haben sich
  automatisch aktualisiert (Jellyfin-eigener Update-Mechanismus). YummyKodik musste
  manuell im Plugin-Katalog auf 2.0.1.0 aktualisiert werden (User hat das selbst gemacht).
- **GOTCHA, wird bei jedem Jellyfin-Update wiederkehren:** YummyKodik 2.0.x injiziert ein
  Bootstrap-Script direkt in `/jellyfin/jellyfin-web/index.html` (fuer das Tonspur-Auswahl-
  Widget). Diese Datei/der Ordner gehoert im offiziellen Docker-Image `root:root`, der
  Jellyfin-Prozess laeuft aber als `1000:1000` - Injection schlug mit
  `UnauthorizedAccessException` fehl, Tonspur/Player/Qualitaet komplett verschwunden.
  Fix: `docker exec -u root jellyfin chown -R 1000:1000 /jellyfin/jellyfin-web/` +
  Neustart. **Das ist NICHT persistent** (liegt in der Container-Schreibschicht, nicht
  in einem Volume) - nach jedem Image-Update/Recreate muss dieser chown wiederholt
  werden. Aehnliches Muster wie der wiederkehrende Govee-BLE-Fix bei Home Assistant,
  siehe [[project_ha_govee_ble_rc_import_fix]].
- Altes URL-Schema in bestehenden .strm-Dateien (`provider=cvh&animeId=...`) bleibt mit
  der neuen Plugin-Version abwaertskompatibel funktionsfaehig (getestet) - die 1555
  bereits vorhandenen Episoden sind nicht betroffen.
- **Noch zu verifizieren (User testet gerade):** Ob Tonspur-/Player-/Qualitaetsauswahl
  nach dem chown-Fix in der Web-UI/App tatsaechlich wieder sichtbar ist.

**Separater Sicherheitsfund:** `YummyPassword` in der Plugin-Config ist identisch mit
dem Navidrome-Passwort, das schon mal geleakt ist (Passwort-Wiederverwendung ueber
mehrere Dienste). User um Aenderung gebeten.

**AUFGEKLAERT (Provider/Qualitaet):** Kein Bug, sondern bewusste Architektur-Aenderung
des Entwicklers. `GetMediaSources()` fragt jetzt NUR den in der .strm-Datei fest
hinterlegten Provider ab (bei euch `provider=cvh`) statt live alle drei (Alloha/CVH/
Kodik) abzufragen und dir per natives Jellyfin-"Versionen"-Dropdown die Wahl zu lassen.
Verifiziert per echtem PlaybackInfo-API-Call: 11 MediaSources, aber alles Tonspur-
Varianten (AniLibria, DEEP, etc.), keine Provider- oder Qualitaets-Eintraege mehr -
identisch mit der Tonspur-Widget-Liste (dieselben Daten, zwei UI-Wege). Provider-Wahl
ist als Feature schlicht weg (nicht wiederherstellbar ohne groesseren Umbau).

**ECHTER BUG GEFUNDEN UND GEFIXT:** `CvhClient.cs::GetQualityDistanceScore` bestrafte
jede Qualitaet UEBER `PreferredQuality` (1080) mit +100000 Malus - waehlte also lieber
720p als 1440p, wenn PreferredQuality=1080 war. Exakt das Gegenteil von "1080 als
Mindestqualitaet, mehr wenn verfuegbar". Fix im eigenen Fork
`github.com/AlexanderNurzhanov/yummi (privat, kein Fork; per SSH git@github.com:AlexanderNurzhanov/yummi.git)` (privat, `upstream`-Remote zeigt auf
`queukat/YummyKodik`): PreferredQuality gilt jetzt als Untergrenze, hoehere Qualitaet
gewinnt immer, nur bei Nicht-Erreichen der Untergrenze wird auf naechstbeste darunter
zurueckgefallen. Gebaut mit lokal installiertem .NET 10 SDK (kein sudo, `~/.dotnet`),
ueber das offizielle `scripts/package.sh` verpackt (wichtig: NICHT rohes `dotnet build`
nutzen, das vergisst HtmlAgilityPack.dll - `dotnet publish` via package.sh sammelt alle
Laufzeit-Abhaengigkeiten korrekt). Deployed auf
`/home/anurzh33/jellyfin/config/plugins/YummyKodik_2.0.1.0/`, laedt fehlerfrei.
**Noch zu bestaetigen:** User testet ob Bildqualitaet jetzt spuerbar besser ist.

**PROVIDER-WAHL WIEDERHERGESTELLT (selber Session, Folge-Patch):** `GetMediaSources`
fragt jetzt CVH UND Alloha parallel ab (beide teilen sich den `YummyStreamRequest`-Typ,
liess sich sauber zusammenfuehren) statt nur den einen Provider aus der .strm-URL.
Kodik haengt zusaetzlich dran. Jeder Provider-Call einzeln mit Try/Catch abgesichert
(`TryGetSourcesAsync`) - faellt Alloha aus (laut User oft unzuverlaessig), bleiben
CVH/Kodik trotzdem nutzbar. Zusatzproblem entdeckt+gefixt: gleichnamige Uebersetzungen
von unterschiedlichen Providern (z.B. "AniLibria" bei CVH UND Alloha) wurden vor dem
Namens-Tagging ununterscheidbar in Jellyfins nativer Auswahl - jede Quelle bekommt jetzt
einen Provider-Suffix ("AniLibria (CVH)" vs. "AniLibria (Alloha)").
Verifiziert per echtem PlaybackInfo-API-Call (12 Quellen, alle korrekt beschriftet,
inkl. eines zusaetzlichen Alloha-Eintrags der vorher fehlte). Deployed, laedt fehlerfrei.
Damit sind beide urspruenglichen Anliegen (Qualitaet + Provider-Wahl) technisch geloest -
User bestaetigt noch den Live-Eindruck in der echten UI.

**Client-Architektur-Erkenntnis (verifiziert):** Es gibt zwei offizielle Jellyfin-iOS-
Apps - "Jellyfin for iOS" (Web-Wrapper, volle Tonspur-/Qualitaetskontrolle wie im
Browser) und "Swiftfin" (komplett nativ). Fuer Apple TV ist fehlende Tonspur-Auswahl
ein dokumentiertes, bekanntes Einschraenkung der offiziellen App (GitHub/Forum bestaetigt),
kein Bug unsererseits. User hat Philips-TV mit Android/Google TV, hier vermutlich
aehnliche native-Client-Einschraenkung, nicht weiter untersucht.

## CarPlay-Testergebnis (27.09.) + zwei weitere gefixte Bugs

**CarPlay mit play:Sub im Auto: nicht nutzbar** - haeufige Pausen/ungewolltes
Weiterspringen nach paar Sekunden. Ursache gefunden: User hat WireGuard bewusst per
On-Demand-Regel NUR auf Mobilfunk aktiv (Sicherheitsentscheidung, kein VPN bei
fremden WLANs). Kabelloses CarPlay verbindet das iPhone aber mit dem Auto-WLAN (nur
fuer Bildschirmspiegelung, kein Internet) - iOS wertet das trotzdem als "WLAN aktiv"
und deaktiviert das VPN komplett fuer die gesamte Fahrt, wodurch der Zugriff auf die
private LAN-IP durchgehend fehlschlaegt (Mobilfunk selbst blieb aktiv, daher
funktionierten Suche/Browsen weiter). Drei Loesungsoptionen genannt, keine erfordert
Sicherheits-Kompromiss: (a) kabelgebundenes CarPlay (kein Auto-WLAN noetig), (b)
Offline-Downloads in play:Sub vor der Fahrt, (c) gezielte WireGuard-On-Demand-Ausnahme
nur fuer die SSID des eigenen Autos. Noch nicht final entschieden/getestet.

**Bug gefunden+gefixt: Crossfade brach bei nie zuvor gespielten Songs ab.** Ursache:
play:Sub schickt ~10-15s vor der Wiedergabe einen HEAD-Request
(`estimateContentLength=true`) um vorzupuffern - music-plays `/rest/stream`-Endpoint
liess nur GET/POST zu, HEAD kam als 405 zurueck. play:Sub gab das Vorladen dann fuer
diesen Titel komplett auf, fragte erst kurz vor der eigentlichen Wiedergabe per GET
an - bei einem noch nie gespielten Song (kalte yt-dlp-Aufloesung, ~6s) war das zu
spaet fuer einen sauberen Uebergang. Empirisch bestaetigt ueber Cache-Zeitstempel-
Vergleich (Song mit erfolgreichem Crossfade war von vorher gecacht, Song mit
fehlgeschlagenem Crossfade wurde exakt zum Testzeitpunkt neu gecacht) UND ueber
Log-Timestamps (HEAD um 10:04:58, GET erst um 10:05:11 - 13s Differenz). Fix: HEAD
wird jetzt beantwortet (`app/subsonic/media.py`: `_head_from_source`,
`_head_from_cached_file`, `head_navidrome`), loest dabei ganz normal auf und stoesst
bei aktiviertem Cache sofort den Hintergrund-Prefetch an - verifiziert: HEAD allein
laedt einen komplett neuen Song innerhalb von 3 Sekunden komplett in den Cache.
Kein Bedarf an Warteschlangen-Vorhersage (play:Sub nutzt Subsonics savePlayQueue/
getPlayQueue-Mechanismus gar nicht, 0 Aufrufe in Logs) - der Fix macht das ueberfluessig,
weil play:Sub sein eigenes Lookahead-Verhalten schon mitbringt und nur bisher von uns
blockiert wurde. Deployed, getestet, Fix bestaetigt funktionsfaehig - Live-Test von
Crossfade ueber mehrere neue Songs hinweg steht noch aus (User).

## Jellyfin: Fehlende Episoden-Metadaten/Cover (27.09., separater Themenbereich)
User-Beobachtung: neue Episode (Donnerstag erschienen) hatte Sonntag immer noch kein
Cover/Metadaten. Root Cause gefunden per Jellyfin-API (`/Shows/{id}/Episodes` mit
`fields=ProviderIds,ImageTags`): **kein generisches "spaeter nochmal nachschauen"-
Problem**, sondern pro Episode unterschiedlich:
- Episoden 1-11 der betroffenen Serie: vollstaendig gematcht (TVDB+IMDb) + Bild da.
- **Episoden 12+13: TVDB kennt diese Episodennummern fuer die Serie gar nicht** (auch
  ein erzwungener Voll-Refresh `MetadataRefreshMode=FullRefresh&ImageRefreshMode=
  FullRefresh&ReplaceAll*=true` per API aendert daran nichts) - echte Datenluecke/
  Nummerierungs-Diskrepanz bei TVDB fuer genau diese Serie, kein Automatisierungs-Fix
  moeglich, muesste manuell per "Identifizieren" in Jellyfin korrigiert werden.
- Episoden 14-26: korrekt gematcht (TVDB-ID vorhanden), aber TVDB hat fuer diese noch
  keine Bilder (normal bei frisch laufenden Serien, Community braucht Zeit) - **hier
  hilft periodisches Nachpruefen tatsaechlich**.
- Der Jellyfin-Task "Check for metadata updates." ist NUR fuer TheTVDB-spezifische
  Update-Checks (`nie` gelaufen, kein Trigger) - nicht relevant fuer AniDB/allgemeine
  Anime-Metadaten, war ein Holzweg in der Diagnose.

**Eingerichtet:** Taeglicher Cron-Job auf dem Pi (`/home/anurzh33/jellyfin/scripts/
refresh-missing-metadata.sh`, `crontab -e` Eintrag `0 4 * * *`), der per Jellyfin-API
`POST /Items/{AnimeLibraryId}/Refresh?Recursive=true&MetadataRefreshMode=Default&
ImageRefreshMode=Default` anstoesst (Default-Modus = nur fehlende Daten nachholen,
kein unnoetiges Neu-Abfragen bereits vollstaendiger Eintraege - schont TVDB/AniDB-
Rate-Limits). Manuell getestet, Exit-Code 0. Anime-Library-Id:
`0c41907140d802bb58430fed7e2cd79e`. API-Key liegt im Klartext im Skript auf dem Pi
(nur lokal, kein Sicherheitsproblem, aber zur Kenntnis).

## Bewusst zurueckgestellt
Video/Filme-Aequivalent (Jellyfin + yt-dlp statt Octo) - eigenes Thema, nicht Teil
dieser Session, siehe [[feedback_scope_discipline]].

## Naechste Schritte (fuer Folge-Session)
- CarPlay-Testergebnis von Substreamer abfragen, ggf. auf play:Sub wechseln.
- Falls play:Sub gebraucht wird: Family-Sharing-Frage klaeren.
- "Unbekannter Interpret 3. Konto" Multi-User-Test (Kind-Account) steht noch aus, war
  nur in-DB simuliert, nicht mit echtem dritten Navidrome-Account verifiziert.
- Navidrome-Passwort-Aenderung nach dem Log-Leak gegenchecken.

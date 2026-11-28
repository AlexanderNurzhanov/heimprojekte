---
name: project-pi-dispatcharr-live-tv-2026-10-11
description: Dispatcharr (IPTV-Proxy vor Jellyfin) auf dem Pi installiert 11.10.2026 - modular wegen Pi-5-Redis-Problem; Einrichtung durch User offen
metadata:
  node_type: memory
  type: project
  originSessionId: 1cfc6742-9925-4efa-b734-3f86fd5a4c2c
  modified: 2026-11-14T12:12:05.068Z
---

Heimprojekt, nichts mit MIOS. Anlass: Jellyfin-M3U-Tuner mit 12.425 Kanaelen (ein M3U-Link, kein EPG) laedt ewig/haengt.

## Installation 11.10.2026
- `~/dispatcharr/docker-compose.yml`, Web-UI http://192.168.178.80:9191, Version fest 0.32.0 (Release 07.10.2026).
- MODULAR (web, celery, db=postgres:17, redis=redis:7.4-alpine) statt All-in-one: eingebautes Redis startet auf Pi 5 nicht ("jemalloc: Unsupported system page size", Kernel 16-KB-Seiten). AIO startet Redis fest per uwsgi attach-daemon, daher nicht nutzbar. Pi-Kernel NICHT auf 4K umstellen (betrifft HA etc.).
- Redis ohne Persistenz (--save "" --appendonly no). DB-Passwort zufaellig in `~/dispatcharr/.env` (600). Daten: `./data`, `./postgres`.

## Stand 11.10. abends
- User hat alten M3U-Tuner entfernt; Jellyfin-Tuner HD Homerun http://192.168.178.80:9191/hdhr, 67 Kanaele.
- Ich habe XMLTV-EPG http://192.168.178.80:9191/output/epg in Jellyfin eingetragen (Backup ~/backups/livetv.xml.bak-*), Guide-Refresh ok, 67/67 zugeordnet.
- ABER Dispatcharr liefert nur Platzhalter-EPG (Titel = Kanalname, 4h-Bloecke): keine EPG-Quelle in Dispatcharr. Anbieter-EPG laut M3U-Kopf: url-tvg="https://epg.uspeh.my/epg.xml.gz" -> User soll in Dispatcharr als EPG hinzufuegen + Kanaelen zuordnen, danach Jellyfin "Refresh Guide" starten.
- Stream-Start ueber Dispatcharr gemessen: erste Bytes 1,6 s. Jellyfin-Kanalliste-API 0,04 s. "Kanaele dauern lange" -> unklar was genau, beim User nachfragen.
- Live-TV-Startreiter: User-Einstellung landing-livetv (Werte programs/guide/channels...), UI: Einstellungen > Startseite > Standardbildschirm je Bibliothek.

## Offen (User)
- Admin anlegen, M3U-Account (Typ Standard M3U oder Xtream), nur gewuenschte Gruppen waehlen, Kanaele anlegen, ggf. EPG.
- In Jellyfin: Tuner HD Homerun mit HDHR-URL aus Dispatcharr (Channels-Seite, Buttons HDHR/M3U/EPG), XMLTV-EPG-URL als Programmfuehrer.
- Danach alten Jellyfin-M3U-Tuner (m3u.uspeh.my) entfernen, erst nach User-Freigabe.

## Ausfall 14.11.2026: "Schwerwiegender Player-Fehler" = Anbieter-Abo abgelaufen
- Bei TV-Ausfall ZUERST pruefen: `docker compose logs celery | grep "Content length"`. Abo abgelaufen -> M3U nur 155 Bytes mit einem Eintrag "продлите вашу подписку" (seit 10.11.2026). Dispatcharr-Web meldet dann "No streams assigned to channel" (503), Jellyfin "Could not find file ...ts" + FFmpeg exit 8.
- Folge: alle 1237 Streams stale, Tabelle dispatcharr_channels_channelstream leer (0 Zuordnungen bei 108 Kanaelen), schon im aeltesten Backup vom 12.11. leer. Dispatcharr-Backups (data/backups, taeglich 03:00) rotieren nach 3 Tagen, helfen hier also nicht.
- Nach Abo-Verlaengerung: M3U-Refresh, dann Kanaele per Django-Shell wieder mit Streams verknuepfen (Name/tvg_id), Kanalnummern nicht aendern (Jellyfin-ID hdhr_<Nr> + Tag "ru"). 
- Behoben 14.11. mittags: User hatte verlaengert (gleicher Token), Dispatcharr laedt aber nur alle 24 h (09:57). Manuell: `refresh_single_m3u_account.delay(2)` -> 1237 Streams NEU angelegt (neue Hashes, alte bleiben stale), danach ChannelStream per bulk_create ueber exakten Namensvergleich Kanal = Stream (108/108 eindeutig, nur is_stale=False). Jellyfin brauchte keine Aenderung (Kanal-UUIDs gleich). Anbieter-Domain jetzt usp11.com (EPG-Kopf), EPG-Quelle id 1 am 14.11. von https://epg.uspeh.my/epg.xml.gz auf https://epg.usp11.com/epg.xml.gz umgestellt (queryset.update + refresh_epg_data.delay(1, force=True)), 74.731 Sendungen, 108/108 Kanaele weiter zugeordnet. Alte Adresse lieferte am 14.11. noch dieselbe Datei.

## Session 12.10.2026: EPG + Kanalsperre pro Nutzer (alles funktioniert, User bestaetigt)
- EPG uspeh (Quelle "AniFlix", id 1) war geladen, aber 0 Kanaele zugeordnet -> 0 Sendungen. Zuordnung per Django-Shell (`docker compose exec -T web python /app/manage.py shell`, Channel.epg_data = EPGData per tvg_id/Name, Первый канал HD -> "Первый канал"), danach `refresh_epg_data.delay(1, force=True)` -> "Parsing programs for 107 MAPPED channels", ~77k Sendungen. Quelle hat KEINE Sendungsbilder (daher "Gerade laeuft" ohne Bilder, User: so lassen).
- Jellyfin cached XMLTV in /cache/xmltv/ (Host ~/jellyfin/cache/xmltv) und laedt beim Guide-Refresh NICHT neu -> nach EPG-Aenderung Cache-Dateien wegschieben, dann Refresh Guide.
- Jellyfin-Setup: 2 HDHR-Tuner /hdhr/TV (russisch, Nr. 1-67 ohne 47) + /hdhr/DE (47, 70-110), XMLTV /output/epg/TV + /DE. Kanal-ID in Jellyfin = hdhr_<Nummer> -> Umnummerieren erzeugt neuen Kanal ohne Tag. Nr. 12 war doppelt (User sortiert um).
- Nutzer: Alex, Anton (Tailscale, EnableLiveTvAccess=false), Natalia (Mama), Viv (Frau, deutsch). Viv BlockedTags=["ru"]; Tag "ru" per API an alle TV-Kanaele gesetzt (GET /Items/{id}?userId=, Tags ergaenzen, POST /Items/{id}) -> Viv sieht 41/107, auch in Gerade-laeuft; ueberlebt Guide-Refresh. Neue/umnummerierte Kanaele muessen nachgetaggt werden (Idee: Wartungsskript).
- Jellyfin 12: API-Key NUR per Header `Authorization: MediaBrowser Token="..."` (X-Emby-Token -> 401).
- Admin-API-Key "Claude" darf behalten werden (User 12.10.): liegt auf Pi in ~/.config/jellyfin-wartung/claude_api_key (600). NIE im Memory speichern.
- Tailscale: Pi 100.113.200.2, Default-Route eth0 (.80, Metrik 100) vor wlan0 (.64). Keine ACLs, User will keine (Familie nutzt nur Jellyfin).

## Kindersperre Emilya 17.11.2026
- Nutzer Emilya (Kind, dbb39e38...) BlockedTags=["nicht-kind"]; Tag "nicht-kind" an 99 von 107 Kanaelen. Frei: 70 RTL HD, 71 RTL 2 HD, 76 Super RTL, 77 ProSieben HD, 93 KIKA, 95 Disney, 96 TOGGO plus, 97 Nicktoons. 98 Nick/Comedy Central+1 bewusst gesperrt (abends Comedy Central). Keine russischen Sender fuer sie (User). MTV/VIVA (deutsch) nicht im Abo.
- Bewusst Sperr-Tag statt AllowedTags (Freigabeliste wuerde vermutlich auch Bibliothek ohne Tag ausblenden, nicht getestet).
- Neue/umnummerierte Kanaele brauchen BEIDE Tags nachgetragen (ru bzw. nicht-kind), sonst sieht Emilya sie.
- Backup Ursprungszustand: Pi ~/backups/emilya-kindersperre-20261117-120952.json. Emilya hat BEWUSST keine Bibliotheksordner (User 17.11.: Anime nur russisch, Serien fuer Viv) - nicht als Fehler melden.

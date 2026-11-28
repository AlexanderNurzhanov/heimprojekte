---
name: project-pi-jellyfin-wartung-2026-10-09
description: "Jellyfin/YummyKodik 09.10.2026: Duplikate, Intro-Fix (Plugin), taegliches Wartungsskript fuer IDs/Folgenbilder, offen Staffel-Gruppierung"
metadata:
  node_type: memory
  type: project
  originSessionId: c81600fa-76eb-43d6-95e7-d20ef129489c
  modified: 2026-10-09T18:02:28.037Z
---

Heimprojekt, nichts mit MIOS. Vorgaenger: [[project-pi-jellyfin-startzeit-2026-09-29]].

## Erledigt 09.10.2026
- **Duplikate**: 4 echte (gleiche Yummy-animeId, Titelwechsel in API, alte Plugin-Version). Alte Ordner nach `~/jellyfin_dupe_backups/20261009/` verschoben, kein Sehfortschritt betroffen. Aktuelles Plugin legt bei Titelwechsel KEINEN neuen Ordner an (ResolveSeriesRoot findet per [shikimori-ID]-Tag).
- **Plugin-Branch `intro-meta-dupes`** (Basis cvh-default, Commit c617be8, gepusht; seit 11.10. abgeloest durch stable-season-numbers): Intro/Abspann getrennt suchen (`FindPreferredEntryWithCompleteSkipsAcrossProviders`), Skip-Quelle = tatsaechlich gespielter Provider (`YummySegmentProviderOrder`, Serienwahl sonst CVH), `SkipTimingSelectionVersion` 2, `FilterExistingSegments` ersetzt durch `KeepExistingWhenEmpty` (Jellyfin erwartet vollen Segmentsatz, sonst loescht es), taegliche Segment-Nachpruefung im Warmup (10 Min nach Start, dann 24 h). Deployed, DLL sha256 709597bb..., Backup `~/jellyfin_plugin_backups/YummyKodik_2.2.5.0-cvh-default-vor-intro-fix-20261009-191239.tar.gz`. Intros 1376 -> 1445+ (lief noch).
- **Wartungsskript** `~/.config/jellyfin-wartung/jellyfin_wartung.py` (Cron 05:30, Log `~/.local/state/jellyfin-wartung/wartung.log`, `--dry-run`): schreibt MyAnimeList(=Shikimori-ID)/AniDB/AniList und TVDB/TMDB (nur bei exakt passender Staffel + 1:1-Folgennummern) per AniBridge-Mapping in tvshow.nfo; laedt Folgenbilder gezielt nach (7-Tage-Sperre ohne Fortschritt; wirkte bis 11.10. NICHT, weil TVDB/TMDB als Episoden-Bildquelle aus war, siehe [[project-pi-jellyfin-folgenbilder-staffeln-2026-10-11]]); erkennt/verschiebt Duplikate. NFO-Backup `~/jellyfin_nfo_backups/20261009/`. API-Key "pi-wartung" in `~/.config/jellyfin-wartung/apikey` (600), Jellyfin 12 nimmt Key nur per `Authorization: MediaBrowser Token="..."`, Helfer `jf.sh`.
- Alter Cron `refresh-missing-metadata.sh` (04:00) auskommentiert (wirkungslos). Crontab-Backup `~/crontab-backup-20261009.txt`. Alter API-Key "Claude" (13.09.) existiert noch.

## Fakten
- Trickplay fuer .strm unmoeglich (Jellyfin ueberspringt, Task 0 s).
- Jellyfin loescht Segmente bei geaenderter .strm-mtime ("File changed, pruning"); Plugin schreibt Re:Zero 31240 bei jedem Refresh neu (~25/Lauf).
- DB-Kopie im Betrieb: db + wal nacheinander kopieren = inkonsistent, fuehrte zu falschem Alarm.

## Offen
- Staffel-Gruppierung -> seit 11.10. umgesetzt im Branch franchise-layout, siehe [[project-pi-jellyfin-franchise-layout-2026-10-11]]. Alte Notiz: (User-Wunsch: ein Titel, Staffeln + Filme chronologisch): machbar ueber AniBridge tvdb_show-ID als Franchise-Schluessel, aber Plugin-Umbau (Ordnerlayout, Migration, Sehfortschritt). Eigenes Projekt nach Urlaub (nach MiOS). Filme via Specials (Season 0 + "Specials innerhalb Staffeln anzeigen") oder eigene benannte Staffel, chronologisch nach Shikimori-Datum. Erst an einem Franchise testen (Klinge/Slime). User 09.10.: Fortschrittsverlust beim Umzug aktuell KEIN Problem (Migration optional, Aufwand sinkt).
- Ergebnis des ersten Wartungslaufs pruefen (Log), Intro-Abdeckung nach erster Nachpruefung messen (DB nur konsistent kopieren!).
- Falls Nachpruefung beim Schauen stoert: auf feste Nachtzeit legen.
- Filme-Idee: [[project-pi-jellyfin-filme-idee]].

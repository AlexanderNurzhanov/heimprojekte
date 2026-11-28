---
name: project-pi-jellyfin-folgenbilder-staffeln-2026-10-11
description: "Jellyfin/YummyKodik 11.10.2026: Folgenbilder-Ursache (TVDB/TMDB fuer Episoden aus), doppelte Staffeln (springende Staffelnummer) per Plugin-Fix behoben, laufender Branch stable-season-numbers"
metadata:
  node_type: memory
  type: project
  originSessionId: 1cfc6742-9925-4efa-b734-3f86fd5a4c2c
  modified: 2026-10-11T11:09:59.159Z
---

Heimprojekt, nichts mit MIOS. Vorgaenger: [[project-pi-jellyfin-wartung-2026-10-09]].

## Folgenbilder
- Ursache: Anime-Bibliothek hatte fuer Episode nur ImageFetchers "Embedded Image Extractor"+"Screen Grabber" (wirkungslos bei .strm). Alle alten Folgenbilder stammten aus EINEM Lauf am 13.09. Die IDs, die das Wartungsskript seit 09.10. eintraegt, brachten deshalb nie Bilder (mein Fehler 09.10., nie gepruefte Annahme).
- Fix: TheMovieDb+TheTVDB als Episode-ImageFetcher aktiviert (Backup `~/backups/anime-options.xml.bak-20261011-122029-vor-folgenbilder`). Nachladen braucht `ImageRefreshMode=FullRefresh` + `ReplaceAllImages=false` (Default-Modus fragt Online-Anbieter nicht).
- Ergebnis: 1053 -> 167 Folgen ohne Bild. Rest = Staffel-Teil-2 mit Folgen-Offset (Slime S2 T2, Mushoku T2, Gate T2), Re:Zero 31240, Buecherwurm, Filme/OVAs. Moeglicher Folgeschritt: Offset-Bilder via AniBridge-Episodenmapping.
- Falsche IDs entfernt (Protokoll `~/backups/entfernte-provider-ids-20261011.json`): Tmdb bei Re:Zero 39587/61316, Apothekerin 58514, Slime 39551; Tvdb+Tmdb bei Slime 41487 (hatte Bilder von Teil 1, geloescht). Stichproben-Hashvergleich: uebrige alte Bilder = aktuelles TVDB/TMDB-Bild der richtigen Folge.
- Wartungsskript: prueft jetzt ALLE Folgen (45-Tage-Grenze raus), meldet doppelte Staffeln (`WARNUNG doppelte Staffel`). Folgen <14 Tage (max(PremiereDate, DateCreated)) ohne Bild werden taeglich erneut versucht (User-Wunsch: je schneller desto besser), aeltere weiter mit 7-Tage-Sperre. Backups `jellyfin_wartung.py.bak-20261011` und `.bak-20261011b`. Ueber ssh immer `python3 -X utf8` (sonst kaputte Pfade).

## Doppelte Staffeln (z.B. Dororo S1+S3 im "Als Naechstes")
- Ursache belegt: Staffelnummer = Shikimori-Prequel-Kette (nur TV). Schlaegt Shikimori fehl (Drosselung bei 100+ Titeln), Fallback Yummy-viewing_order-Index+1 (zaehlt Filme/OVAs: Buecherwurm 6 statt 4, Slime-ONA 11 statt 1). Alter Ordner wurde nie aufgeraeumt. 9 Serien betroffen, alte Staffeln nach `~/jellyfin_dupe_backups/20261011-staffeln/` (richtige Nummer per Shikimori-Logik nachgerechnet, NICHT "niedrigste": 59192 = S5).
- Zweiter Bug beim Test gefunden: ResolveSeriesRoot verwarf Tag-Treffer per OrdinalIgnoreCase -> neuer Ordner nur mit anderer Gross-/Kleinschreibung, Jellyfin-ID-Kollision (ID aus kleingeschriebenem Pfad). 2 Ordner nach `~/jellyfin_dupe_backups/20261011-schreibweise/`, kein Fortschritt betroffen.
- Plugin-Branch **`stable-season-numbers`** (Basis intro-meta-dupes, Commit a632ab4, am 11.10. gepusht) = laufender Stand, DLL sha256 11e978df.... Backup davor `~/jellyfin_plugin_backups/YummyKodik_2.2.5.0-intro-meta-dupes-vor-stable-season-20261011-124722.tar.gz`. Inhalt: Shikimori-Retry (429/5xx), bei Ausfall bestehende Staffel aus Refresh-State behalten, Fehler loggen, Ordinal-Vergleich.
- Verifiziert mit gesperrtem shikimori.io im Container (`/etc/hosts`, danach zurueckgesetzt): 9x "keeping existing season", 0 Doppelstaffeln, 0 Schreibweisen-Doppel.

**How to apply:** Fuer weitere Plugin-Arbeit Branch stable-season-numbers klonen (laufender Stand).

## Fehlende/kommende Folgen (11.10.2026, User-Wunsch)
- Platzhalter kommen vom TVDB-"Missing Episode Fetcher" (Series-Fetcher der Anime-Bibliothek), nicht vom Plugin. Doppelte Platzhalter, weil mehrere Einzel-Ordner dieselbe TVDB-ID tragen -> verschwindet erst mit Franchise-Layout.
- TVDB-Plugin IncludeMissingSpecials=false (Backup ~/backups/Jellyfin.Plugin.Tvdb.xml.bak-20261011-152030); 50 japanische Apothekerin-Kurzclips etc. sonst in Staffel 0.
- Wartungsskript name_virtual_episodes(): "Episode N · ab Fr 06.11." / "Termin offen" / "Episode N", Name gesperrt (LockedFields Name, uebersteht FullRefresh - getestet), virtuelle S0 werden geloescht. Backup jellyfin_wartung.py.bak-20261011c.
- Doppelte Platzhalter (mehrere Ordner mit gleicher TVDB-ID) werden entdoppelt: pro (TVDB-Gruppe, Staffel, Folge) bleibt der aus dem Ordner, der die Staffel real enthaelt. Stuendlicher Cron `15 * * * * ... --nur-platzhalter` (nur Benennen/Entdoppeln). Backup .bak-20261011d. Erstlauf: 93 entfernt.
- Datum = TVDB-Ausstrahlung (Japan); russische Synchro kann spaeter kommen.
- "Als Naechstes" zeigt neue Folgen; Sprung von Staffel 2 nach 3 erst mit Franchise-Layout (heute getrennte Serien).

## Vorfall verwaiste Sehstaende (11.10.2026)
- Jellyfin speichert UserData pro Folge unter CustomDataKey, abhaengig von Serien-Provider-IDs (Item-ID + "<tvdb><SSS><EEE>"). Neue TVDB-ID (Wartungsskript) -> neuer Schluessel, alter Eintrag bleibt -> gesehene Folgen bleiben in "Weiterschauen".
- 115 verwaiste Zeilen (114 Folgen, 22 Serien) bei GESTOPPTEM Jellyfin geloescht, User-Freigabe ("ja, Datenbank aufraeumen"; Auto-Mode blockte vorher ohne Freigabe). Kein Sehstand verloren (aktueller Stand jeweils neuer). DB-Backup ~/backups/jellyfin-db-20261011-*/.
- Wartungsskript report_orphaned_user_data(): nur LESEND, Log-WARNUNG bei verwaisten Sehstaenden (Backup .bak-20261011e). Aufraeumen nur mit Stopp+Backup+Freigabe.
- Nach Franchise-Umbau: neue Items -> alte UserData per Cascade weg; Risiko nur, wenn eine Serie IDs bekommt, nachdem schon geschaut wurde.


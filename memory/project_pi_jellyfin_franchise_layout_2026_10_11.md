---
name: project-pi-jellyfin-franchise-layout-2026-10-11
description: "Jellyfin/YummyKodik Plugin-Gesamtstand: Franchise-Layout LIVE, Auto-Loeschen-Fix, Ankuendigungen, Demon-Slayer-Namen, Repo-Struktur (live/main/archiv-Tags) - neueste Abschnitte unten"
metadata:
  node_type: memory
  type: project
  originSessionId: 1cfc6742-9925-4efa-b734-3f86fd5a4c2c
  modified: 2026-10-11T12:22:54.015Z
---

Heimprojekt, nichts mit MIOS. Vorgaenger: [[project-pi-jellyfin-folgenbilder-staffeln-2026-10-11]].

## Entscheidungen des Users (11.10.2026)
- Staffelzaehlung "wie bei Yummy/Shikimori" (eine Staffel pro TV-Teil, Buecherwurm S1-S4), NICHT TMDB/TVDB-Zaehlung. Bilder fuer Abweichler spaeter per Extra-Zuordnung.
- Voll automatisch fuer neue Titel, kein Handbetrieb.

## Stand Plugin-Branch `franchise-layout` (Basis stable-season-numbers, Commits 7b7c1dc + 52864f9, gepusht, NICHT live)
- Ordner-Tag = Shikimori-ID des ersten TV-Teils der Prequel-Kette; Kette laeuft durch Specials, wenn kein TV-Vorgaenger verlinkt (Mushoku S2 -> tv_special).
- Zweite Staffelhaelften: Versatz (S02E13...), Stream-ep bleibt 1..n. Liefert Anbieter mehr Folgen als Shikimori -> durchgehende Nummerierung, kein Versatz (Yummy Mushoku 2 Teil 2 = 24 Folgen).
- Filme/OVAs mit TV-Vorgaenger -> Season 00, Nummern chronologisch ueber Shikimori-Franchise-Liste (animes(franchise:...)), NFO airsafter_season + Filmtitel. Reine Film-Ketten bleiben eigenstaendig.
- Zustandsschluessel "Season 02|cleanKey", Ordnername davon abgeleitet; Aufraeumen nur im eigenen Bereich (offset, offset+count]; Stale-Cleanup fuer geteilte Ordner; Parser >2-stellig.
- Kollisionsschutz: Folgenbereich wird im Ordner-Lock reserviert, bei Ueberschneidung eigener Ordner ([shikimori-ID] bzw. [yaniid-ID]).
- Shikimori-Bremse 750 ms/Anfrage, 5 Versuche. Layout-Cache `.yummykodik.layout-cache.json` im Ausgabe-Root ersetzt "bestehende Staffel behalten".
- Alt-Migrationen in SeasonDirectoryMaintenance abgeschaltet (Season 0 haette alle Staffeln verschoben!).
- Poster/tvshow.nfo: erster Teil gewinnt, Marker `.yummykodik.series-owner`.

## Test 11.10. (OutputRootPath testweise /media/anime-test, danach zurueck)
4 Laeufe, letzter: 109/109 Titel, 108 -> 72 Ordner, 20 Franchises, 0 Kollisionen, 0 doppelte Folgen. Pruefskript-Logik: Kollisionen ueber managedFiles mehrerer State-Eintraege.
- Re:Zero: Yummy verknuepft Director's Cut UND S1 mit Shikimori 31240 -> wer zuerst kommt, belegt Season 01; S1 landete in [yaniid-1248]. Vorschlag an User: Director's Cut aus Yummy-Liste nehmen.
- Mushoku S2 Teil 1 (13 Folgen) im eigenen Ordner, da in Yummys "Teil 2" (24 Folgen) enthalten.
- Live laeuft wieder stable-season-numbers (DLL 11e978df), OutputRootPath /media/anime. Jellyfin-Bibliothek "Anime-Test" (/media/anime-test) existiert zum Anschauen -> nach Livegang wieder entfernen.

## User-Feedback Test 11.10.
- Demon Slayer zeigt Staffel 1,2,3,5: Luecke = Schmiededorf-TV (Yummy istrebitel-demonov-3, Shikimori 51019) steht NICHT auf Users Yummy-Liste; "Staffel 5" weil Shikimori Mugen-Train-TV-Arc als eigenen Eintrag fuehrt (offiziell Teil von S2). User informiert, bleibt vorerst so.
- Film "Собрание высших лун и деревня кузнецов": Yummy verlinkt Shikimori 54591, existiert bei Shikimori nicht mehr (404) -> nicht zuordenbar, hat auch live 0 Folgen.
- Alle Staffeln hatten dasselbe Poster -> Season XX/poster.jpg je Teil (getestet, 91 Staffelposter).
- User: Specials von Re:Zero/Overlord nicht zugeordnet -> Specials ohne TV-Prequel werden ueber Shikimori-Feld `franchise` der fruehesten TV-Staffel zugeordnet, airsafter = Zahl TV-Staffeln vor Erscheinungsdatum. Specials in Zehnerbloecken (Yummy liefert oft 2 Teile fuer 1 Shikimori-Folge). Commit 7a7ece2.
- User: "Titel loeschen, wenn 404" -> Shikimori kennt ID nicht + kein abspielbarer Yummy-Player -> kein Ordner; leerer Ordner (nur Karte) wird entfernt. Titel MIT Folgen bleiben trotz 404 (neue Titel!).
- Testlauf 6: 109/109, 63 Ordner, 0 Kollisionen, alle 15 Specials mit airsafter. Test-Zyklus-Skript /tmp/cycle_test.sh (schaltet um, laeuft, prueft, stellt Live per trap wieder her).
- Testbibliothek ohne Folgenbilder = Punkt 9.

## LIVE seit 11.10.2026 ~18:06 (Umzug Punkt 8 + 9)
- Live-DLL 3e0a6a1c (Commit 997cabc franchise-layout). Rollback: ~/jellyfin_plugin_backups/*stable-season-vor-franchise-test*.tar.gz (11e978df) + ~/backups/anime-vor-franchise-umzug-20261011-180426.tar.gz.
- Punkt 9 getestet in Anime-Test: Specials lockdata (verhindert falsches TVDB-Bild, getestet), S00Exx-thumb.jpg = Yummy-Poster; shikimoriId im State; Wartungsskript franchise_provider_ids(): Tvdb/Tmdb nur wenn ALLE Staffeln gleiche Serie+Staffel+Versatz laut AniBridge (Backup .bak-20261012a). Ergebnis Test: 90% Folgen mit Bild. TVDB/TMDB zaehlen Demon Slayer auch 5 Staffeln (Mugen-TV = S2).
- Umzugsskript ~/.config/jellyfin-wartung/franchise_umzug.py (export/altordner/import), Sehstand-Sicherung ~/backups/franchise-umzug-sehstand.json (97+7 Eintraege, Zuordnung ueber Stream-Key yummy:animeId:ep / kodik:id:ep).
- 2 Plugin-Durchlaeufe noetig (Overlord S2 kollidierte erst mit Alt-State-Eintrag). 49 Altordner -> ~/jellyfin_dupe_backups/franchise-umzug-altordner/, Re:Zero alter Season 08 (DC) -> .../reste/. 109 -> 64 Serien.
- Separate Ordner bleiben: Re:Zero Director's Cut [yaniid-1249], Mushoku S2 Teil 1 (in Yummys "Teil 2" enthalten).
- Gesehen-Hierarchie (Titel/Staffel/Specials) mit Testbenutzer bestaetigt: Jellyfin macht es nativ richtig, sobald ein Ordner pro Titel.
- Nach Umzug: Sehstand 97+7 per API zurueckgespielt (0 fehlend). Jellyfin haengt Sehstand geloeschter Items per Schluessel (RetentionDate) selbst wieder an -> holte auch alte reine Anspiel-Eintraege zurueck (15 zurueckgesetzt). MarkPlayed per API laesst Position stehen -> "Weiterschauen" zeigte gesehene Folge; Position auf 0 gesetzt. Import kuenftig: played + PlaybackPositionTicks 0.
- Jellyfin-Episodenschluessel = Item-ID + JEDE Serien-Provider-ID (TVDB, IMDb "tt...", TMDB) bzw. Serien-ID + SSSEEE. Waisen-Pruefung korrigiert (Backup .bak-20261012b), danach 0 Waisen.
- Bilanz live: 64 Serien, 1617/1672 Folgen mit Bild (97%). Ohne: Re:Zero DC, Buecherwurm, Slime-ONA.
- User-Wunsch: "Als Naechstes" nur echter Stand, keine Specials nach Staffelende. Server-Einstellung DisplaySpecialsWithinSeasons=false gesetzt (Backup ~/backups/system.xml.bak-*): Specials nicht mehr in Next Up, aber auch nicht mehr zwischen den Staffeln einsortiert (nur in "Specials", Reihenfolge = unsere chronologische Nummerierung). airsafter in NFOs bleibt (schadet nicht). Testbibliothek Anime-Test + ~/media/anime-test am 11.10. entfernt (User-OK); danach 1.528 Anime-Folgen in Jellyfin. Altordner-Backups spaeter loeschen.

## (alt) Naechste Session: mit Punkt 8 + 9 starten
- Testbibliothek "Anime-Test" bleibt vorerst (User). Demon-Slayer-Teststand aus "Weiterschauen" entfernt.
- Beim Umzug beachten: Sehstand geht verloren (neue Items), User einverstanden. Wartungsskript-IDs fuer Franchise-Ordner direkt nach Umzug setzen, BEVOR geschaut wird (sonst verwaiste Sehstaende, siehe [[project-pi-jellyfin-folgenbilder-staffeln-2026-10-11]]).
- Plugin-Stand: Branch franchise-layout bis 7a7ece2 (gepusht), Clone lag im Scratchpad -> neu klonen.

## Offen
- 9: Wartungsskript IDs fuer Mehr-Staffel-Ordner (alle Teile gleiche TVDB-Serie, Staffel gleich, Folgen-Mapping == Versatz). VORHER klaeren: Specials (S00) wuerden mit Serien-Tvdb falsche Bilder per Nummer bekommen -> AniBridge s0-Mapping pruefen oder Specials sperren (lockdata empirisch testen). Evtl. shikimoriId in State-Eintrag speichern (Plugin), damit Skript Zuordnung kennt.
- 8: Umzug live: neues Plugin auf /media/anime -> Wurzel-Ordner werden wiederverwendet (Tag-Suche), Folgeteile-Altordner danach ins Backup (nur Ordner ohne aktuellen State-Eintrag). Fortschrittsverlust laut User ok.
- Danach Testbibliothek + ~/media/anime-test entfernen.

## Nachtrag 11.10. abends: doppelte "Aehnliche Titel"
- Ursache teils Testbibliothek (entfernt), teils 3 gleichnamige Serien: Overlord-Ausweichordner [35073] aus Umzugs-Durchgang 1 (Rest, 0 Sehstand -> Backup franchise-umzug-altordner), Re:Zero DC [yaniid-1249] und Mushoku 2 Teil 1 [51179] (gewollt separat) -> Name per API gesetzt+gesperrt ("...: Режиссерская версия", "... 2"), tvshow.nfo-Titel ebenfalls (Backup .bak-20261011).
- Plugin Commit de9996b: Ausweichordner bekommen eigenen Yummy-Titel. GEBAUT, NOCH NICHT DEPLOYT (Wiedergabe lief) -> beim naechsten Neustart deployen (Live laeuft 3e0a6a1c).
- Wartungsskript report_titles_in_several_folders(): WARNUNG wenn cleanKey in mehreren Ordnern (Backup .bak-20261012c).

## Nachtrag 11.10. spaet: Jahr im Namen + Platzhalter-Staffeln
- User-Wunsch: Jahr bei Staffeln/Filmen. Wartungsskript name_seasons_and_specials(): "Staffel N (YYYY)", Specials "Titel (YYYY)" / "Titel (YYYY) · Teil k", Name gesperrt. Jahr von Shikimori REST (aired_on, Cache ~/.cache/jellyfin-wartung/shikimori-jahre.json), NICHT aus Folgendaten (AniDB-Daten teils falsch, z. B. 1981). 106 Namen gesetzt.
- TVDB-PLUGIN-BUG: Platzhalter-Staffeln (Missing Episode Fetcher) stehen in DB mit IsVirtualItem=0 -> werden nach Umzug nicht weggeraeumt UND beim Loeschen sofort neu angelegt (OnLibraryManagerItemRemoved "real season deleted"). Gleicher PresentationUniqueKey wie echte Staffel -> User sah leere "Overlord III" statt "Staffel 3 (2018)". Loesung: Missing Episode Fetcher der Anime-Bibliothek kurz aus, Platzhalter loeschen, wieder an (in remove_virtual_duplicate_seasons(), Backup .bak-20261012e). Kein Neustart noetig, Neustart half nicht.
- Ausweichordner (Tag != Layout-Wurzel) bekommen keine Tvdb/Tmdb (is_fallback_folder); Mushoku 2 [51179] zusaetzlich Imdb+TvdbSlug entfernt (Jellyfin legt Serien gleicher Provider-ID zusammen).
- Plugin de9996b live (DLL cf1349db, Backup davor *franchise-3e0a6a1c-*). User hat Schmiededorf-TV + 2 Infinity-Castle-Filme auf Yummy-Liste gesetzt -> automatisch S4 bzw. Specials.
- Debug-logging.json entfernt (wirkt ab naechstem Neustart).

## (ERLEDIGT 12.10. per Namen, siehe unten) Demon Slayer offiziell 4 Staffeln - alter Umbau-Plan verworfen
- Ist: 5 Staffeln (Shikimori/TVDB-Aired/TMDB fuehren Mugen-Train-TV-Arc [49926, 7 Folgen] separat). Soll (Crunchyroll/Netflix): S2 = Mugen Train + Rotlichtviertel [47778] (18 Folgen), S3 Schmiededorf [51019], S4 Hashira [55701].
- Plan (User informiert, noch nicht freigegeben): Handzuordnung im Plugin (z. B. `.yummykodik.layout-overrides.json` im Ausgabe-Root: 47778 -> Season 2 Offset 7, 51019 -> Season 3, 55701 -> Season 4, Specials airsafter anpassen, Infinity Castle nach S4). Plugin muss beim Schreiben alte Staffel-Eintraege desselben cleanKey (anderer Season-Key) samt verwalteter Dateien entfernen, sonst Doppel.
- Bilder: TVDB DVD-Order hat S1 26, S2 18 (Mugen+Rotlicht), S3 11 Schmiededorf, Hashira "unassigned" -> Serie DisplayOrder "dvd", NUR Tvdb (Tmdb weglassen, TMDB-Zaehlung waere falsch). Folge: S4 Hashira ohne Folgenbilder. Wartungsskript franchise_provider_ids fuer Override-Titel anpassen.
- Sehstand vor Umnummerierung mit franchise_umzug.py export/import uebertragen (beide Konten). Aufwand ~1 h inkl. Test.


## 12.10.2026: Auto-Loeschen war seit Franchise-Layout kaputt -> gefixt
- StaleReleaseCleanupService.HasCanonicalUniqueSeasons verlangte Key "Season NN" -> alle Franchise-Ordner ("Season NN|cleanKey") still uebersprungen. Fix Commit 1896bbe auf Branch fix-stale-cleanup-franchise (Basis de9996b), NUR LOKAL committet im Scratchpad, NICHT gepusht (User fragen). Live-DLL e7579197 (Backup davor ~/jellyfin_plugin_backups/YummyKodik-franchise-cf1349db-vor-cleanupfix-20261012-1310.dll, Bibliothek ~/backups/anime-vor-cleanup-fix-20261012-1310.tar.gz).
- Zweite Bremse: meine tvshow.nfo.bak-20261011 im Ordner -> Sicherheitspruefung loescht nicht (fremde Datei). NIE Backups in Bibliotheksordnern ablegen! Verschoben nach ~/backups/nfo-bak-aus-bibliothek-20261012.
- Praxistest: Mushoku "2" Teil 1 [51179] + Re:Zero DC [yaniid-1249] von User aus Yummy-Liste genommen -> deleted_series=2, Jellyfin entfernt Items/Bilder/Metadaten selbst. Sehstand bleibt (UserData ItemId ...0001 + RetentionDate). Jellyfin-Task CleanupUserDataTask (loescht nach 90 Tagen) hat KEINEN Trigger -> 58 verwaiste Eintraege seit 06.07. Vorschlag an User offen. Trakt-Plugin installiert (Datenschutz-Frage an User offen).
- Helfer auf Pi: ~/.config/jellyfin-wartung/jf_task.py "<Taskname>" startet Jellyfin-Task und wartet (nutzt claude_api_key).
- Ankuendigungen (Unendliche Festung 2/3, Shikimori 62546/62547) erzeugen KEINE strm (nur poster/tvshow.nfo) -> User-Problem "schlaegt Abspielen vor" noch ungeklaert, beim User nachfragen wo genau.

## 12.10.2026 (spaeter): Ankuendigungen sichtbar + Trakt weg + Sehstand-Purge
- Branch fix-stale-cleanup-franchise gepusht (1896bbe, User-OK). Danach Commit e0ace19 (Ankuendigungen) NUR lokal, Push beim User erfragt. Live-DLL 46bc3f97 (Backup davor ~/jellyfin_plugin_backups/YummyKodik-cleanupfix-e7579197-vor-anons-20261012.dll).
- AnnouncementSeasonWriter.cs: Eintrag mit anime_status.alias=announcement + 0 Folgen + Staffel>0 -> Season NN/season.nfo (Kommentar-Marker "yummykodik:announcement", Titel "Staffel N · Анонс") + eigenes Yummy-Poster. Nicht wenn Ordner schon .strm hat (geteilte Staffel). Marker-nfo wird geloescht, sobald .strm da. Cleanup: Staffelordner ohne .strm nur loeschbar wenn nur Marker-nfo + Artwork. Angekuendigte FILME (Season 00) bleiben unsichtbar (Jellyfin zeigt Specials nur mit Datei).
- Live: Монстр S2, Лунное путешествие S3, Старик из деревни S3 als "· Анонс". TVDB-Fetcher legt dort teils virtuelle "TBA"-Folgen an (nicht abspielbar, nicht in NextUp) - ok.
- Wartungsskript: is_announcement_season() -> Name "Staffel N · Анонс (YYYY)" wenn Shikimori-Jahr bekannt (Backup .bak-20261012g); purge_detached_user_data(): UserData am Platzhalter-Item ...0001 mit RetentionDate > 7 Tage loeschen (User will 5-10 Tage statt 90, Backup .bak-20261012f). Erster Lauf: 13 geloescht.
- Trakt-Plugin deinstalliert (API DELETE /Plugins/{id}/{version}) + Trakt.xml geloescht; es war kein Konto verknuepft.
- Monster 2 (Shikimori 62567) wird korrekt als Staffel 2 im Ordner von Monster (56690) gefuehrt.

## 12.10.2026: Demon Slayer 4 Staffeln ERLEDIGT (nur Namen) + Branch-Lage
- Statt Plugin-Umbau (alter Plan oben, verworfen): feste Namen per ~/.config/jellyfin-wartung/staffel-namen.json (Tag -> {Staffelnr: Name}), season_name_overrides() im Wartungsskript hat Vorrang (Backup .bak-20261012h). Demon Slayer [shikimori-38000]: 2 "Staffel 2 · Teil 1 (2021)", 3 "Staffel 2 · Teil 2 (2021)", 4 "Staffel 3 (2023)", 5 "Staffel 4 (2024)". Sehstand/Bilder unberuehrt. Zweiter Lauf stabil.
- Repo yummi: main = Upstream-Spiegel (32 eigene Commits) -> NICHT mergen. Unsere Kette linear: v2.2.5.0-restored > cache-on-2.2.5.0 > cvh-default > intro-meta-dupes > stable-season-numbers > franchise-layout > fix-stale-cleanup-franchise (e0ace19, gepusht, = live). kodik-link-resolution-cache ausserhalb (Experiment 29.09.). Vorschlag an User: Branch "live" + Tags, alte Ketten-Branches loeschen (Freigabe offen).

## 12.10.2026: Repo aufgeraeumt (User-OK)
- yummi hat jetzt nur noch: live (= e0ace19, Live-Stand), main (Upstream-Spiegel, NIE mergen), kodik-link-resolution-cache (Upstream-basiertes Experiment, bleibt).
- Alte Ketten-Branches geloescht, je Tag archiv/<branchname> (v2.2.5.0-restored, cache-on-2.2.5.0, cvh-default, intro-meta-dupes, stable-season-numbers, franchise-layout, fix-stale-cleanup-franchise). Tag live-2026-10-12 auf e0ace19.
- Beweis vor dem Loeschen: kein Commit fehlt in live; frischer Build aus live ist reproduzierbar und unterscheidet sich von Live-DLL 46bc3f97 nur in 72 Bytes Kennungsfeldern (MVID, Debug-Verzeichnis, Zeitstempel) -> Code identisch.
- Arbeitsweise kuenftig: Feature-Branch von live abzweigen, nach Deploy+Test fast-forward in live, Tag live-JJJJ-MM-TT fuer Deploys. Bauen mit ~/.dotnet/dotnet (SDK 10), nicht ~/.dotnet9.
- Kaputte Icons in der Weboberflaeche (z. B. "î€·" statt Play) nach Server-Neustarts = Browser-Cache, Strg+Umschalt+R half (12.10.). Server-Dateien waren unveraendert. Nicht wieder auf Server-Ursache tippen.
- Mama-TV/Tablet: Android-TV-App ist nativ -> Web-Skript-Anpassungen (z. B. Abspielen-Knopf bei Ankuendigungen ausblenden) wirken dort nicht; User: so lassen.

## 12.10.2026 abends: Synchro-Auswahl verbessert (live 734090e, Tag live-2026-10-12b, DLL 5076fb59)
- Vorzugsliste (PreferredTranslationFilter) jetzt: "ТО Дубляжная | NDA Studio | DEEP | StudioBand | AniLibria" (User 90% waehlt eh manuell pro Serie; gespeicherte Wahl hat Vorrang). Backup alte Config ~/backups/YummyKodik.xml.bak-20261012-vor-voice (600).
- TranslationNameKeyNormalizer: Alias-Gruppen ТО Дубляжная=Дубляж ТО Дубляжная=Дубляжная, NDA Studio=Дубляж NDA Studio, DEEP=Дубляж DEEP (Yummy beschriftet Folgen derselben Synchro uneinheitlich, z. B. "Всё тот же невзрачный боец": CVH Folgen 1-11 "Дубляж DEEP", Folge 12 "DEEP"). AniLibria/AniLiberty war schon Gruppe. Дубляжники und Fronda Studio bewusst getrennt. "Дубляж StudioBand" NICHT mit DEEP zusammengelegt (User sah DEEP-Logo, in Daten getrennt; Teiltreffer StudioBand greift).
- Teiltreffer jetzt wortbasiert (ContainsWords), vorher Substring -> "NDA Studio" haette "Fronda Studio" getroffen. Untertitel ("Субтитры …") nie per Teiltreffer, im Rueckfall nach allen Synchros.
- Vorzugsliste steckt im Refresh-Fingerprint + bestimmt Player in .strm -> Aenderung = einmaliger Voll-Abgleich (~110 s), danach normal.
- FEHLER/LESSONS: (1) Kyrillisch per sys.argv ueber ssh -> Mojibake in Config (kurz kaputt, sofort per \u-Escapes korrigiert) -> Nicht-ASCII nie per argv/ssh, immer \u-Escapes oder Datei. (2) DLL per cp ueber geladene Datei -> alter Prozess crasht beim Shutdown (BadImageFormatException). Kuenftig: neue DLL als .new daneben, dann mv (neuer Inode), dann restart. DB-Check danach ok (quick_check ok, keine FK-Verletzungen).

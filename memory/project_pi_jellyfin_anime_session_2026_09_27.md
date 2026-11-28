---
name: project-pi-jellyfin-anime-session-2026-09-27
description: "Jellyfin-12-Upgrade-Nachwehen bei YummyKodik - Tonspur/Player-Sanierung, grosser Backup-Fund (Feature schon mal gebaut, ging verloren), noch offene Untersuchung"
metadata:
  node_type: memory
  type: project
  originSessionId: 807f52d4-2e73-4ba0-8c5e-8307d959659d
  modified: 2026-09-27T19:20:12.694Z
---

Fortsetzung von [[project_jellyfin_anime_yummykodik_animeparsers]] - nach dem
Jellyfin 10.11.11 -> 12.1.0 Upgrade (siehe dortige Notizen) mehrtaegige Sanierung
der YummyKodik-Fork (`github.com/AlexanderNurzhanov/yummi (privat, kein Fork; per SSH git@github.com:AlexanderNurzhanov/yummi.git)`, lokal geklont in
wechselnden `/tmp`-Scratchpads, IMMER neu von origin klonen wenn ein alter Pfad
weg ist, nie aus dem Gedaechtnis rekonstruieren).

## Reparierte/gebaute Sachen (Versionen 2.0.2.0 -> 2.1.5.0)
- Tonspur-Widget (eigener JS-Bootstrap `seriesTranslation.js`, injiziert von
  `JellyfinWebSeriesTranslationBootstrapHostedService`) war komplett tot: erst
  Rechte-Problem (`/jellyfin/jellyfin-web` gehoert nach Container-Neuanlage
  wieder root, kein Volume - siehe dauerhafter Fix unten), dann ein zweiter,
  unabhaengiger JS-Bug (`.itemDetailsGroup` kollabiert auf 0px bei leeren
  Metadaten, Sichtbarkeits-Check muss auf `.page` pruefen statt auf den
  schmalen Container selbst).
- Player-Auswahl (Alloha/CVH/Kodik pro Serie) NEU gebaut als
  getPlayers/setPlayer-Endpunkte + zweite Widget-Zeile - **siehe aber "Grosser
  Fund" unten, bevor das als canonical angesehen wird**.
- Reale Bugs dabei gefunden+gefixt: (1) Fallback probierte trotz gesperrter
  Stimme den falschen Provider blind an, (2) Kodik landete im selben
  Sortier-Bucket wie ein Yummy-Provider ohne die Stimme, (3) CVH-Fallback
  ignorierte eine explizite Player-Wahl bei Fehlschlag und fiel trotzdem auf
  den bewusst gemiedenen Provider zurueck, (4) **kritisch**: Praeferenzen
  wurden nur unter der aufrufenden UserId gespeichert - echte Wiedergabe laeuft
  aber ueber Jellyfins Transcoder OHNE Auth-Kontext (`Guid.Empty`), Fix analog
  zu `SetLibraryWideTranslationPreference` (Praeferenz explizit unter
  `Guid.Empty` speichern, nicht nur pro-User).
- CVH-Fix "leere resolvedVoice = vertrauen" wurde probiert und wieder
  zurueckgerollt: live spielte das echtes Original-Audio statt der
  angeforderten Synchro ab - Ablehnen+Fallback ist die sichere Reaktion.

## Dauerhafter Infra-Fix
`docker-compose.yml` (`/home/anurzh33/homeassistant/docker-compose.yml`,
Service `jellyfin`): `user: 1000:1000` entfernt, stattdessen `entrypoint` der
zuerst als root `chown -R 1000:1000 /jellyfin/jellyfin-web` macht und dann per
`setpriv --reuid=1000 --regid=1000 --groups=44,992` (44=video, **992**=render -
alter Wert 107 war auf diesem Host schon vorher falsch/veraltet, siehe
`getent group render`) startet. Verifiziert ueber echten Container-Neuanlage-
Zyklus (nicht nur Restart).

## GROSSER FUND, NOCH NICHT ABGESCHLOSSEN (Sitzungsende 27.09., ~21 Uhr)
Backup `jellyfin-config-backup-20260926-1406.tar.gz` (VOR dem Upgrade)
enthaelt in `config/plugins/configurations/YummyKodik.xml` bereits fertige,
mit echten Daten befuellte `<UserSeriesPreferredProviders>` UND
`<UserSeriesPreferredQualities>` Sections - **Player- und Qualitaets-
Praeferenz pro Serie gab es also schon, bevor ich es am 27.09. neu gebaut
habe**. Diese Typen existieren NICHT im aktuellen Git-Verlauf des Forks
(`git log --all` zeigt nur 3 eigene Fix-Commits von heute, kein aelterer
Commit mit diesen Feldern) - das Feature wurde also entweder in einer
Fork-Version gebaut, die nie committet wurde, oder in einem verlorenen Branch.
**Naechster Schritt (noch offen):** klaeren woher dieser Code kam (evtl. alte
YummyKodik_1.2.1.0-Binary aus dem Backup per ILSpy/Reflection dekompilieren
und PluginConfiguration.cs-Aequivalent vergleichen), dann pruefen ob die
Backup-Werte selbst (welche Serien welchen Player/welche Qualitaet hatten)
1:1 uebernommen werden sollten statt der heute neu erstellten (evtl.
unvollstaendigen) Config.

## Sonstige empirisch verifizierte Fakten
- Jellyfin-Container-Logs laufen in **UTC**, nicht Lokalzeit (Host-`date` ist
  CEST/UTC+2) - beim Korrelieren von Log-Zeitstempeln mit "gerade eben"
  IMMER den Offset beachten, hat mehrfach zu Fehlinterpretationen gefuehrt.
- YummyAnime-API-Details siehe [[reference_yummyanime_api_swagger]].
- Warum Streams bei uns (Server-Proxy) oefter 403/instabil sind als direkt auf
  der YummyAnime-Website: vermutlich Anti-Scraping-Erkennung der Provider
  (Alloha/CVH) gegen Server-seitige Proxies vs. echte Browser-Sessions - nicht
  zuverlaessig code-seitig loesbar, nur durch manuelles Provider-Umschalten
  (die gebaute Player-Auswahl) umgehbar.
- ShikiPlayer (github.com/qt-kaneko/Shikiplayer) ist eine reine
  Browser-Extension fuer die Shikimori-Website (kein Server/Jellyfin-Bezug) -
  passt nicht als Ersatzloesung fuer "ueber Jellyfin auf jedem Geraet schauen".
- Zwei Jellyfin-"Serien"-Eintraege koennen denselben Anzeigenamen aber
  unterschiedliche Yummy-animeId haben (z.B. "Монолог фармацевта" =
  animeId 10531 UND 12094) - beim Debuggen IMMER die tatsaechliche
  seriesId/animeId pruefen, nicht nur nach Titel suchen.

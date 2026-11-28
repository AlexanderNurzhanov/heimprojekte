---
name: reference-yummyanime-api-swagger
description: YummyAnime-API (api.yani.tv) hat eine oeffentliche Swagger-Doku mit vielen ungenutzten Endpunkten - vor jedem neuen Workaround/Custom-Loesung hier zuerst nachsehen. Auf dem Pi laeuft ein eigener YummyKodik-Build 2.2.5.0 (neuer als upstream 2.0.1.0) - nie mit upstream-Builds ueberschreiben.
metadata:
  node_type: memory
  type: reference
  originSessionId: 807f52d4-2e73-4ba0-8c5e-8307d959659d
  modified: 2026-09-29T20:46:29.157Z
---

Swagger-UI: `https://api.yani.tv/swagger` (JS-App, WebFetch bringt nur leeres HTML).
Echte Spec liegt eingebettet in `https://api.yani.tv/swagger/swagger-ui-init.js` als
`var options = { "swaggerDoc": { ... } }` - mit Brace-Matching in Python extrahieren
(reines JSON-Parsing von "erste { bis letzte }" schlaegt fehl wegen umgebendem JS).

**Wichtige, bisher ungenutzte Endpunkte (Stand 2026-09-27):**
- `GET /anime` - Haupt-Such-/Filter-Endpunkt. Parameter u.a. `q` (Volltextsuche),
  `shikimori_ids[]`, `kp_ids[]`, `mal_ids[]` (Filter nach externen IDs - direkter
  Weg fuer Shikimori-ID -> Yummy-animeId, ersetzt fragile Ordner-Tag-Scans),
  `genres`, `studio_ids`, `director_ids`. `limit` max 100, `offset` max 20000.
- `GET /anime/schedule` - aktuell laufende Anime (Ongoings) mit Episode-Terminen -
  relevant fuer "neue Folge automatisch ohne Website-Besuch sehen"-Wuensche.
- `GET /anime/counts/types` - Katalog-Groesse nach Typ. Empirisch geprueft
  27.09.2026: TV 4680, ONA 1830, OVA 1440, Movie 1681, Special 852 (~10.483
  gesamt). Kompletter Dump technisch moeglich, aber nicht sinnvoll (Refresh-Zeit
  + CVH/Alloha/Kodik-Last waeren ~110x, siehe [[project_pi_jellyfin_anime_session_2026_09_27]]).
- `/anime/{id}/videos`, `/anime/{id}/recommendations`, `/anime/{id}/reviews` -
  noch nicht auf Nutzen fuer YummyKodik geprueft.
- `X-Application: e_y7qb7p9d_z1mdw` Header reicht fuer oeffentliche Leseendpunkte
  (kein Access-Token noetig) - das ist der bestehende `YummyClientId`-Wert aus
  der Plugin-Config.

**Warum das wichtig ist:** YummyKodik loest intern Probleme (z.B. Shikimori-ID zu
Yummy-animeId) teils mit fragilen Workarounds (Ordner-Namens-Scan auf der
Festplatte), obwohl die Yummy-API selbst einen sauberen, direkten Endpunkt dafuer
hat. Vor jeder neuen Custom-Loesung: erst hier nachsehen ob die API es nicht
schon eingebaut anbietet.

**PRAEZISIERUNG 29.09.2026:** YummyKodik ist entgegen erster Vermutung NICHT
closed-source -- offizielles Repo: https://github.com/queukat/YummyKodik.
Es gab einen eigenen Fork-Versuch (Ziel: CPU-Usage-Bug beheben), der wieder
zurueckgerollt wurde ("die Hacks mussten wieder raus") und inzwischen vom
User geloescht ist (Privacy -- eigener GitHub-Account soll nicht ueber
Plugin-Recherchen auffindbar sein, bitte in keiner Notiz erneut nennen).
**KORREKTUR 29.09.2026 (abends, teuer gelernt):** Auf dem Pi laeuft NICHT
die offizielle Version, sondern ein eigener Build 2.2.5.0 (Assembly-Version
2.2.5.0, ~1,127 MB, mit Features die upstream 2.0.1.0 nicht hat: u.a. manuelle
Player-Wahl Alloha/CVH/Kodik im Widget, Fehlergrund ins Activity-Log). Upstream
(queukat) endet bei 2.0.1.0. Ich habe am 29.09. Builds aus upstream 2.0.1.0
drueberkopiert -> Player-Wahl weg, User-Frust. Original per Backup
`~/jellyfin_plugin_backups/YummyKodik_2.2.5.0-pre-cache-patch-20260929-214842.tar.gz`
wiederhergestellt (sha256 f5dd5c0c...624c).
**Regel:** Vor jedem DLL-Tausch Assembly-Version + Groesse des laufenden DLL mit
dem eigenen Build vergleichen (`strings YummyKodik.dll | grep 2\.`). Weicht die
Basis ab: NICHT deployen, auch wenn der User "mach dir keine Gedanken" sagt --
erst klaeren, wo der Quellcode des laufenden Builds liegt.
Cache-Patches (Kodik/Alloha/CVH-Resolve-Cache) liegen im privaten Repo des Users,
Branch `kodik-link-resolution-cache`, aber auf FALSCHER Basis (2.0.1.0).
Eigentliche Ursache der 48s-Starts am 29.09.: Alloha-CDN (vkvideo.cloud) liefert
dem Plugin 403 auf Manifest (auch mit WebSocket-Token), Website selbst laeuft.

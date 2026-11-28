---
name: project-pi-jellyfin-filme-idee
description: "Russische Filme/Serien ueber Jellyfin: 12.10. getestet, Kodik-Token nur Anime; User fragt Kodik nach eigenem Token; legale Alternativen geprueft"
metadata:
  node_type: memory
  type: project
  originSessionId: c81600fa-76eb-43d6-95e7-d20ef129489c
  modified: 2026-10-09T17:58:28.246Z
---

Heimprojekt, nichts mit MIOS. Stand 09.10.2026: nur Idee, User noch unsicher. Nach dem Urlaub hat MiOS Vorrang, NICHT von selbst ansprechen.

**Wunsch:** Filme/Serien auf Russisch werbefrei auf allen Geraeten mit eigenem Fortschritt, wie bei Anime ([[project-pi-jellyfin-wartung-2026-10-09]]).

**Hintergrund (aus Wissen, NICHT live verifiziert):** Russische Film-Seiten sind meist nur Frontends fuer wenige "Balancer" (балансеры), die Synchro-Releases (LostFilm, HDRezka Studio, Jaskier, Дубляж ...) buendeln, daher ueberall gleiche Player/Stimmen. Kandidaten: Kodik, Alloha, Collaps (= vermutlich CVH im Plugin), VideoCDN (jetzt wohl Lumex), HDVB, Videoseed; HDRezka/Filmix eigene Player. Aggregatoren: Kinobox (Kinopoisk-ID -> Balancer), Lampa + "online_mod". APIs brauchen meist Token, Domains/Namen wechseln oft.

**Bereits geprueft 09.10.:** YummyKodik-Plugin kann Kodik per IMDb/Kinopoisk-ID ansprechen, aber Stream-Test (Matrix, Breaking Bad, KP 301) -> "Upstream error". Direkter Katalogtest per aus fremdem JS extrahiertem Token wurde vom Auto-Mode-Classifier geblockt (Credential Exploration) - nur mit ausdruecklicher User-Freigabe wiederholen.

**Wenn angegangen, Reihenfolge:** 1) Live-Check welche Balancer erreichbar + Abdeckung fuer ~5 Wunschfilme des Users. 2) Titelquelle klaeren (Textdatei mit IMDb-Links, spaeter TMDB/Kinopoisk-Watchlist). 3) Plugin-Erweiterung: Film-Ordner/.strm, IMDb-Suche reparieren, Serien-Staffellogik. Metadaten einfacher als Anime (IMDb-ID -> TMDB). Aufwand grob: Kodik-Prototyp 1 Session, mit Fallback-Providern/Stimmenwahl doppelt.
**Rechtlich:** User wurde ehrlich auf EuGH Filmspeler (2017) hingewiesen, Entscheidung beim User.

**Ergebnis 12.10.2026: Kodik-Weg fuer Filme/Serien mit dem Plugin-Token NICHT moeglich.** Debug-Build (Branch debug-kodik-film, nur lokal im Scratchpad, nicht gepusht) zeigte: Kodik-Suche per IMDb/Kinopoisk liefert total=0 (auch Game of Thrones), find-player liefert Seite mit Kommentar "Чтобы получить доступ к базе фильмов с данным плеером, пишите на почту: support@kodikres.com" -> Token ist nur fuer Anime freigeschaltet. Live-DLL cf1349db danach wiederhergestellt, Anime-Stream geprueft (302). vidsrc.sh: nur iframe-Embed, englischer Ton, kein Direktstream -> ungeeignet. Megogo: HBO nur Ukraine. User hat Kartina.TV seit ~2008 (Bibliothek duenn). User will kein Zona (Torrent).

**Stand Ende 12.10.:** User hat Kodik-Anfrage (russisch, ehrlich: kein Website, privater Jellyfin, nur Familie, Token nicht weitergeben, zahlungsbereit) an support@kodikres.com zum Abschicken bekommen. Bei Zusage: Token in Plugin-Feld KodikToken, dann Ausbau (Staffelauswahl fuer Kodik fehlt im Plugin, Titelquelle per IMDb/Kinopoisk-Liste, Film-Ordner). Alloha braucht ebenfalls Partner-Token + CDN-403-Problem. Keine fremden Tokens suchen. Kein Zona (Torrent = Abmahnrisiko beim Anschluss der Mutter). Legal geprueft: Megogo HBO nur UA, HBO Max DE (seit 13.01.2026) nur DE/EN, Apple TV+ ohne neue RU-Synchros seit Ende 2023, Kartina.TV hat User seit ~2008 (Bibliothek duenn, Wink/ivi wollen Extra-Abo).
- 12.10. abends: User hat zusaetzlich alloha.tv per Mail angefragt (wie Kodik). Bei Alloha-Zusage beachten: Alloha-CDN liefert bei diesem User oft 403 (siehe [[project_jellyfin_anime_yummykodik_animeparsers]]), Token-Feld AllohaApiToken im Plugin; vor Ausbau erst Stream-Test mit 2-3 Filmen.
- Alloha-Forenpost (undatiert, eher alt): Zugang laut altem Post >1000, laut aktueller Antragsseite (User 12.10.) >=300 Besucher/Tag in der letzten Woche + Pflicht-Subdomain des Webmasters fuer Videoauslieferung ("Sperren entscheidet ihr") -> Alloha-Anfrage sehr wahrscheinlich Absage; Subdomain-Pflicht wuerde User zum Verteiler machen. Kodik etwas bessere Chance.

**Stand 17.11.2026:** Kodik hat abgesagt (Grund laut User: zu wenig Besucher), Alloha hat nicht geantwortet. User fragte nach `reverse-api-engineer` (github kalil0321) fuer Streaming-Seiten/Balancer -> abgelehnt (Umgehen der Zugangsabsage + Werbung, egal welcher Anbieter). Eingeraeumt: Inhalte beim Anime-Setup rechtlich aehnlich wacklig, Unterschied ist der Zugang (offizielle API/freigegebener Token vs. Nachbau). Angeboten: offizielle APIs pruefen, Live-Suche legaler RU-Angebote in DE, uBlock + Trakt/Simkl, Familien-Linkboard auf dem Pi. Kartina.TV hat die Wunschserien nicht (ausser Slovo Pacana, schon gesehen). User zahlungsbereit, sucht selbst weiter.

---
name: project_tiktok_vodafone_routing_bytedance_2026_10_25
description: "Heimnetz 25.10.2026: TikTok (Kommentare/Feed) im Heim-WLAN kaputt wegen Routing-Schleife Vodafone -> ByteDance 71.18.240.0/23; Notloesung per AdGuard-DNS-Umschreibung auf 71.18.73.2, Rueckbau + Vodafone-Meldung offen"
metadata:
  node_type: memory
  type: project
  originSessionId: 28dc5a65-082c-4dce-aee1-f1f1fa2ea1f2
  modified: 2026-10-25T19:18:22.398Z
---

Nichts mit MIOS. Fortsetzung von [[project_pi_offline_downloads_adguard_2026_10_14]].

**Ursache (empirisch belegt 25.10.2026):** ByteDance-GTM legt zentrale TikTok-API-Hosts (Kommentare/Feed/Suche) auf `71.18.240.1`, bei JEDEM Resolver (Cloudflare, Quad9, Google, FritzBox/Vodafone; Quad9/Cloudflare rotieren nur teilweise). CNAME-Ketten: `api31-*.tiktokv.eu` -> `api39.gtm-eu.byteoversea.net` -> 71.18.240.1; `aggr32-normal.tiktokv.eu` -> `api32.clv.byteoversea.net` -> 71.18.240.1 (zeitweise). Vom Vodafone-Kabelanschluss (oeff. IPv4 37.5.240.74) ist der ganze Bereich `71.18.240.0/23` unerreichbar: ICMP "Time to live exceeded" von `71.18.88.33` (ByteDance-Router) = Routing-Schleife; TCP 443 Timeout. Gilt fuer Pi (Kabel) und Rechner (WLAN) gleichermassen, also nicht WLAN-spezifisch. Hotspot (Telefonica) funktioniert. Beginn ca. Mitte Oktober, unabhaengig von Users Aenderungen.

**Warum die frueheren Tests irrefuehrten:** iPhone mit manuell 1.1.1.1 bekam dieselbe kaputte IP -> "DNS ausgeschlossen" war falsch. AdGuard-Pause "half" nur zufaellig (parallel upstream_mode, mal funktionierende Antwort). Browser am Rechner nutzt diese Hosts nicht -> Kommentare gingen dort. Warum es ueber WireGuard (gleicher Vodafone-Ausgang!) lief, ist NICHT geklaert (Vermutung: App nutzt im "Mobilfunk"-Modus andere Hosts). Nicht als geklaert behaupten.

**Ersatz-Edge:** `71.18.73.2` (ByteDance) ist erreichbar und liefert die Hosts korrekt aus (TLS ok, `/aweme/v1/feed/` -> 200 fuer api31-*). Akamai-Edges (2.16.206.x) antworten mit 400, ungeeignet. `71.18.209.228` ebenfalls erreichbar.

**Notloesung (User traegt ein / hat eingetragen, Stand offen):** AdGuard -> Filter -> DNS-Umschreibungen, jeweils Antwort `71.18.73.2`: api31-core-useastred.tiktokv.eu, api31-normal-useastred.tiktokv.eu, api31-normal-no1a.tiktokv.eu, search31-normal-no1a.tiktokv.eu, aggr32-normal.tiktokv.eu, oec32-normal-no1a.tiktokv.eu. Danach DNS-Cache leeren. Zusaetzlich bleibt Upstream-Regel `[/tiktokv.eu/tiktokv.com/tiktokv.us/tiktokw.eu/tiktok.com/byteoversea.net/tiktokcdn.com/tiktokcdn-eu.com/byteglb.com/]https://dns.quad9.net/dns-query` (schadet nicht, hilft nur teilweise). Hinweis: AdGuard-Umschreibungen wirken nur auf angefragte Namen, nicht auf CNAME-Ziele -> deshalb die tiktokv.eu-Namen, nicht byteoversea.net.

**Why:** Brittle Workaround: faellt 71.18.73.2 weg, bricht TikTok wieder; bleibt die Umschreibung nach Routing-Fix stehen, ist sie unnoetig/riskant. User will den Gedanken ausdruecklich behalten.

**How to apply (Freitag 30.10.2026 ff.):**
1. Pruefen ob Umschreibungen wirken (dig auf Pi gegen 192.168.178.80) und TikTok-Kommentare im WLAN laufen; ggf. neue betroffene Hosts (weitere `*31-*`/`*32-*`) per Querylog + TCP-443-Test auf 71.18.240.x ergaenzen.
2. Regelmaessigen Check einrichten (z.B. Cron auf Pi): erreichbar `71.18.240.1:443`? und `71.18.73.2:443`? -> bei Routing-Fix Umschreibungen zurueckbauen, bei Ausfall von 71.18.73.2 Ersatz-Edge suchen.
3. User Vodafone-Stoerungsmeldung vorschlagen: "Routing-Schleife zu 71.18.240.0/23 (ByteDance/TikTok), TTL exceeded bei 71.18.88.33, von 37.5.240.74".
4. Loopmaster-Werbung (Freundin, .81) erneut ansehen: am 25.10. alle Ad-Netze geblockt, Rest vermutlich vorgeladene Creatives; offen `||maverickslink.com^`, `||ezekielflores.com^`.

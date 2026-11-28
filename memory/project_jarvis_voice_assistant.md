---
name: project_jarvis_voice_assistant
description: "Jarvis-Sprachassistent-Projekt (Claude auf dem Pi + Sprachein-/ausgabe) - Architektur geplant, TTS-Stimmenwahl final auf ElevenLabs entschieden, Bau noch nicht begonnen"
metadata:
  node_type: memory
  type: project
  originSessionId: 3bf0e720-cd01-4644-904d-95ecb5633f57
  modified: 2026-09-12T18:04:35.284Z
---

Teil von [[project_magicmirror_vaha_overview]] - separates Heimprojekt, nichts mit MIOS zu tun. Idee entstand aus dem alten (gescheiterten) HA-Sprachassistenten-Projekt: User will statt HAs einfachem Conversation-Agent direkt Claude (mit echtem Tool-/Browser-Zugriff) als Gehirn hinter einem "Hey Jarvis"-artigen Sprachassistenten.

## Architektur (Stand 12.09.2026, geplant)
1. Mikrofon direkt am Pi (nicht am Vaha/Android - umgeht das alte Android-Mikro/Wakeword-Hardwareproblem komplett)
2. Wakeword + STT ueber die schon vorhandenen `wyoming-openwakeword` + `wyoming-whisper` Container (kein Neubau noetig)
3. Transkribierter Text -> `claude --model haiku -p "<text>"` im Headless-Modus, aus eigenem dediziertem Ordner `/home/anurzh33/jarvis` (NICHT aus dem MIOS-Ordner - vermeidet unnoetiges Laden der grossen MIOS-CLAUDE.md+Memory pro Anfrage)
4. Text-Antwort -> TTS (siehe Stimmen-Entscheidung unten)
5. Audio-Ausgabe ueber das bestehende Radio-Audio-Pattern (HTML5 `<audio>` in MagicMirror, kein neuer Sonderweg noetig - MMM-Radio macht das schon zuverlaessig)
6. Geplant, noch nicht gebaut: Siri-artige Status-Animation (eigenes kleines MagicMirror-Modul, lauscht auf Notification "hoert zu"/"denkt nach"/"spricht") - wichtig damit User nicht denkt das Mikro reagiert nicht waehrend Claude/TTS arbeiten.

## Bereits umgesetzt (12.09.2026)
- Claude-CLI auf dem Pi installiert (`sudo npm install -g @anthropic-ai/claude-code`, Version 2.1.269), eingeloggt.
- Eigener Ordner `/home/anurzh33/jarvis` angelegt, `.claude/settings.json` dort mit `WebSearch`+`WebFetch` in `permissions.allow` (damit Headless-Modus ohne Rueckfrage recherchieren kann).
- **Memory vom MIOS-Projekt gezielt gefiltert auf den Pi kopiert** nach `/home/anurzh33/.claude/projects/-home-anurzh33-jarvis/memory/` (9 Dateien: ADB-Vorsicht, Du-Ansprache, Piper-Ablehnung, Govee-Fix, AirPlay-Cast-Status, Vaha-Overview, heutige Session, HA-Pi-Zugang, WireGuard) + eigene gefilterte `MEMORY.md` dort - bewusst OHNE jegliche MIOS-Inhalte. Live getestet und verifiziert (Frage nach Govee-Bug korrekt aus Memory beantwortet).
- **WICHTIG fuer naechstes Mal:** Die Pi-seitige `MEMORY.md` unter `-home-anurzh33-jarvis` muss noch um die finale TTS-Entscheidung (s.u.) aktualisiert werden - stand beim Kopieren noch auf "Kokoro/Azure empfohlen", das ist jetzt ueberholt.

## Latenz-Messung (empirisch, `claude -p` aus `/home/anurzh33/jarvis`)
| Frage-Typ | Sonnet | Haiku |
|---|---|---|
| Simple Rechenfrage | 3,3s | 2,8s |
| Offene Konversationsfrage | 5,7s | 6,1s |
| Websuche noetig | 17,6s | 13,8s |

Realistische Gesamt-Latenz mit STT+TTS+Playback obendrauf geschaetzt: ~7-9s (einfach) bis ~20-22s (Recherche). **Kein Alexa-Gefuehl**, eher "kurz warten bis Antwort kommt" - User weiss das, will trotzdem testen (jederzeit abschaltbar, kein Zeitdruck). Haiku als Standardmodell gewaehlt (spart 15-25% bei Tool-Nutzung, kaum Unterschied bei simplen Fragen, aber auch kein Nachteil).

## TTS-Stimmenwahl - LANGE ODYSSEE, FINAL ENTSCHIEDEN: ElevenLabs
Reihenfolge der getesteten/geprueften Optionen, alle verworfen bis auf die letzte:
1. **Piper `de_DE-kerstin-low`** (das was der alte HA-Sprachassistent schon nutzte) - User lehnt klar ab ("kacke"), siehe [[feedback_piper_tts_quality_rejected]].
2. **Kokoro TTS** - recherchiert, dann verworfen OHNE es zu testen: offizielles Modell nur Englisch, Deutsch nur ueber fragile, unausgereifte Community-Fine-Tunes (mind. 2 verschiedene gefunden: `Godelaune/Kokoro-82M-ONNX-German-Martin` und `Thomcle/kokoro_german` mit Stimme "df_eva", beide wirken wie fruehe Bastelprojekte, keine offiziell gepflegte Loesung).
3. **Piper `de_DE-thorsten-high`** - seriöses, gut etabliertes CC0-Sprachdatenset (Thorsten Mueller), bereits als Datei auf dem Pi vorhanden (`/home/anurzh33/voice-assistant/piper-data/de_DE-thorsten-high.onnx`, ~114MB, von einer frueheren Session am 26.07. heruntergeladen aber nie aktiviert). **Live getestet** (`docker exec wyoming-piper /usr/src/.venv/bin/piper --model /data/de_DE-thorsten-high.onnx ...`), `wyoming-piper` docker-compose.yml auf diese Stimme umgestellt (Backup als `docker-compose.yml.bak-20260912`) und Container neugestartet. **User-Urteil nach Anhoeren: "ist nicht so geil, hab auf eine bessere/schoenere Stimme gehofft."** Auch verworfen.
4. **ElevenLabs** - finale Entscheidung des Users nach den obigen Enttaeuschungen: "wenn dir die Stimmqualitaet wichtiger ist als Kosten/Tempo, ist das die richtige Wahl." User hat Account/API-Key noch nicht eingerichtet (Stand Sitzungsende). Free-Tier: 10.000 Zeichen/Monat, danach $0,05-0,10 pro 1.000 Zeichen (Flash/Turbo-Modelle sind sowohl guenstiger als auch niedrigere Latenz - fuer dieses Use-Case die richtige Modellwahl innerhalb ElevenLabs).

**WICHTIGE LESSON:** `wyoming-piper` laeuft aktuell (Stand Sitzungsende) auf `de_DE-thorsten-high` (technisch aktiv, aber vom User klanglich abgelehnt) - das ist nur ein Zwischenstand aus dem Test, KEINE finale Konfiguration. Beim Weiterbauen: entweder auf ElevenLabs komplett umstellen (Piper-Container dann ueberfluessig fuer dieses Projekt) oder falls Piper doch als Fallback bleiben soll, wieder auf eine der alten Stimmen zurueckstellen - nicht einfach den jetzigen Thorsten-Stand als "erledigt" annehmen.

## Permissions-Philosophie (besprochen, noch nicht implementiert)
Abgestuft statt alles-oder-nichts:
- Recherche/Nachschlagen/Status: voll autonom ok.
- Lokale Pi-/Container-Aktionen (Neustart, Logs, HA-Steuerung): grosszuegig erlauben, ueberschaubarer Schaden.
- Alles was MIOS-Produktion betrifft: NIEMALS per Sprache freigeben, auch nicht "versehentlich verhoert". Aktuell nicht akut relevant, da auf dem Pi nichts MIOS-Bezogenes laeuft - aber als Prinzip festhalten fuer den Fall dass sich das mal aendert.

## Sonstiges aus dieser Session
- ElevenLabs-Pricing recherchiert (10k Zeichen/Monat gratis, danach $0,05-0,10/1000 Zeichen, Free-Tier keine kommerzielle Nutzung erlaubt - fuer privates Projekt irrelevant).
- Azure Neural TTS als Alternative recherchiert (500k Zeichen/Monat gratis 12 Monate) - aktuell nicht gewaehlt, aber falls ElevenLabs-Kosten doch stoeren, guter Fallback-Kandidat.

## Naechste Schritte (offen)
1. ElevenLabs-Account + API-Key einrichten (User-Aufgabe).
2. `wyoming-piper` entweder abschalten/ersetzen oder als Fallback zuruecksetzen (aktuell auf ungeliebtem Thorsten stehengelassen).
3. Eigentliches Verbindungsskript schreiben (Wakeword -> Whisper -> `claude -p` -> ElevenLabs -> Audio-Ausgabe).
4. Siri-artige Status-Animation als MagicMirror-Modul bauen.
5. Pi-seitige `-home-anurzh33-jarvis` Memory nochmal aktualisieren (TTS-Entscheidung ist dort noch nicht final nachgezogen).

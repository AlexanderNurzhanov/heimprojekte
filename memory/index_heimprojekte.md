---
name: index_heimprojekte
description: "Unterindex aller Heimprojekt-Memories (Pi, Jellyfin, HA, MagicMirror, Heimnetz, TikTok/Vodafone). Nichts mit MiOS."
metadata:
  node_type: memory
  type: reference
  originSessionId: 7d900dc7-edec-4b9d-a597-26f6e5f80719
  modified: 2026-11-21T14:44:56.028Z
---

# Heimprojekte (nichts mit MiOS)

- **Selbstgehosteter Musik-Stream (Pi):** [Navidrome+music-play-Fork](project_pi_selfhosted_music_streaming.md) — CarPlay-Alternative zu YT Music. Fork `AlexanderNurzhanov/music-play` (privat), Multi-User-Patch fertig, Client-App-Wahl offen (Substreamer CarPlay-Test 24.09., Fallback play:Sub).
- **HA (raspberry-pi-5):** [Pi-Zugang](reference_home_assistant_pi_access.md) SSH `anurzh33@raspberry-pi-5`. [Govee-BLE-Fix](project_ha_govee_ble_rc_import_fix.md) wiederkehrender Import-Bug nach jedem HACS-Update.
- **DHL:** [17Track-Test](project_ha_dhl_parcel_tracking.md) laeuft, Ergebnis offen.
- **Heimnetz:** [WireGuard/FritzBox](reference_home_wireguard_fritzbox.md) — Handshake beweist nicht die interne Tunnel-Adresse.
- **Jellyfin Startzeit 29.09.:** [Stand ~14-15s, Messungen, naechster Ansatz](project_pi_jellyfin_startzeit_2026_09_29.md) — Pi laeuft eigener 2.2.5.0-Build, NIE mit upstream ueberschreiben.
- **Jellyfin 09.10.:** [Duplikate, Intro-Fix, Wartungsskript, offen Staffel-Gruppierung](project_pi_jellyfin_wartung_2026_10_09.md)
- **Jellyfin 11.10.:** [Folgenbilder (TVDB/TMDB fuer Episoden war aus) + doppelte Staffeln per Plugin-Fix, Branch stable-season-numbers gepusht; kommende Folgen mit Datum, verwaiste Sehstaende](project_pi_jellyfin_folgenbilder_staffeln_2026_10_11.md)
- **Jellyfin Plugin-Stand 12.10.:** [live = Branch `live`/DLL 5076fb59: Synchro-Aliase (ТО/NDA/DEEP), Untertitel nie bevorzugt, Franchise-Layout, Auto-Loeschen repariert, Ankuendigungen als 'Staffel N · Анонс', Demon Slayer 4 Staffeln per staffel-namen.json, Sehstand-Purge 7 Tage, Trakt entfernt; nichts offen](project_pi_jellyfin_franchise_layout_2026_10_11.md)
- [DLL-Tausch per mv](feedback_dll_tausch_per_mv.md) — nie cp ueber geladene DLL; Kyrillisch nie per argv/ssh.
- [Keine Backups in verwalteten Ordnern](feedback_keine_backups_in_verwalteten_ordnern.md) — *.bak nie in Bibliothek/Plugin-Ordner, immer ~/backups/.
- [Jellyfin-Tests nicht mit User-Konto](feedback_jellyfin_tests_not_on_user_account.md) — Anspielen landet in 'Als Naechstes', Haken an Serie hilft nicht.
- **Dispatcharr/Live-TV 11.10./12.10.:** [laeuft: EPG zugeordnet, Viv per Tag ru gesperrt, Jellyfin-API-Key auf Pi ~/.config/jellyfin-wartung/claude_api_key](project_pi_dispatcharr_live_tv_2026_10_11.md)
- **Jellyfin Filme/Serien russisch (12.10. getestet, blockiert):** [Kodik-Token nur Anime; Kodik abgesagt, Alloha keine Antwort (17.11.); Reverse-Engineering von Streaming-Seiten abgelehnt](project_pi_jellyfin_filme_idee.md)
- **Jellyfin:** Plugin-Repo = privat `git@github.com:AlexanderNurzhanov/yummi.git` (SSH-Key klappt, kein gh), Live = Branch `live` (main = Upstream, nie mergen), Bauen mit ~/.dotnet (SDK 10). [YummyKodik+AnimeParsers](project_jellyfin_anime_yummykodik_animeparsers.md) — alles funktioniert, Plugin-Backups nie in /config/plugins/. [Session 27.09. Jellyfin-12-Sanierung](project_pi_jellyfin_anime_session_2026_09_27.md) — Tonspur/Player gefixt, GROSSER offener Fund: Player/Qualitaets-Praeferenz gab's laut Backup schon vor dem Upgrade, Herkunft noch zu klaeren. [YummyAnime-API/Swagger](reference_yummyanime_api_swagger.md) — vor jedem neuen Workaround zuerst hier nachsehen.
- **MagicMirror/Vaha:** [Uebersicht](project_magicmirror_vaha_overview.md), [AirPlay-Cast eingestellt](project_magicmirror_airplay_cast_status.md), [Session 12.09](project_magicmirror_vaha_session_2026_09_12.md), [Jarvis-Sprachassistent](project_jarvis_voice_assistant.md) (ElevenLabs gewaehlt), [Piper abgelehnt](feedback_piper_tts_quality_rejected.md), [ADB nur lesend](feedback_adb_device_caution.md), [Onkel-Spiegel Oracle](project_magicmirror_onkel_oracle_setup.md).
- **MagicMirror 15.11.:** [MMM-Weihnachten (Schnee + Kugelzweig + Tannenbaum seit 18.11., datumsgesteuert, Vorschau ?weihnachten=1), 2.38 bewusst nicht eingespielt, Image ungepinnt](project_magicmirror_weihnachten_modul.md)
- **Philips-TV 15.11.:** [65PUS8548 per ADB entruempeln: Backup ~/philips-tv-backup/, Rueckweg wiederherstellen.sh, Ambilight-Tabu-Liste, Stand](project_philips_tv_debloat_2026_11_15.md)
- **Vaha-Spiegel 17.11.:** [Entruempeln: Last kommt aus der MagicMirror-Seite (Dauer-Animationen), nicht aus Apps; Backup ~/vaha-spiegel-backup/, Smarthome-Tabu-Liste, Stand](project_vaha_spiegel_entruempeln_2026_11_17.md)
- **Fire TV Kinderzimmer 17.11.:** [Stick 3. Gen. (192.168.178.86) statt Samsung-Tizen; nur Entruempeln moeglich, Launcher geschuetzt; Stufe 1 erledigt, Rest wartet auf User](project_firetv_kinderzimmer_2026_11_17.md)
- **Paperless 21.11.:** [Docker in ~/paperless-ngx, Update auf 3.5.1, Swift Paperless 406, Backup/Rueckweg](project_pi_paperless_2026_11_21.md)
- **Pi 14.10.:** [AdGuard-Ratelimit 20/s, Offline-MP4 aufgeraeumt 25.10.; TikTok-Ursache siehe naechste Zeile; Werbung Freundin: HaGeZi Pro + Einzelregeln](project_pi_offline_downloads_adguard_2026_10_14.md)
- **TikTok/Vodafone 25.10. (Freitag 30.10. weiter):** [Routing-Schleife zu ByteDance 71.18.240.0/23, Notloesung DNS-Umschreibung auf 71.18.73.2 - Rueckbau-Check + Vodafone-Meldung offen](project_tiktok_vodafone_routing_bytedance_2026_10_25.md)
- **PC-BIOS Hyrican 24.11.:** [Update 1B3 von Hyrican erhalten+geprueft, noch nicht eingespielt, Win-Schluessel gesichert](project_pc_bios_hyrican_update.md)

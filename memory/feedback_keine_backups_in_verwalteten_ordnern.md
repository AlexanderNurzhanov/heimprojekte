---
name: feedback-keine-backups-in-verwalteten-ordnern
description: Sicherungskopien (*.bak) nie in Ordnern ablegen, die ein Programm selbst verwaltet (Jellyfin-Bibliothek, Plugin-Ordner) - immer nach ~/backups/
metadata:
  type: feedback
---

Sicherungen von Dateien nie direkt daneben (z. B. `tvshow.nfo.bak-…`) in Ordnern ablegen, die ein Programm selbst verwaltet.

**Why:** 12.10.2026: Zwei von mir am 11.10. in Anime-Ordnern abgelegte `tvshow.nfo.bak` liessen die Sicherheitspruefung des YummyKodik-Aufraeumdienstes abbrechen (fremde Datei -> nicht loeschen), entfernte Titel blieben liegen. Frueher schon: Plugin-Backup in /config/plugins/ wurde von Jellyfin als Duplikat geladen. Siehe [[project-pi-jellyfin-franchise-layout-2026-10-11]].

**How to apply:** Backups immer ausserhalb ablegen: `~/backups/<thema>-<datum>/` (Bibliothek, Configs), `~/jellyfin_plugin_backups/` (DLLs). Ausnahme: Wartungsskript-Backups in ~/.config/jellyfin-wartung/ sind ok (wird von niemandem gescannt).

---
name: feedback-dll-tausch-per-mv
description: Jellyfin-Plugin-DLL nie per cp ueber die geladene Datei kopieren - neue Datei daneben, dann mv, dann restart; Nicht-ASCII nie per argv ueber ssh
metadata:
  type: feedback
---

Beim Einspielen einer Plugin-DLL auf dem Pi: neue Datei als `YummyKodik.dll.new` in denselben Ordner kopieren, dann `mv -f YummyKodik.dll.new YummyKodik.dll`, dann `docker restart jellyfin`.

**Why:** 12.10.2026: `cp` ueberschreibt denselben Inode, den der laufende Jellyfin-Prozess gemappt hat -> alter Prozess stuerzt beim Herunterfahren mit BadImageFormatException ab (unsauberer Shutdown, DB-Risiko). `mv` legt einen neuen Inode an, der alte Prozess behaelt seine Kopie. Siehe [[project-pi-jellyfin-franchise-layout-2026-10-11]].

**How to apply:** Gilt fuer jede DLL/Assembly, die ein laufender Prozess geladen hat. Zusatz-Lesson gleicher Abend: kyrillische Werte nie per Kommandozeilen-Argument ueber ssh an Python geben (Mojibake), sondern \u-Escapes im Skript oder per Datei; danach Codepunkte pruefen.

---
name: feedback-jellyfin-tests-not-on-user-account
description: "Jellyfin: Test-Wiedergaben (Startzeit-Messungen etc.) nie mit dem Konto des Users, sie landen in 'Als Naechstes'"
metadata:
  type: feedback
---

Wiedergabe-Tests in Jellyfin (Startzeit-Messungen, Stream-Proben) nicht ueber das Konto des Users laufen lassen bzw. danach die Anspiel-Eintraege zuruecksetzen (`DELETE /UserPlayedItems/{id}?userId=`).

**Why:** Am 11.10.2026 standen Re:Zero, Slime, Mushoku, Overlord, Frieren u. a. in "Als Naechstes", weil Folgen beim Testen (Sept.-Messungen) kurz angespielt wurden. Jellyfin nimmt jede Serie mit LastPlayedDate auf. Der Haken "gesehen" an der Serie entfernt das NICHT; User musste nachfragen.

**How to apply:** Fuer Tests eigenes Testkonto oder nach dem Test die betroffenen Folgen per API "ungesehen" setzen. Bei "Als Naechstes zeigt Serien, die ich nicht schaue": LastPlayedDate-Reste ueber ALLE Ordner der Serie suchen (Skript-Muster /tmp/untouch2.py, Folgen mit LastPlayedDate/Played/Position -> DELETE /UserPlayedItems).

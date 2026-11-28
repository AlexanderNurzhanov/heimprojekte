---
name: project_pc_bios_hyrican_update
description: "Desktop-PC (Hyrican, MSI Z370 PC PRO) BIOS-Update von Hyrican erhalten und geprueft, noch NICHT eingespielt (Stand 24.11.2026)"
metadata:
  node_type: memory
  type: project
  originSessionId: f92918d9-f15b-4ad0-b422-750a6f42aecb
  modified: 2026-11-24T08:55:36.055Z
---

Desktop-PC: Hyrican-Fertig-PC, MSI Z370 PC PRO (MS-7B49), OEM-BIOS `E7B49IHB` V1.12 vom 25.10.2017. Oeffentliche MSI-Dateien (`E7B49IMS`) passen nicht (M-Flash blendet sie aus). Dual-Boot Windows + Zorin. Anlass: PC schaltet beim Herunterfahren manchmal nicht ganz ab; neue Grafikkarte geplant.

- 21.11.2026 Mail an support@hyrican.de (Session 77899f17). Antwort 23.11.2026 mit `~/Downloads/WinUpd.zip` (sha256 6b2f5407...8380).
- Inhalt geprueft 24.11.: BIOS `E7B49IHB.1B3` vom 01.06.2023, AFUWINx64 (unsigniert, typisch), amifldrv64.sys (AMI signiert), FPTW64 + DLLs (Intel signiert). update.bat: AFUWIN /R, FPTW64 -ME, -DESC, pause, -GRESET. Keine Schadsoftware-Hinweise. Aenderungsliste 1.12 -> 1B3 unbekannt (MSI-Seite blockt Abruf, User muesste Liste reinkopieren).
- Ablauf: unter Windows nach C:\WinUpd entpacken, update.bat als Admin, bei pause Foto machen. Danach Bootreihenfolge fuer Zorin neu setzen.
- Windows-Schluessel (MSDM) hat der User am 24.11. abfotografiert. Im neuen Image nicht im Klartext gefunden (evtl. komprimiert), also nicht sicher, ob er bleibt.

**Why:** User will das Update "spaeter mal" machen.
- Notfall-Stick geprueft 24.11.: SanDisk 28,7G mit Zorin OS 18 Core (derselbe Installationsstick, Logs 16./17.01.2026), md5 aller 856 Dateien OK. Zorin startet als UEFI-Eintrag `ubuntu` (GRUB-Menue fuer Dual-Boot).

**How to apply:** Wenn der User zurueckkommt: offen sind noch BIOS-Einstellungen abfotografieren und BitLocker pruefen. Nach dem Update F11 -> `ubuntu` oder Bootreihenfolge. Alternativ fuers Herunterfahren: ErP im BIOS + `acpi=force` aus GRUB nehmen.

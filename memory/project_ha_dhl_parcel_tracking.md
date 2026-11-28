---
name: project_ha_dhl_parcel_tracking
description: "User testet 17Track-Integration in Home Assistant fuer DHL-Paketverfolgung (14.09.2026), Parcel App abgelehnt wegen Premium-Zwang"
metadata: 
  node_type: memory
  type: project
  originSessionId: e5200f6c-f7b3-4889-9d0c-b48abe66d198
  modified: 2026-09-14T17:55:00.998Z
---

User wollte DHL-Paketverfolgung in Home Assistant, sichtbar auf allen Geraeten. Parcel App
scheidet aus (API-Token nur mit Premium-Account). In HACS-Suche selbst nichts gefunden (liegt
daran, dass die relevanten Repos nicht im HACS-Standardindex sind, sondern als Custom Repository
per GitHub-URL ergaenzt werden muessten).

Empfehlung gegeben: **17Track-Integration** (fest in HA-Core, kein HACS noetig) — Einstellungen
> Integrationen > "17Track", Login mit normalem 17track.net-Account (E-Mail+Passwort, KEINE
separate API-Registrierung). Deckt DHL + ~3200 andere Carrier ab. Bekannte Falle: Passwort darf
max. 16 Zeichen lang sein, sonst "Invalid username and password"-Fehler.

Alternativen genannt falls DHL-nativ gewuenscht (HACS Custom Repository):
`ha-parcel-integrations/ha-dhl` (Deutschland-spezifisch, eigener DHL-Login), `Jetiman/Versand-HA`
(DHL+DPD+Hermes). Hinweis: nutzen teils inoffizielle/reverse-engineerte DHL-Endpunkte, koennen
brechen. Sauberste Variante waere offizielle DHL-Entwickler-API (developer.dhl.com) +
`costantino03/dhl`.

User wollte es selbst testen, Ergebnis noch offen — bei Rueckfrage naechste Session nachhaken.

Siehe auch [[reference_home_assistant_pi_access]] fuer Pi-Zugang/Docker-Setup.

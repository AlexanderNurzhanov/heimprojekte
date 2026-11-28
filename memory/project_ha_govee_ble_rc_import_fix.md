---
name: project_ha_govee_ble_rc_import_fix
description: "Govee-LED-Stripe via ha_govee_led_ble (HACS) brach mehrfach (15.08./06.09./12.09.2026) wegen falschem Import in editor.py, lokal gepatcht"
metadata: 
  node_type: memory
  type: project
  originSessionId: 590231b5-65bb-4197-864e-c8d4c9388346
  modified: 2026-09-12T13:51:45.888Z
---

Custom-Integration `ha_govee_led_ble` (HACS, Repo github.com/teh-hippo/ha-govee-led-ble, Codeowner @teh-hippo) steuert die alte Govee-BLE-LED-Stripe des Users in Home Assistant.

**Vorfall 16.08.2026:** Integration crashte nach Update mit `ModuleNotFoundError: No module named 'homeassistant.components.http.server'` in `editor.py:9`. HA Core war zu dem Zeitpunkt `2026.7.4` (Python 3.14.6), Integration auf `6.5.0rc11`.

**Ursache:** Der Import `from homeassistant.components.http.server import StaticPathConfig` ist falsch — `StaticPathConfig` liegt in `homeassistant.components.http` (dem `__init__.py`), nie in einem `server`-Submodul. Verifiziert per empirischem Check im laufenden Container (`hasattr(http_pkg, 'StaticPathConfig')` → True in `__init__.py`).

**Herkunft des Bugs:** Zeile wurde am 11.08.2026 per Commit "fix(frontend): preserve device editor route on rollback" (Co-authored-by: Copilot) neu eingefuehrt, als die neue Editor-Panel-Datei `editor.py` erstellt wurde — der falsche Modulpfad wurde offenbar von einer KI geraten statt geprueft (ein aelterer PR #124 hatte den Import in einer anderen Datei bereits richtig gefixt, aber das betraf nicht diese neue Datei). Steckt Stand 16.08. noch in `master` und im aktuellsten Tag `v6.5.0-rc.11` — noch kein Upstream-Fix.

**Fix (lokal angewendet):** Auf dem Pi in `/home/anurzh33/homeassistant/custom_components/ha_govee_led_ble/editor.py` Zeile 9 per `sudo sed` geaendert zu `from homeassistant.components.http import StaticPathConfig`, `__pycache__` geloescht, Container neugestartet. Danach laedt die Integration sauber (nur die normale "custom integration nicht getestet"-Warnung, kein Fehler mehr).

**Wichtig fuer naechstes Mal:** User ist auf dem RC-Kanal (rc.x-Versionen, sehr haeufige Releases). HACS ueberschreibt bei jedem Update den kompletten Integration-Ordner — der lokale Patch geht dann verloren. Wenn der Bug nach einem HACS-Update wiederkommt: gleicher Fix, `editor.py` pruefen (Pfad kann sich mit neueren Versionen aendern, nicht blind wiederholen ohne zu verifizieren). Siehe [[reference_home_assistant_pi_access]] fuer Zugangsdaten.

**2. Vorfall 06.09.2026:** Bug wieder aufgetreten nach HACS-Update auf Integration-Version `7.4.0` (HA Core weiterhin `2026.7.4`). Exakt derselbe fehlerhafte Import in `editor.py:9` — Upstream hat den Fehler seit dem 16.08. nie gefixt (auch nicht im Sprung von RC auf stable 7.4.0). Gleicher Fix erneut angewendet (sed-Ersetzung + Pycache-Loeschung + Container-Neustart), verifiziert: Integration laedt sauber, nur noch die normale Custom-Integration-Warnung. **Muster:** Dieser Bug kommt bei praktisch jedem HACS-Update dieser Integration wieder, solange Upstream nicht fixt — bei jedem neuen Auftreten den gleichen Check/Fix wiederholen (nicht als Ueberraschung behandeln).

**HA-Core-Update 06.09.2026 (2026.7.4 -> 2026.9.1):** Reiner Core-Image-Update ruehrt `custom_components/` NICHT an (Bind-Mount, liegt ausserhalb des Images) - der lokale editor.py-Patch blieb unangetastet, Integration laedt nach dem Update weiterhin fehlerfrei. Einzige neue Meldung: Deprecation-Warning fuer `device_registry.async_get_device()` in `coordinator.py:402`, wird ab HA 2027.8.0 nicht mehr funktionieren (noch kein akuter Handlungsbedarf, aber im Auge behalten falls HA in Richtung 2027.8 aktualisiert wird).

**3. Vorfall 12.09.2026 (wichtige neue Erkenntnis: Update ueberschreibt Datei, Crash zeigt sich aber erst verzoegert):** User hat HACS-Update auf Integration-Version `7.4.5` durchgefuehrt und berichtete zunaechst "nichts wurde zerschossen". Empirisch geprueft: Datei auf Platte hatte den EXAKT GLEICHEN kaputten Import wieder (Zeile 9 unveraendert), Bug also weiterhin nicht upstream gefixt. Grund warum (noch) nichts crashte: Der HA-Container lief seit dem 06.09. durchgehend im selben Prozess weiter (kein Neustart seit dem letzten Fix) - Python re-importiert ein bereits geladenes Modul nicht automatisch, die ALTE (gepatchte) Version blieb im RAM aktiv, obwohl auf der Festplatte laengst die neue kaputte Version lag. **Wichtige Lesson:** Nach jedem HACS-Update dieser Integration IMMER die Datei auf Platte pruefen, unabhaengig davon ob der User schon einen Crash bemerkt hat - ein HACS-Update ohne nachfolgenden Container-Neustart taeuscht "alles gut" vor, obwohl die naechste Restart-Gelegenheit (Stromausfall, Reboot) garantiert crasht. Gleicher Fix erneut angewendet (sed-Ersetzung Zeile 9 + Pycache-Loeschung), diesmal zusaetzlich proaktiv `docker restart homeassistant` ausgefuehrt um sofort zu verifizieren statt auf einen ungeplanten Neustart zu warten - Integration laedt fehlerfrei, keine ERROR-Zeilen im Log.

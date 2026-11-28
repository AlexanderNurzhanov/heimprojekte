---
name: project_pi_paperless_2026_11_21
description: "Paperless-ngx auf dem Pi: Ort, Aufbau, Update 3.1.3 -> 3.5.1 am 21.11.2026, iPhone-App Swift Paperless, 406-Fehler, Rueckweg."
metadata:
  node_type: memory
  type: project
  originSessionId: 77899f17-b0cc-418c-8dba-952ac7c5ce4a
  modified: 2026-11-21T15:04:30.034Z
---

Paperless-ngx laeuft auf dem Pi (`anurzh33@raspberry-pi-5`, siehe [[reference_home_assistant_pi_access]]) per Docker Compose in `~/paperless-ngx` (Image `ghcr.io/paperless-ngx/paperless-ngx:latest`, SQLite, Broker valkey, Port 8000, alles als Bind-Mounts data/media/export/consume). Kein Eigenbau, Updates per `docker compose pull webserver && docker compose up -d webserver`.

21.11.2026: iPhone-App "Swift Paperless" 1.10.4 (Paul Hessinger) bekam 406 Not Acceptable (Server nimmt nur API-Version 9 und 10). Update 3.1.3 -> 3.5.1 eingespielt (Migrationen OK, 7 Dokumente). ACHTUNG: das alte classification_model.pickle war mit 3.5.1 inkompatibel und wurde verworfen; per `docker exec paperless-ngx document_create_classifier` sofort neu trainiert (lernt nur aus den Zuordnungen in der DB, nichts verloren). Nach kuenftigen Updates Modell-Log pruefen. Danach ging es nach Neuladen der App; ob das Update oder nur das Neuladen geholfen hat, ist nicht belegt (3.5.1 nimmt ebenfalls nur 9/10 an).

Ebenfalls 21.11.: Zuweisungsregeln gesetzt (Speidel/ottonova/"Hauptzollamt Bezügemitteilung", Typ+Pfad Gehaltsbescheinigungen = "Bezügemitteilung"), alle 6 doppelten Tags geloescht (Sicherung export/db-vor-regeln-20261121.sqlite3). Post-Consume-Skript `~/paperless-ngx/scripts/post-consume.py` (ro gemountet, PAPERLESS_POST_CONSUME_SCRIPT in Compose, Compose-Sicherung ~/backups/paperless-docker-compose.yml.vor-skript-20261121): Titel "Bezügemitteilung JJJJ-MM" aus erster "<Monat> <Jahr>"-Angabe im Text (Dokumentdatum = Ausstellung, einen Monat frueher). Manuell an Dok 4+9 angewandt; echter Upload-Pfad noch ungetestet. Tag-Vorschlaege (Beihilfe/PKV eingereicht, Erstattet, Steuer JJJJ, Posteingang) angeboten, nicht angelegt.

Rueckweg: Sicherung `~/backups/paperless-vor-update-20261121-1539.tar.gz` (data+media+compose), altes Image getaggt `paperless-ngx:vor-update-3.1.3`. Aufraeumen erst nach Rueckfrage beim User.

**How to apply:** Bei erneutem 406 zuerst App neu laden lassen, dann per `curl -H "Accept: application/json; version=N"` pruefen, welche Versionen der Server annimmt. Vor jedem Update Container stoppen und data+media nach ~/backups/ sichern.

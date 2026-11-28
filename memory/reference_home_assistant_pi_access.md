---
name: reference_home_assistant_pi_access
description: "SSH-Zugang und Pfade fuer Home Assistant auf raspberry-pi-5 (separates Heimprojekt, nichts mit MIOS)"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 590231b5-65bb-4197-864e-c8d4c9388346
  modified: 2026-09-29T21:33:33.169Z
---

Home Assistant laeuft als Docker-Container auf dem Raspberry Pi des Users, getrennt vom MIOS-Projekt.

- **SSH**: `ssh anurzh33@raspberry-pi-5.local` (Key-Auth, kein Passwort noetig). Stand 29.09.2026: der kurze Name `raspberry-pi-5` loest NICHT mehr auf ("Temporaerer Fehler bei der Namensaufloesung"), nur `.local` per mDNS (192.168.178.64). Host-Key fuer `.local` liegt in known_hosts.
- **Jellyfin** laeuft im selben Compose-Projekt: `/home/anurzh33/homeassistant/docker-compose.yml`, Service `jellyfin`, Config `/home/anurzh33/jellyfin/config` (-> /config). Nur diesen Service neu erstellen: `cd ~/homeassistant && docker compose up -d --no-deps jellyfin`. Details [[project-pi-jellyfin-startzeit-2026-09-29]].
- **sudo**: passwortlos verfuegbar fuer anurzh33
- **HA Installationsmethode**: Home Assistant Container (Docker), Image `ghcr.io/home-assistant/home-assistant:stable`
- **Container-Name**: `homeassistant` (zweiter Container `adguardhome` laeuft auch auf dem Pi)
- **Config-Pfad (Host)**: `/home/anurzh33/homeassistant/` (gemountet als `/config` im Container)
- **Custom Components**: `/home/anurzh33/homeassistant/custom_components/` — gehoert `root:root` (Container schreibt als root), Aenderungen brauchen `sudo`
- **Logs pruefen**: `docker logs homeassistant --since <Xs>` auf dem Pi
- **Neustart nach Custom-Component-Aenderung**: `docker restart homeassistant`, danach `__pycache__` im jeweiligen custom_component-Ordner loeschen (sonst manchmal alte Bytecode-Reste)

Siehe auch [[project_ha_govee_ble_rc_import_fix]] fuer den konkreten Bugfix-Fall.

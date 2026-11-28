---
name: reference_home_wireguard_fritzbox
description: "Heimnetz-VPN laeuft ueber die FritzBox-eigene WireGuard-Funktion (nicht auf dem Pi!), zwei iPhone-Peers eingerichtet (Alex, Viv)"
metadata:
  node_type: memory
  type: reference
  originSessionId: 3bf0e720-cd01-4644-904d-95ecb5633f57
  modified: 2026-09-12T17:27:13.821Z
---

Separates Heimnetz-Thema, nichts mit MIOS zu tun. WireGuard-VPN fuer Fernzugriff aufs Heimnetz laeuft **auf der FritzBox selbst** (eingebaute WireGuard-Funktion seit FRITZ!OS 7.39+), NICHT auf dem Raspberry Pi - wichtig das nicht zu verwechseln, auf dem Pi ist kein WireGuard installiert (leerer Check am 12.09.2026 bestaetigt: kein Paket, keine Config, kein Container).

**Peers (Stand 12.09.2026):**
- "iPhone - Alex" (User selbst): `192.168.178.201/32`, `fd9f:3597:4552::201/128`
- "iPhone - Viv" (Freundin): `192.168.178.202/32`, `fd9f:3597:4552::202/128`

DNS fuer VPN-Clients: `192.168.178.64` (der Pi, laeuft AdGuard Home).

**Vorfall 12.09.2026 (geloest):** Freundins iPhone zeigte "verbunden" (Handshake erfolgreich, FritzBox zeigte live ihren externen Endpunkt), aber kein Zugriff aufs Heimnetz moeglich (0 Bytes Nutzdaten). Ursache: In ihrem WireGuard-Profil war faelschlicherweise `192.168.178.201/24` (Alex' Adresse, nicht ihre) statt der korrekten `192.168.178.202/32` eingetragen - Handshake lief trotzdem (basiert auf Public-Key, nicht auf der internen Tunnel-Adresse), aber die FritzBox hat die Nutzdaten wegen Adress-Mismatch vermutlich verworfen. **Lesson:** Bei "verbunden aber 0 Bytes"-Symptom bei WireGuard IMMER die tatsaechlich im Client-Profil eingetragene Interface-Adresse gegen die auf dem Server (FritzBox-Uebersicht) registrierte Adresse fuer genau diesen Peer vergleichen - Handshake-Erfolg beweist NICHT dass die interne Tunnel-Adresse stimmt.

**FritzBox-Oberflaeche (Stand 25.10.2026, FRITZ!OS 8.25 seit 10.06.2026):** `fritz.box` loest ueber AdGuard nicht lokal auf (AVM-Infoseite), deshalb ueber `http://192.168.178.1` oder `http://169.254.1.1` aufrufen. Paketmitschnitt: `http://169.254.1.1/#/cap`. Fuer Mitschnitte von WLAN-Clients die Netzwerkschnittstelle `lan` nehmen, NICHT `wlan-133` (Funk-Rohschnittstelle, 802.11-Linktyp, liefert leere Datei).

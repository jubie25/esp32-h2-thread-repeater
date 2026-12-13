# ESP32-H2 Thread Repeater

Ein ESP32-H2 mit [ESPHome](https://esphome.io) als **Thread-Router** mit Steckdosenstrom. Er vergrößert und stabilisiert ein Thread-Netz, das ein OpenThread Border Router in Home Assistant betreibt. Matter-over-Thread-Geräte profitieren davon genauso. Der Repeater selbst spricht kein Matter, denn Thread leitet IPv6-Pakete weiter, egal welches Protokoll darin steckt.

Eine RGB-LED zeigt den Status, ein Taster dient zur Bedienung.

## Funktionsweise

- **Gerätetyp FTD** (Full Thread Device). Nur ein FTD kann Router werden. Ein MTD (End Device oder Sleepy End Device) leitet nie weiter.
- Ein FTD startet als **REED** (Router Eligible End Device, Rolle `child`). Ob er Router wird, entscheidet der Leader des Netzes. Bei wenigen Routern im Netz passiert das meist innerhalb von etwa zwei Minuten.
- **Dauerstrom** ist Pflicht. Ein Router darf nicht schlafen.

## Hardware

- ESP32-H2, z. B. ESP32-H2-DevKitM-1
  - RGB-LED (WS2812) an **GPIO8**
  - Taster (Boot) an **GPIO9**
- USB-Netzteil und Gehäuse

GPIO8 und GPIO9 sind Strapping-Pins. Beim Booten kann die LED deshalb kurz weiß aufleuchten, das ist normal.

Die Farbreihenfolge der LED hängt vom Board ab. Zeigt sie Rot statt Grün, in der YAML `channel_colors: RGB` statt `GRB` setzen.

## Bedienung

| Aktion | Wirkung |
|---|---|
| Rolle ändert sich | Die LED zeigt den Status 5 Sekunden lang an und geht aus, wenn alles in Ordnung ist |
| Taster kurz (< 1 s) | Status 5 Sekunden lang anzeigen |
| Taster 1–5 s halten | LED schwach violett. Loslassen bricht ab und zeigt den Status 5 Sekunden lang an. |
| Taster 5 s halten | LED hell violett, dann Neustart |
| HA-Schaltfläche „Identifizieren“ | LED blinkt 10 Sekunden lang weiß |

| LED-Farbe | Bedeutung |
|---|---|
| Grün | Router |
| Blau | Leader, leitet weiter und verwaltet zusätzlich das Thread-Netz. Normal, solange der Border Router nicht ebenfalls `leader` meldet, denn dann ist das Netz geteilt. |
| Orange | Child oder REED, leitet nicht weiter |
| Rot | Keine Verbindung zum Thread-Netz (bleibt an) |

## Konfiguration

Die ESPHome-Konfiguration liegt in [`esphome/thread-repeater.yaml`](esphome/thread-repeater.yaml), die Vorlage für die Zugangsdaten in [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml). Pins und Board passt du an dein Modul an.

Das Active Dataset (TLV) des Thread-Netzes liefert der Border Router mit `ot-ctl dataset active -x`.

## Diagnose am Repeater

Die Firmware stellt in Home Assistant diese Sensoren bereit: `Thread Role`, `RLOC16`, `Ext Addr`, `Channel`, `Network` und `IP`, dazu `Uptime`.

- `Thread Role`: `router` oder `leader` heißt, das Gerät leitet weiter. `child` heißt, es leitet nicht weiter.
- `RLOC16`: Endet die Hex-Zahl auf `00`, ist das Gerät selbst Router. Die Router-ID ist RLOC16 / 1024.
- **Den Netzwerkschlüssel (`network_key`) nie als Sensor anlegen.** Er landet sonst im Klartext in der Datenbank und in Backups.

## Thread Border Router in Home Assistant

### Zwei Netzwerkkarten: das Backbone-Interface festlegen

Aufbau: Die Home-Assistant-VM hat eine Netzwerkkarte im Intranet (Internetzugang) und eine im IoT-Netz. Dort liegen der Funkstick (als RCP) und alle IoT-Geräte.

Problem: Die App „OpenThread Border Router“ nimmt standardmäßig die **primäre Schnittstelle** als Backbone, hier also das Intranet. Das hat zwei Folgen:

- Der Border Router verteilt Routen zum Thread-Netz (OMR-Präfix) und mDNS (`_meshcop._udp`, `_trel._udp`) im Intranet. Die Thread-Geräte sind dadurch aus dem Intranet erreichbar, und die Trennung vom IoT-Netz gilt für sie nicht.
- Die Thread-Seite in Home Assistant zeigt „Keine Border-Router gefunden“.
  **Nicht auf „Border-Router zurücksetzen“ klicken!** Das legt ein neues Thread-Netz an, und alle Geräte verlieren die Verbindung.

Lösung:

1. In der App unter **Konfiguration → nicht verwendete optionale Optionen anzeigen** bei `backbone_interface` den Namen der IoT-Schnittstelle eintragen (z. B. `enp6s19`) und die App neu starten.
2. Unter **Einstellungen → System → Netzwerk** die IoT-Schnittstelle für mDNS aktivieren.
3. Vom Intranet aus prüfen: Die Route zum OMR-Präfix (`fdxx:xxxx:xxxx:1::/64`) und die mDNS-Antworten auf `_meshcop._udp` sind verschwunden.

Folgen:
- Neue Matter-Geräte per Handy einbinden geht nur noch aus dem IoT-Netz, z. B. über ein IoT-WLAN.
- Wenn Netzwerkkarten in Proxmox hinzukommen oder wegfallen, kann sich der Name der Schnittstelle ändern. Dann `backbone_interface` erneut prüfen.

### Topologie und Kanäle prüfen

Topologie und Kanäle prüfst du am Border Router, also an der App „OpenThread Border Router“ in Home Assistant, im SSH-Terminal mit ausgeschaltetem Protection Mode:

```sh
# Containername ermitteln (Add-ons heißen inzwischen "Apps", der Name kann abweichen)
docker ps --format '{{.Names}}' | grep -i -E 'thread|otbr'

docker exec -it <container> ot-ctl router table                  # Router, Link-Qualität, Pfadkosten
docker exec -it <container> ot-ctl child table                   # Kinder des Border Routers
docker exec -it <container> ot-ctl meshdiag topology children    # gesamte Topologie (OpenThread >= 1.4)
docker exec -it <container> ot-ctl scan energy                   # Störpegel pro Kanal
```

### Kanalwahl: Thread, Zigbee und WLAN

Thread und Zigbee nutzen 2-MHz-Kanäle, Kanal *k* liegt bei 2405 + 5·(*k* − 11) MHz.

| Thread/Zigbee-Kanal | Lage zu den WLAN-Kanälen 1, 6 und 11 |
|---|---|
| 15 | Lücke zwischen 1 und 6 |
| 20 | Lücke zwischen 6 und 11 |
| 25 | Über 11, aber in WLAN 12 oder 13 |
| 26 | In WLAN 13, manche Funkchips senden hier mit weniger Leistung |

- Thread und Zigbee nicht auf **benachbarte** Kanäle legen, also nicht Zigbee auf 14 und Thread auf 15.
- **Thread verkraftet einen Kanalwechsel besser als Zigbee.** Home Assistant verteilt den neuen Kanal mit etwa 5 Minuten Vorlauf, und Geräte finden sich danach selbst wieder ein. Bei Zigbee müssen schlafende Geräte oft neu angelernt werden. Deshalb im Zweifel Thread verschieben und Zigbee lassen.
- Kanal ändern: **Einstellungen → Geräte & Dienste → Thread → Netz → Kanal ändern**. Den neuen Kanal vorher mit `ot-ctl scan energy` zu mehreren Tageszeiten prüfen.
- Die Fremd-WLANs der Nachbarn mit automatischer Kanalwahl kannst du nicht freihalten. Was trotzdem hilft: das eigene WLAN fest auf einen Kanal mit 20 MHz Breite stellen, weitere Thread-Router mit Dauerstrom aufstellen und Abstand zu WLAN-Access-Points halten.

## Lizenz

MIT

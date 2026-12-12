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
| Blau | Leader (Hinweis: Der Border Router ist vermutlich ausgefallen) |
| Orange | Child oder REED, leitet nicht weiter |
| Rot | Keine Verbindung zum Thread-Netz (bleibt an) |

## Installation

1. Kopiere `esphome/secrets.example.yaml` nach `secrets.yaml` in deinem ESPHome-Ordner und trag die Werte ein.
   Die Thread-Zugangsdaten (Active Dataset als TLV) bekommst du so: In Home Assistant unter **Einstellungen → Geräte & Dienste → Thread → Netz → Netzwerkinformationen**, oder per `ot-ctl dataset active -x`.
2. Passe Pins und Board in `esphome/thread-repeater.yaml` an dein Modul an.
3. Flashe die Firmware. Das erste Mal geht es per USB, danach per OTA, auch über Thread.

### Lokal unter Windows kompilieren

ESPHome legt die ESP-IDF-Toolchain unter Windows tief im Benutzerprofil ab. Mit dem Windows-Limit von 260 Zeichen pro Pfad bricht der Build dann oft ab, typisch mit `fatal error: bits/c++config.h: No such file or directory`.

Abhilfe ist ein kurzer Pfad für die Toolchain:

```powershell
setx ESPHOME_ESP_IDF_PREFIX C:\ESPHome\idf
```

Danach das Terminal neu öffnen (bei VS Code das ganze Programm neu starten) und erneut kompilieren. ESPHome installiert die Toolchain dann unter dem neuen Pfad. Den alten Ordner `%LOCALAPPDATA%\esphome\Cache\idf` kannst du löschen.

### OTA auf Verschlüsselung umstellen (ohne USB)

Die Konfiguration hier verlangt verschlüsselte OTA-Uploads (`ota: encryption:`). Läuft auf dem Gerät noch eine Firmware von vor ESPHome 2026.9.0 oder ohne API-Schlüssel, kann sie das nicht, und ESPHome verweigert den Upload. Die Umstellung geht trotzdem per OTA, in zwei Stufen:

1. **Alles außer der OTA-Verschlüsselung:** Nimm `encryption:` unter `ota:` vorerst heraus. Der Schlüssel unter `api: encryption:` muss gesetzt sein. Hatte die alte Firmware ein OTA-Passwort, lass es stehen:

   ```yaml
   ota:
     - platform: esphome
       password: !secret ota_password   # nur, wenn bisher eines gesetzt war
   ```

   Per OTA installieren. Dieser Upload läuft noch unverschlüsselt. Die neue Firmware bietet die Verschlüsselung danach von sich aus an. Im Geräte-Log steht dann `Encryption: offered, plaintext accepted`.

2. **Verschlüsselung vorschreiben:** Wenn das Gerät wieder online ist, `password:` entfernen und `encryption:` eintragen:

   ```yaml
   ota:
     - platform: esphome
       encryption:
   ```

   Erneut per OTA installieren. Im Geräte-Log steht jetzt `Encryption: required`.

Wichtig ohne USB-Zugang: `name`, `board`, `device_type`, `thread_tlv` und den API-Schlüssel nicht ändern. Mit falschen Thread-Daten kommt das Gerät nicht mehr ins Netz und ist per OTA nicht mehr erreichbar.

Ab ESPHome 2027.3.0 entfällt der automatische Rückfall auf unverschlüsselte Uploads, den Stufe 1 nutzt. Dann brauchst du für die erste Installation einmalig `allow_plaintext_upload: true` unter `ota: encryption:`.

## Diagnose

Die Firmware stellt in Home Assistant diese Sensoren bereit: `Thread Role`, `RLOC16`, `Ext Addr`, `Channel`, `Network` und `IP`, dazu `Uptime`.

- `Thread Role`: `router` oder `leader` heißt, das Gerät leitet weiter. `child` heißt, es leitet nicht weiter.
- `RLOC16`: Endet die Hex-Zahl auf `00`, ist das Gerät selbst Router. Die Router-ID ist RLOC16 / 1024.
- **Den Netzwerkschlüssel (`network_key`) nie als Sensor anlegen.** Er landet sonst im Klartext in der Datenbank und in Backups.

Topologie und Kanäle prüfst du am Border Router, also an der App „OpenThread Border Router“ in Home Assistant, im SSH-Terminal mit ausgeschaltetem Protection Mode:

```sh
# Containername ermitteln (Add-ons heißen inzwischen "Apps", der Name kann abweichen)
docker ps --format '{{.Names}}' | grep -i -E 'thread|otbr'

docker exec -it <container> ot-ctl router table                  # Router, Link-Qualität, Pfadkosten
docker exec -it <container> ot-ctl child table                   # Kinder des Border Routers
docker exec -it <container> ot-ctl meshdiag topology children    # gesamte Topologie (OpenThread >= 1.4)
docker exec -it <container> ot-ctl scan energy                   # Störpegel pro Kanal
```

## Erkenntnisse

### Home Assistant mit zwei Netzwerkkarten: das Backbone-Interface festlegen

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

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Fehlerbehebung

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Logs

Der Tab **Logs** (`logs.cgi`) bettet den LoxBerry Log-Manager ein; dort erscheinen
alle SDK-Sessions gruppiert (z. B. `Export_loxone`, `Generate_env`,
`Video_gateway`). Details: [Logging](LOGGING.md).

Wichtig zu wissen:

- **Manager leer oder Gruppe fehlt:** Die Komponente ist seit dem Update noch
  nicht gelaufen — zugehörige Aktion auslösen (Export, Snapshot, Kamera-Check,
  Einstellungen speichern & neu starten).
- **Sessions fast leer (ca. 438 Byte, nur Banner):** Log-Level steht auf
  `Fehler` und filtert INFO/OK heraus. Im Manager auf `Informationen` oder
  `Debug` stellen.
- **Mehrere Zeilen pro Gruppe:** Kein Fehler — jede Zeile ist ein Lauf
  (Session) der Komponente. Loxberry bereinigt alte Sessions automatisch.
- **LoxBerry 4.0.0.14 / 4.0.0.15:** Core-Regression bei `logfile.cgi` kann das
  Öffnen einzelner Logs verhindern; Loxberry auf eine aktuelle 4.0.1.x-Version
  aktualisieren.

Dateien unter `/opt/loxberry/log/plugins/reolinkproxy/`:

```text
<Zeitstempel>_<gruppe>.log   SDK-Sessions (im Manager gelistet)
reolinkproxy.log             Gemeinsames Service-/Installationslog
                             ([binary], [install], [service], [upgrade])
video_gateway.log            Nur Fallback unter LoxBerry v3 (ab v4: Session)
mqtt_subscriptions.log       Nur Fallback unter LoxBerry v3 (ab v4: Session)
```

Ältere Einzeldaten (`export_loxone.log`, `binary.log`, `upgrade.log`, …) werden
nicht mehr beschrieben und in der Fallback-Liste des Logs-Tabs ausgeblendet.

## Dienst startet nicht

```bash
systemctl status reolinkproxy.service --no-pager
tail -n 120 /opt/loxberry/log/plugins/reolinkproxy/reolinkproxy.log
```

Der Dienst bleibt ohne gültige Kamera gestoppt.

## MQTT kommt nicht am Miniserver an

```bash
grep -R "reolinkproxy/#" /opt/loxberry/config/system/subscriptions.json
sudo /opt/loxberry/bin/plugins/reolinkproxy/mqtt_gateway_control.sh reload
sudo /opt/loxberry/bin/plugins/reolinkproxy/mqtt_gateway_control.sh status
```

Erwartung:

```text
mqttgateway.pl count: 1
mqttfinder.pl count: 1
```

## UDP prüfen

```bash
sudo -u loxberry /usr/bin/perl /opt/loxberry/bin/plugins/reolinkproxy/udp_send.pl system test 1
sudo -u loxberry /usr/bin/perl /opt/loxberry/bin/plugins/reolinkproxy/udp_send.pl garten snapshot_ok 1
```

Bei Bedarf:

```bash
sudo tcpdump -ni any udp and host <MINISERVER_IP> and port 7001 -A
```

## Export-Problem

```bash
sudo -u loxberry /usr/bin/perl /opt/loxberry/bin/plugins/reolinkproxy/export_loxone.pl
```

Die erzeugte ZIP liegt temporär unter:

```text
/tmp/reolinkproxy-loxone-export-*/ReolinkProxy_Loxone_Export.zip
```

## RTSP oder MJPEG ohne Bild

```bash
ffprobe -v error -rtsp_transport tcp -show_entries stream=codec_name,width,height -of default=noprint_wrappers=1 'rtsp://127.0.0.1:8554/garten/stream_sub'
ffmpeg -hide_banner -loglevel error -rtsp_transport tcp -i 'rtsp://127.0.0.1:8554/garten/stream_sub' -an -frames:v 1 -y /tmp/reolinkproxy_test.jpg
systemctl status reolinkproxy-video.service --no-pager
# LoxBerry v4: Session "Video_gateway" im Tab Logs; LoxBerry v3:
tail -n 80 /opt/loxberry/log/plugins/reolinkproxy/video_gateway.log
```

`Camera timeout` bedeutet, dass das Gateway rechtzeitig kein JPEG-Frame erhalten hat. RTSP-Zugriff, FFmpeg-Konvertierung und Gateway-Log getrennt prüfen. Die native Quellauflösung kann stark vom Standardformat abweichen; deshalb prozentual skalieren.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

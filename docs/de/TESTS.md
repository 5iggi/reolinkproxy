<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Test-Checkliste

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Dienst

```bash
systemctl status reolinkproxy.service --no-pager
journalctl -u reolinkproxy.service -n 120 --no-pager
```

## Binary

```bash
uname -m
file /opt/loxberry/data/plugins/reolinkproxy/bin/reolinkproxy
```

## Status API

```bash
curl -i http://<LOXBERRY>/plugins/reolinkproxy/status.cgi
curl http://<LOXBERRY>/plugins/reolinkproxy/status.cgi?code
curl http://<LOXBERRY>/plugins/reolinkproxy/status.cgi?detail
curl http://<LOXBERRY>/plugins/reolinkproxy/status.cgi?all
```

## Snapshot

```bash
curl "http://<LOXBERRY>/plugins/reolinkproxy/snapshot.cgi?camera=<kamera>&debug=1"
ls -lh /opt/loxberry/webfrontend/html/plugins/reolinkproxy/snapshots/
```

Das zugehörige Log erscheint als Session `Snapshot_cgi` im Tab Logs
(eine alte `snapshot.cgi.log` wird nicht mehr beschrieben).

## Logs

Nach einer Aktion (z. B. Loxone-Export, Snapshot, Kamera-Check) im Tab Logs
prüfen, ob eine neue Session der Gruppe erscheint. Log-Level testweise auf
`Informationen` stellen und kontrollieren, dass Meldungen ausführlicher werden.
Das gemeinsame Service-/Installationslog liegt unter:

```bash
tail -n 80 /opt/loxberry/log/plugins/reolinkproxy/reolinkproxy.log
```

## MQTT

```bash
cat /opt/loxberry/config/plugins/reolinkproxy/mqtt.json
python3 /opt/loxberry/bin/plugins/reolinkproxy/mqtt_subscriptions_update.py --dry-run
```

## Loxone Export

```bash
sudo -u loxberry /usr/bin/perl /opt/loxberry/bin/plugins/reolinkproxy/export_loxone.pl
```

```text
/admin/plugins/reolinkproxy/export_loxone.cgi
```


## RTSP-Streams und MJPEG

```bash
ffprobe -v error -rtsp_transport tcp -show_entries stream=codec_name,width,height -of default=noprint_wrappers=1 'rtsp://127.0.0.1:8554/garten/stream_main'
ffprobe -v error -rtsp_transport tcp -show_entries stream=codec_name,width,height -of default=noprint_wrappers=1 'rtsp://127.0.0.1:8554/garten/stream_sub'
curl -i 'http://127.0.0.1:8090/health'
curl 'http://127.0.0.1/plugins/reolinkproxy/status.cgi?loxone'
```

MJPEG im Browser öffnen: `http://<LOXBERRY>:8090/stream/garten.mjpg`. Anschließend Zuschauerzahl, FFmpeg-Prozess und Abschaltung nach dem letzten Client kontrollieren. Bei Akku-Kameras zusätzlich den Verbrauch beobachten.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

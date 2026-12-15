<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Troubleshooting

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Logs

The **Logs** tab (`logs.cgi`) embeds the LoxBerry Log Manager; all SDK sessions
appear there grouped (e.g. `Export_loxone`, `Generate_env`, `Video_gateway`).
Details: [Logging](LOGGING.md).

Good to know:

- **Manager empty or group missing:** The component has not run since the
  update — trigger the corresponding action (export, snapshot, camera check,
  save settings & restart).
- **Sessions almost empty (approx. 438 bytes, banner only):** The log level is
  `Errors`, filtering out INFO/OK. Set it to `Information` or `Debug` in the
  manager.
- **Multiple rows per group:** Not an error — each row is a run (session) of
  the component. LoxBerry cleans up old sessions automatically.
- **LoxBerry 4.0.0.14 / 4.0.0.15:** A core regression in `logfile.cgi` can
  prevent opening individual logs; update LoxBerry to a current 4.0.1.x release.

Files under `/opt/loxberry/log/plugins/reolinkproxy/`:

```text
<timestamp>_<group>.log   SDK sessions (listed in the manager)
reolinkproxy.log          Common service/installation log
                          ([binary], [install], [service], [upgrade])
video_gateway.log         Fallback on LoxBerry v3 only (v4: session)
mqtt_subscriptions.log    Fallback on LoxBerry v3 only (v4: session)
```

Older individual files (`export_loxone.log`, `binary.log`, `upgrade.log`, …)
are no longer written and hidden from the Logs tab fallback list.

## Service does not start

```bash
systemctl status reolinkproxy.service --no-pager
tail -n 120 /opt/loxberry/log/plugins/reolinkproxy/reolinkproxy.log
```

The service remains stopped without a valid camera.

## MQTT does not arrive at the Miniserver

```bash
grep -R "reolinkproxy/#" /opt/loxberry/config/system/subscriptions.json
sudo /opt/loxberry/bin/plugins/reolinkproxy/mqtt_gateway_control.sh reload
sudo /opt/loxberry/bin/plugins/reolinkproxy/mqtt_gateway_control.sh status
```

Expected:

```text
mqttgateway.pl count: 1
mqttfinder.pl count: 1
```

## UDP check

```bash
sudo -u loxberry /usr/bin/perl /opt/loxberry/bin/plugins/reolinkproxy/udp_send.pl system test 1
sudo -u loxberry /usr/bin/perl /opt/loxberry/bin/plugins/reolinkproxy/udp_send.pl garten snapshot_ok 1
```

If needed:

```bash
sudo tcpdump -ni any udp and host <MINISERVER_IP> and port 7001 -A
```

## RTSP or MJPEG without video

```bash
ffprobe -v error -rtsp_transport tcp -show_entries stream=codec_name,width,height -of default=noprint_wrappers=1 'rtsp://127.0.0.1:8554/garten/stream_sub'
ffmpeg -hide_banner -loglevel error -rtsp_transport tcp -i 'rtsp://127.0.0.1:8554/garten/stream_sub' -an -frames:v 1 -y /tmp/reolinkproxy_test.jpg
systemctl status reolinkproxy-video.service --no-pager
# LoxBerry v4: "Video_gateway" session in the Logs tab; LoxBerry v3:
tail -n 80 /opt/loxberry/log/plugins/reolinkproxy/video_gateway.log
```

`Camera timeout` means no JPEG frame arrived within the gateway timeout. Check RTSP, FFmpeg conversion and gateway logs separately. Preserve the source aspect ratio when scaling.

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

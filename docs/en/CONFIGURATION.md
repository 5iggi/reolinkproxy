<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Configuration

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## WebUI

```text
/admin/plugins/reolinkproxy/index.cgi
```

Main areas:

- Overview
- Cameras
- Settings
- Status
- Logs

### Logs and log level

The **Logs** tab embeds the LoxBerry Log Manager. Each component writes its own
session (e.g. `Export_loxone`, `Snapshot_cgi`); the log level is selected there
(`Errors` is the default — use `Information`/`Debug` for diagnostics).
Details: [Logging](LOGGING.md).

## Settings

- **Advertise/IP**: LoxBerry IP for RTSP/ONVIF and generated URLs.
- **RTSP port**: default `8554`.
- **ONVIF port**: default `8002`.
- **ONVIF user/password**: local ONVIF credentials.
- **Snapshot timeout**: maximum `ffmpeg` runtime.
- **Snapshot quality**: JPEG quality.
- **MQTT broker/port/user/password/topic**: MQTT configuration.
- **UDP Legacy/Debug**: optional UDP output.


## Video for Loxone (MJPEG)

Settings: enable/disable; RTSP source `main` or `sub` (default `sub`); proportional scale 10–100%; FPS 1–15 (default 5); HTTP port (default `8090`); idle timeout (default 20 seconds); separate battery idle and maximum viewing time. Example: 1536 × 432 at 50% becomes 768 × 216. The gateway runs as `reolinkproxy-video.service`. It has no built-in authentication: keep it on a trusted LAN and do not expose the port publicly.

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

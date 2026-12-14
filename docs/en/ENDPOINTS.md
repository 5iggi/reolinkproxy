<p align="center"><img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96"></p>

## HTTP Endpoints and API

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Troubleshooting](TROUBLESHOOTING.md)

---


## Protected WebUI endpoints

| Endpoint | Function |
|---|---|
| `/admin/plugins/reolinkproxy/index.cgi` | Overview |
| `/admin/plugins/reolinkproxy/settings.cgi` | Settings |
| `/admin/plugins/reolinkproxy/cameras.cgi` | Cameras |
| `/admin/plugins/reolinkproxy/diagnostics.cgi` | Status/diagnostics |
| `/admin/plugins/reolinkproxy/logs.cgi` | Logs |
| `/admin/plugins/reolinkproxy/export_loxone.cgi` | Generate and download Loxone export |

## Public endpoints

| Endpoint | Function |
|---|---|
| `/plugins/reolinkproxy/status.cgi` | `204 No Content` without parameters |
| `/plugins/reolinkproxy/status.cgi?code` | Numeric status values |
| `/plugins/reolinkproxy/status.cgi?detail` | JSON detail status |
| `/plugins/reolinkproxy/status.cgi?all` | Code and detail combined |
| `/plugins/reolinkproxy/snapshot.cgi?camera=<camera>` | Trigger snapshot |
| `/plugins/reolinkproxy/snapshots/<camera>.jpg` | Last snapshot image |
| `/plugins/reolinkproxy/event.cgi?camera=<camera>&type=<event>&value=<value>` | Set event and optionally send UDP |


## Video and Loxone text status

| Endpoint | Purpose |
|---|---|
| `/plugins/reolinkproxy/status.cgi?loxone` | Plain text for Loxone HTTP recognition |
| `http://<LOXBERRY>:8090/stream/<CameraName>.mjpg` | On-demand MJPEG when enabled |
| `/plugins/reolinkproxy/snapshots/<CameraName>.jpg` | Latest stored JPEG, if present |
| `rtsp://<LOXBERRY>:8554/<CameraName>/stream_main` | RTSP main stream |
| `rtsp://<LOXBERRY>:8554/<CameraName>/stream_sub` | RTSP sub stream |

`?detail` remains JSON and is **not** used by the exported HTTP recognition patterns.


---

[Back](README.md)

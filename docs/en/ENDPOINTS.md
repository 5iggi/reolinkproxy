<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## HTTP Endpoints and API

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Protected WebUI endpoints

| Endpoint | Function |
|---|---|
| `/admin/plugins/reolinkproxy/index.cgi` | Overview |
| `/admin/plugins/reolinkproxy/settings.cgi` | Settings |
| `/admin/plugins/reolinkproxy/cameras.cgi` | Cameras |
| `/admin/plugins/reolinkproxy/diagnostics.cgi` | Status/diagnostics |
| `/admin/plugins/reolinkproxy/logs.cgi` | Logs (embedded LoxBerry Log Manager) |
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


## Snapshot API

```text
/plugins/reolinkproxy/snapshot.cgi?camera=<camera>&debug=1
```

The response is JSON with status, snapshot URL and optional debug information.

Optional parameters:

- `profile=sub|main` — profile selection (default: try `sub`, then `main`, unless set).
- `timeout=<seconds>` — capture timeout (default from settings).
- `async=1` — answer immediately (`202`) and publish the result via MQTT/UDP (`snapshot_ok`); intended for Loxone virtual outputs.
- `debug=1` — include attempt details (`attempts`) in the JSON response.

Only one capture per camera runs at a time; parallel requests get `409`.

## Event API

```text
/plugins/reolinkproxy/event.cgi?camera=<camera>&type=<event>&value=<value>
```

Events are stored internally and can be sent via UDP. Optional parameters:
`reset_after=<seconds>` automatically resets the value to `0` after the delay;
`token=<value>` is checked when an `event_token` is configured in settings.
`?help` returns examples. `event` is accepted instead of `type`; values can
also be supplied via a JSON body (`camera`, `type`/`event`, `value`).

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

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

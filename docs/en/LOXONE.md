<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Loxone Config Export

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Export endpoint

```text
/admin/plugins/reolinkproxy/export_loxone.cgi
```

The export is generated on download. Current cameras, streams, IP address, MQTT topics and UDP settings are used.

## ZIP content

```text
VI_ReolinkProxy_HTTP.xml
VIU_ReolinkProxy_MQTT.xml
VIU_ReolinkProxy_UDP.xml
VO_ReolinkProxy_Combined.xml
README_DE.md
README_EN.md
```

## Template separation

- **VI HTTP**: HTTP Virtual Input for status values.
- **VIU MQTT**: UDP Virtual Input for MQTT Gateway messages.
- **VIU UDP**: UDP Virtual Input for UDP legacy/debug.
- **VO Combined**: combined Virtual Output for camera commands.

VI HTTP, VIU MQTT and VIU UDP are separated. VO is combined.

## MQTT

Recommended LoxBerry MQTT subscription:

```text
reolinkproxy/#
```

The Loxone templates contain concrete inputs for individual topics, for example:

```text
reolinkproxy/garten/status/motion
reolinkproxy/garten/status/snapshot_ok
reolinkproxy/garten/status/snapshot_size
reolinkproxy/garten/status/snapshot_ts
```

## Meaning of inputs

- `motion`: motion status of the camera.
- `snapshot_ok`: result of the last snapshot attempt.
- `snapshot_size`: snapshot image size in bytes.
- `snapshot_ts`: timestamp of the snapshot status.
- `service active`: ReolinkProxy service status, if available via HTTP status.

## Meaning of outputs

- `snapshot`: requests a snapshot for the respective camera via ReolinkProxy.

## Dynamic Loxone demo

`ReolinkProxy_Demo.Loxone` is generated for the configured valid cameras, with camera pages, intercom devices and related virtual inputs/outputs. Review the demo in Loxone Config before importing or deploying it to a Miniserver.

## HTTP command recognition

`VI_ReolinkProxy_HTTP.xml` reads `http://<LOXBERRY>/plugins/reolinkproxy/status.cgi?loxone`. Its plain-text fields are `service`, `video_service`, `video_healthy` and `<camera>.snapshot_exists` / `<camera>.snapshot_size`. It additionally provides the newer keys `proxy_service`, `proxy_video_service`, `proxy_video_healthy` and `snapshot_exists.<camera>`, `snapshot_size.<camera>`, `snapshot_age.<camera>` (camera name at the end of the key, so similar names like `garten`/`vorgarten` do not collide). **Motion and `snapshot_ok` are MQTT/UDP signals, not HTTP text fields.** A stored JPEG is not proof of a successful latest snapshot attempt.

## Video and snapshots

- MJPEG: `http://<LOXBERRY>:8090/stream/<CameraName>.mjpg` (configurable port, must be enabled).
- Latest JPEG: `http://<LOXBERRY>/plugins/reolinkproxy/snapshots/<CameraName>.jpg`.
- Trigger: `http://<LOXBERRY>/plugins/reolinkproxy/snapshot.cgi?camera=<CameraName>`.
- RTSP: `rtsp://<LOXBERRY>:8554/<CameraName>/stream_main` or `/stream_sub`.

The exported `README_DE.md` and `README_EN.md` contain camera-specific URLs. Separate `LOXONE_VIDEO_*.txt` files are no longer part of the export.

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

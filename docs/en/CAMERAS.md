<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Cameras

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Camera types

- **UID** for Reolink Wi-Fi/UID cameras, especially models that would otherwise require a Reolink Hub.
- **Host/IP** for PoE and regular IP cameras.


## Battery cameras

For battery/UID cameras, `battery_camera=true` can be set.

When a camera is marked as a battery camera, the plugin automatically generates battery-saving lifecycle options for `reolinkproxy`.

Default values:

```text
REOLINK_CAMERA_<n>_BATTERY_CAMERA=true
REOLINK_CAMERA_<n>_IDLE_DISCONNECT=true
REOLINK_CAMERA_<n>_IDLE_TIMEOUT=10s
REOLINK_CAMERA_<n>_PAUSE_ON_CLIENT=true
REOLINK_CAMERA_<n>_PAUSE_ON_MOTION=true
REOLINK_CAMERA_<n>_PAUSE_TIMEOUT=3s
```

Explicitly configured camera values are preserved and override these automatic defaults.

Example:

```text
REOLINK_CAMERA_0_IDLE_TIMEOUT=30s
REOLINK_CAMERA_0_PAUSE_ON_MOTION=false
REOLINK_CAMERA_0_PAUSE_TIMEOUT=2s
```

These options help prevent idle preview sessions from staying active unnecessarily. Depending on the camera model and firmware, this may affect MQTT motion response time.

For PoE and permanently powered IP cameras, this setting is usually not required.


## Required data

A camera is valid when it has:

```text
Name + UID
```

or:

```text
Name + Host/IP
```

## Fields

- **Name**: local camera name.
- **UID**: Reolink UID.
- **Host/IP**: direct camera address.
- **User / Password**: camera credentials.
- **Streams**: usually `main,sub`.
- **Talk**: usually `sub`.

## Camera check

In the WebUI, each row can be checked. `Check & save` only saves when the check
succeeds. `Save anyway` stores without a successful check.

## Service start

After saving at least one valid camera, the environment variables are generated
and the service is started or restarted.


## RTSP streams and VLC

The proxy exposes configured RTSP profiles for each camera. Replace `<LOXBERRY>` with the LoxBerry hostname or IP and `<CameraName>` with the configured camera name. Default RTSP port: `8554`.

**Main:** `rtsp://<LOXBERRY>:8554/<CameraName>/stream_main`  
**Sub:** `rtsp://<LOXBERRY>:8554/<CameraName>/stream_sub`

Windows PowerShell using VLC:

```powershell
# Main stream
& 'C:\Program Files\VideoLAN\VLC\vlc.exe' '--rtsp-tcp' '--network-caching=500' 'rtsp://<LOXBERRY>:8554/<CameraName>/stream_main' '-vvv'

# Sub stream
& 'C:\Program Files\VideoLAN\VLC\vlc.exe' '--rtsp-tcp' '--network-caching=500' 'rtsp://<LOXBERRY>:8554/<CameraName>/stream_sub' '-vvv'
```

`--rtsp-tcp` selects TCP, `--network-caching=500` sets 500 ms buffering, and `-vvv` enables verbose VLC logs. Replace placeholders before running. Accessing a stream may wake a battery camera.

## MJPEG for Loxone

When enabled, the on-demand gateway exposes `http://<LOXBERRY>:8090/stream/<CameraName>.mjpg` (configurable port). Choose `main` or `sub`; output resolution scales proportionally to the detected source aspect ratio. FFmpeg starts on demand and stops after the last viewer and idle timeout. Battery camera limits apply, but the main proxy may continue monitoring motion independently.

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

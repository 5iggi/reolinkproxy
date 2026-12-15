<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Plugin Structure and Files

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Installation files

| File | Function |
|---|---|
| `plugin.cfg` | LoxBerry plugin metadata |
| `apt/packages.txt` | Package dependencies |
| `postroot.sh` | Root tasks, systemd, rights, service |
| `preupgrade.sh` / `postupgrade.sh` | Upgrade backup and cleanup |

## Bin directory

| File | Function |
|---|---|
| `RP.pm` | Shared Perl utilities incl. central logging (`logmsg` → `LoxBerry::Log`) |
| `generate_env.pl` | Generates `reolinkproxy.env` |
| `export_loxone.pl` | Generates Loxone export files |
| `mqtt_subscriptions_update.py` | Updates MQTT subscriptions |
| `mqtt_publish.pl` | Publishes MQTT status |
| `mqtt_apply_config.sh` | Writes the MQTT systemd drop-in and reloads the service |
| `mqtt_gateway_control.sh` | Reloads/checks the MQTT gateway |
| `udp_send.pl` | Sends UDP messages |
| `check_camera.pl` | Checks camera reachability |
| `discovery.pl` | Discovery/diagnostics |
| `uid_check.pl` | Checks UID cameras |
| `repair_cameras.pl` | Camera repair helper |
| `event_send.pl` | CLI test for the event endpoint |
| `detect_ip.sh` | Detects the LoxBerry IP |
| `ensure_binary.sh` | Verifies/installs binary |
| `install_binary.sh` | Downloads the binary |
| `reolinkproxy_service.sh` | Service wrapper |
| `service_control.sh` | Service control from WebUI |

## Web files

| File | Function |
|---|---|
| `webfrontend/htmlauth/*.cgi` | Protected WebUI (incl. `logs.cgi` with the embedded LoxBerry Log Manager) |
| `webfrontend/html/status.cgi` | Status API |
| `webfrontend/html/snapshot.cgi` | Snapshot API |
| `webfrontend/html/event.cgi` | Event API |
| `webfrontend/html/css/reolinkproxy.css` | WebUI CSS |


## Video components

- `bin/video_gateway.py`: on-demand HTTP MJPEG using FFmpeg.
- `bin/video_control.sh`: video service control.
- `reolinkproxy-video.service`: systemd service.
- `video_gateway.log`: gateway/FFmpeg diagnostics in `/opt/loxberry/log/plugins/reolinkproxy/` (fallback on LoxBerry v3; from v4 an SDK `video_gateway` session in the Log Manager).
- `bin/loxone_demo_build.py`: dynamic Loxone demo generation.

## Logging

| Area | Mechanism |
|---|---|
| Perl/WebUI | `RP::logmsg` → `LoxBerry::Log` (session per run, `LOGSTART`/`LOGEND`, level mapping) |
| Python | `LBLog` from LoxBerry v4, fallback file on v3 |
| Bash (MQTT scripts) | `loxberry_log.sh` SDK, lazy with file fallback |
| Service/installation | One common fixed file `reolinkproxy.log` (`[binary]`/`[install]`/`[service]`/`[upgrade]`) |

The **Logs** tab embeds the manager (`loglist_html()`); the log level is
selectable there (`CUSTOM_LOGLEVELS=true`). Details: [Logging](LOGGING.md).

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

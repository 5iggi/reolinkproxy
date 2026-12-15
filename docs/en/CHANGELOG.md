<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Changelog

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Status December 2026 (0.7.1-beta2)

- **WebUI languages fully DE/EN**: navigation, page titles (`lbheader`) and the
  camera-check JavaScript texts now come from the language files
  (`templates/lang/`); no hard-coded UI texts left.
- **Logging overhauled** (details: [Logging](LOGGING.md)):
  - Central SDK logging in Perl (`RP::logmsg` → `LoxBerry::Log`, session per run
    with `LOGSTART`/`LOGEND`, automatic level mapping), Python
    (`LBLog` from LoxBerry v4, file fallback on v3) and Bash
    (`loxberry_log.sh` in the MQTT control scripts).
  - The **Logs** tab embeds the LoxBerry Log Manager
    (`LoxBerry::Web::loglist_html()`); the log level is selectable there
    (`CUSTOM_LOGLEVELS=true`).
  - Service/installation scripts write to one common log
    (`reolinkproxy.log` with `[binary]`/`[install]`/`[service]`/`[upgrade]`);
    non-growing legacy log files are hidden from the fallback list.
- Compatible with **LoxBerry v3 and v4**.

## Documentation scope

This documentation describes the current plugin functionality neutrally and without version-specific change wording.

Covered areas:

- Reolink UID/Wi-Fi cameras without Reolink Hub
- Reolink PoE/IP cameras
- RTSP/ONVIF proxy
- MQTT and UDP
- Loxone Config export
- Snapshot and status endpoints
- Setup guard and systemd service
- MQTT Gateway reload with process cleanup
- Logging with SDK sessions and embedded Log Manager ([Logging](LOGGING.md))

## Documented capabilities

The documentation covers RTSP main/sub and VLC, proportional MJPEG scaling, on-demand FFmpeg, snapshots, MQTT/UDP, battery lifecycle, dynamic Loxone demo and `?loxone` HTTP text status. Release-specific changes are documented in GitHub Releases.

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

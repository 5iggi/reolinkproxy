<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Logging and the Logs Tab

[Installation](INSTALLATION.md) · [Configuration](CONFIGURATION.md) · [Cameras](CAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpoints/API](ENDPOINTS.md) · [Status Values](STATUS_VALUES.md) · [Structure](STRUCTURE.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Troubleshooting](TROUBLESHOOTING.md)

---

## Logs tab in the WebUI

The **Logs** tab embeds the LoxBerry Log Manager directly into the plugin page
(`LoxBerry::Web::loglist_html()`, supports LoxBerry v3 and v4). Below it, a short
fallback list links the fixed log files of components that still write to a file
(see below).

## Principle: one session per run

Each component writes its own session with a timestamped file
`<timestamp>_<group>.log` under `/opt/loxberry/log/plugins/reolinkproxy/`,
registered in the LoxBerry log database and shown in the manager grouped by
name (e.g. `Export_loxone`, `Generate_env`). The displayed title is the session's
`LOGSTART` message (including the process ID).

Consequences:

- If a group is missing in the manager, the component has not run since the
  update. Simply trigger the corresponding action
  (e.g. request a snapshot, check a camera, save settings & restart).
- Multiple rows of the same group are **not duplicates** — they are the runs of
  the component. LoxBerry cleans up old sessions automatically.

## Log level

`plugin.cfg` sets `CUSTOM_LOGLEVELS=true`: the level is selected in the
Log Manager (dropdown above the list) — `Off`, `Errors`, `Warnings`,
`Information`, `Debug`. The default after a fresh installation is `Errors`.

The SDKs discard messages below the selected level. At level `Errors` a session
therefore consists almost only of the start/end banner (approx. 438 bytes) —
choose `Information` or `Debug` for diagnostics. Code deliberately does not
filter (LoxBerry recommendation); the SDK applies the filtering.

## Mapping: component → log

| Component | Mechanism | Group name / file |
|---|---|---|
| Perl scripts and WebUI (`check_camera.pl`, `discovery.pl`, `export_loxone.pl`, `generate_env.pl`, `mqtt_publish.pl`, `uid_check.pl`, `udp_send.pl`, `snapshot.cgi`, `event.cgi`, WebUI errors) | `RP::logmsg` → `LoxBerry::Log` (session, with `package=reolinkproxy`, `LOGSTART`/`LOGEND`); file fallback without SDK | `check_camera`, `discovery`, `export_loxone`, `generate_env`, `mqtt_publish`, `snapshot_cgi`, `event_cgi`, `udp`, `uid_check`, `webui` |
| Python (`video_gateway.py`, `mqtt_subscriptions_update.py`) | `loxberry.log.LBLog` from LoxBerry v4; under v3 fallback to a fixed file | `video_gateway` / `mqtt_subscriptions` or `video_gateway.log` / `mqtt_subscriptions.log` |
| Bash (`mqtt_apply_config.sh`, `mqtt_gateway_control.sh`) | `loxberry_log.sh` SDK, lazily initialised; fixed-file fallback | `mqtt_config` / `mqtt_gateway_control` |
| Service/installation scripts (`ensure_binary.sh`, `install_binary.sh`, `reolinkproxy_service.sh`, `postroot.sh`) | **One common fixed file** with origin prefix (`[binary]`, `[install]`, `[service]`, `[upgrade]`) | `reolinkproxy.log` |

The latter scripts run at every service start or during installation and must
stay fail-safe; SDK sessions there would create floods. Everything outside the
manager is reachable through the fallback list below the manager (and system-wide
in the core Log Manager's "More Logfiles" tab).

Earlier individual files (`export_loxone.log`, `binary.log`, `upgrade.log` etc.)
are no longer written and hidden from the fallback list; they remain on disk
for reference.

## Notes

- **Manager empty?** Trigger a component action first.
- **Sessions almost empty?** Raise the log level in the manager.
- **LoxBerry 4.0.0.14 / 4.0.0.15:** A known core regression in `logfile.cgi`
  (Apache `AH01797` / symlink rejection) can prevent opening individual logs.
  Update LoxBerry to a current 4.0.1.x release; embedding the manager itself
  is not affected.
- Diagnostic CLI output (e.g. `Usage: …`) intentionally stays in English and is
  not UI text; the WebUI itself is fully DE/EN via the language files in
  `templates/lang/`.

## For developers

New log writers should be wrapped via the SDKs (`RP::logmsg` in Perl,
`LBLog` in Python, the Bash SDK in shell):

- `LOGSTART` is mandatory — only then is the session registered in the log
  database and visible in the manager; a level call alone is not enough.
- Set `package` explicitly (`reolinkproxy`), because `$lbpplugindir` is not
  populated in every CLI context.
- Do not forget `LOGEND` at the end of the session.
- Keep the fixed-file fallback so the plugin keeps working without SDK
  availability (e.g. LoxBerry v3 for Python).

---

[Back](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

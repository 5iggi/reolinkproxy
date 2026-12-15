<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Plugin-Struktur und Dateien

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Installationsdateien

| Datei | Funktion |
|---|---|
| `plugin.cfg` | LoxBerry Plugin-Metadaten |
| `apt/packages.txt` | Paketabhängigkeiten |
| `preupgrade.sh` / `postupgrade.sh` | Upgrade-Backup und Nacharbeiten |
| `postroot.sh` | Root-Aufgaben, systemd, Rechte, Service |

## Bin-Verzeichnis

| Datei | Funktion |
|---|---|
| `RP.pm` | Gemeinsame Perl-Hilfsfunktionen inkl. zentralem Logging (`logmsg` → `LoxBerry::Log`) |
| `generate_env.pl` | Erzeugt `reolinkproxy.env` |
| `export_loxone.pl` | Erzeugt Loxone Export-Dateien |
| `mqtt_subscriptions_update.py` | MQTT-Subscriptions aktualisieren |
| `mqtt_publish.pl` | MQTT-Status publizieren |
| `mqtt_apply_config.sh` | MQTT-Systemd-Drop-in schreiben und Dienst neu laden |
| `mqtt_gateway_control.sh` | MQTT-Gateway neu laden/prüfen |
| `udp_send.pl` | UDP-Nachricht senden |
| `check_camera.pl` | Kamera prüfen |
| `discovery.pl` | Discovery/Diagnose |
| `uid_check.pl` | UID-Kamera prüfen |
| `repair_cameras.pl` | Reparatur-Hilfstool |
| `event_send.pl` | CLI-Test für Event-Endpunkt |
| `ensure_binary.sh` | Binary prüfen/installieren |
| `install_binary.sh` | Binary laden |
| `reolinkproxy_service.sh` | Dienst-Wrapper |
| `service_control.sh` | Dienststeuerung aus dem WebUI |

## WebUI

| Datei | Funktion |
|---|---|
| `webfrontend/htmlauth/index.cgi` | Übersicht |
| `webfrontend/htmlauth/settings.cgi` | Einstellungen |
| `webfrontend/htmlauth/cameras.cgi` | Kameras |
| `webfrontend/htmlauth/diagnostics.cgi` | Status/Diagnose |
| `webfrontend/htmlauth/logs.cgi` | Logs (eingebetteter LoxBerry Log-Manager) |
| `webfrontend/htmlauth/export_loxone.cgi` | Export-Download |
| `templates/*.html` | HTML::Template Vorlagen |
| `templates/lang/language_de.ini` | Deutsche Texte |
| `templates/lang/language_en.ini` | Englische Texte |

## Öffentliche Dateien

| Datei | Funktion |
|---|---|
| `webfrontend/html/status.cgi` | Status API |
| `webfrontend/html/snapshot.cgi` | Snapshot API |
| `webfrontend/html/event.cgi` | Event API |
| `webfrontend/html/css/reolinkproxy.css` | WebUI CSS |


## Videokomponenten

- `bin/video_gateway.py`: bedarfsgesteuertes HTTP-MJPEG-Gateway mit FFmpeg.
- `bin/video_control.sh`: Verwaltung des Videodienstes.
- `reolinkproxy-video.service`: eigener systemd-Dienst.
- `video_gateway.log`: Video- und FFmpeg-Diagnose unter `/opt/loxberry/log/plugins/reolinkproxy/` (Fallback unter LoxBerry v3; ab v4 SDK-Session `video_gateway` im Log-Manager).
- `bin/loxone_demo_build.py`: dynamische `.Loxone`-Demogenerierung.

## Logging

| Bereich | Mechanismus |
|---|---|
| Perl/WebUI | `RP::logmsg` → `LoxBerry::Log` (Session pro Lauf, `LOGSTART`/`LOGEND`, Level-Mapping) |
| Python | `LBLog` ab LoxBerry v4, Fallback-Datei unter v3 |
| Bash (MQTT-Skripte) | `loxberry_log.sh`-SDK, lazy mit Datei-Fallback |
| Service/Installation | Gemeinsame feste Datei `reolinkproxy.log` (`[binary]`/`[install]`/`[service]`/`[upgrade]`) |

Der Tab **Logs** bettet den Manager ein (`loglist_html()`), der Log-Level ist
dort einstellbar (`CUSTOM_LOGLEVELS=true`). Details: [Logging](LOGGING.md).

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

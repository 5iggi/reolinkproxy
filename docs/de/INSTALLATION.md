<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Installation

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Voraussetzungen

- LoxBerry v3 oder v4
- Internetzugriff während der Installation für den Binary-Download
- `ffmpeg` für Snapshots
- `curl`, `unzip`, `zip`, `sudo`, `file`
- `mosquitto-clients` für das MQTT-Publizieren (wird über `apt/packages.txt` mitinstalliert)
- Perl/CGI/HTML::Template für das WebUI

Die Paketabhängigkeiten stehen in:

```text
apt/packages.txt
```

## Installation über LoxBerry

1. Plugin-ZIP herunterladen.
2. LoxBerry Plugin-Verwaltung öffnen.
3. ZIP-Datei hochladen und installieren.
4. WebUI öffnen:

```text
/admin/plugins/reolinkproxy/index.cgi
```

## Setup Guard

Bei einer Neuinstallation startet der Dienst nicht ohne Konfiguration. Das WebUI führt zur passenden Seite:

```text
/admin/plugins/reolinkproxy/settings.cgi?setup=1
/admin/plugins/reolinkproxy/cameras.cgi?setup=1
```

Der Dienst bleibt gestoppt, solange keine gültige Kamera existiert.

## Prüfung nach Installation

```bash
systemctl status reolinkproxy.service --no-pager
uname -m
file /opt/loxberry/data/plugins/reolinkproxy/bin/reolinkproxy
```


## MJPEG-Abhängigkeiten

Das Plugin richtet den optionalen Video-Dienst mit FFmpeg und Python bei der regulären Installation ein. Ein gesondertes Video-Installationsskript ist nicht erforderlich. Der Video-Endpunkt wird erst nach Aktivierung in den Einstellungen verwendet.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

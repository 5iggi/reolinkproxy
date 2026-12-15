<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Konfiguration

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## WebUI

```text
/admin/plugins/reolinkproxy/index.cgi
```

Das WebUI nutzt die LoxBerry-Navigation und besteht aus:

- Übersicht
- Kameras
- Einstellungen
- Status
- Logs

### Logs und Log-Level

Der Tab **Logs** bettet den LoxBerry Log-Manager ein. Jede Komponente schreibt
eine eigene Session (z. B. `Export_loxone`, `Snapshot_cgi`); der bewusste
Log-Level wird dort gewählt (`Fehler` ist Standard, für Diagnose
`Informationen`/`Debug` einstellen). Details: [Logging](LOGGING.md).

## Einstellungen

### RTSP / ONVIF

- **Advertise/IP**: IP-Adresse des LoxBerry für RTSP/ONVIF und generierte URLs.
- **RTSP Port**: Standard `8554`.
- **ONVIF Port**: Standard `8002`.
- **ONVIF Benutzer / Passwort**: Zugangsdaten für den lokalen ONVIF-Endpunkt.

### Snapshot

- **Snapshot Timeout**: maximale Laufzeit von `ffmpeg`.
- **Snapshot Quality**: JPEG-Qualität für Snapshots.

### MQTT / Loxone

- **Modus**: MQTT, UDP oder beide.
- **Broker**: MQTT-Broker, häufig `127.0.0.1`.
- **Port**: Standard `1883`.
- **Topic**: Basis-Topic, Standard `reolinkproxy`.

### UDP Legacy / Debug

UDP ist optional und vor allem für bestehende Installationen oder Tests gedacht.


## Video für Loxone (MJPEG)

- **Aktivieren:** HTTP-MJPEG-Gateway ein- oder ausschalten.
- **Quellstream:** `main` oder `sub` (Standard `sub`).
- **Skalierung:** 10 bis 100 % der erkannten Quellauflösung bei erhaltenem Seitenverhältnis. Beispiel: 1536 × 432 bei 50 % ergibt 768 × 216.
- **Bildrate:** 1 bis 15 FPS; Standard 5 FPS.
- **HTTP-Port:** Standard `8090`.
- **Leerlaufzeit:** Standard 20 Sekunden; für Akku-Kameras eigene kürzere Nachlaufzeit und maximale Wiedergabedauer.

Das MJPEG-Gateway ist ein eigener Dienst (`reolinkproxy-video.service`). Die Video-URL ist ohne eigene Authentifizierung erreichbar: nur im geschützten LAN verwenden und nicht öffentlich weiterleiten.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

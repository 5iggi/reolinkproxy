<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Statuswerte

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Globale Werte

| Statusname | Wert | Bedeutung |
|---|---:|---|
| `reolinkproxy_service_active` | `0/1` | Dienst inaktiv/aktiv |
| `reolinkproxy_video_service_active` | `0/1` | MJPEG-Videodienst inaktiv/aktiv |
| `reolinkproxy_video_healthy` | `0/1` | Video-Gateway erreichbar/bereit |
| `reolinkproxy_camera_count` | `0..n` | Anzahl gültiger Kameras |
| `reolinkproxy_generated` | Unix-Zeit | Zeitpunkt der Ausgabe |
| `reolinkproxy_udp_enabled` | `0/1` | UDP deaktiviert/aktiviert |

## Kamera-Werte

| Statusname | Wert | Bedeutung |
|---|---:|---|
| `<kamera>_configured` | `0/1` | Kamera ungültig/gültig |
| `<kamera>_online` | `0/1` | Proxy aktiv und Kamera gültig; kein echter Kamera-Ping |
| `<kamera>_has_uid` | `0/1` | UID vorhanden |
| `<kamera>_has_host` | `0/1` | Host/IP vorhanden |
| `<kamera>_snapshot_exists` | `0/1` | Snapshot-Datei vorhanden |
| `<kamera>_snapshot_age` | Sekunden oder `-1` | Alter des Snapshots |
| `<kamera>_rtsp_main` | `0/1` | Main-Stream ableitbar |
| `<kamera>_rtsp_sub` | `0/1` | Sub-Stream ableitbar |

## MQTT-Status

```text
reolinkproxy/<kamera>/status/motion
reolinkproxy/<kamera>/status/snapshot_ok
reolinkproxy/<kamera>/status/snapshot_size
reolinkproxy/<kamera>/status/snapshot_ts
```


## Loxone-HTTP-Textwerte

`status.cgi?loxone` liefert beispielsweise:

```text
service=1
video_service=1
video_healthy=1
garten.snapshot_exists=0
garten.snapshot_size=0
proxy_service=1
proxy_video_service=1
proxy_video_healthy=1
snapshot_exists.garten=0
snapshot_size.garten=0
snapshot_age.garten=<Sekunden oder -1>
```

Dies sind Beispielwerte. Die `proxy_*`-Zeilen mit dem Kameranamen am Ende
(`snapshot_size.<kamera>=`) sind die neueren Schlüssel: Sie vermeiden, dass
sich ähnliche Namen (`garten`, `vorgarten`) in der Loxone-Befehlserkennung
gegenseitig treffen. Die alten Zeilen stehen aus Kompatibilität weiterhin zuerst. `service` und `video_service` beziehen sich auf Dienste; `video_healthy` auf die Erreichbarkeit des Video-Gateways. Die Kamera-Online-Angabe im JSON-Detailstatus ist **kein direkter Kamera-Ping**. `snapshot_exists` ist nicht mit MQTT `snapshot_ok` gleichzusetzen. MQTT Motion ist kein HTTP-Statusfeld.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

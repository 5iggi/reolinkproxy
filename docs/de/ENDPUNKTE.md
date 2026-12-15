<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## HTTP-Endpunkte und API

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Geschützte WebUI-Endpunkte

| Endpunkt | Funktion |
|---|---|
| `/admin/plugins/reolinkproxy/index.cgi` | Übersicht |
| `/admin/plugins/reolinkproxy/settings.cgi` | Einstellungen |
| `/admin/plugins/reolinkproxy/cameras.cgi` | Kameras |
| `/admin/plugins/reolinkproxy/diagnostics.cgi` | Status/Diagnose |
| `/admin/plugins/reolinkproxy/logs.cgi` | Logs (eingebetteter LoxBerry Log-Manager) |
| `/admin/plugins/reolinkproxy/export_loxone.cgi` | Loxone Export erzeugen und herunterladen |

## Öffentliche Endpunkte

| Endpunkt | Funktion |
|---|---|
| `/plugins/reolinkproxy/status.cgi` | `204 No Content` ohne Parameter |
| `/plugins/reolinkproxy/status.cgi?code` | Numerische Statuswerte |
| `/plugins/reolinkproxy/status.cgi?detail` | JSON-Detailstatus |
| `/plugins/reolinkproxy/status.cgi?all` | Code und Detail kombiniert |
| `/plugins/reolinkproxy/snapshot.cgi?camera=<kamera>` | Snapshot auslösen |
| `/plugins/reolinkproxy/snapshots/<kamera>.jpg` | Letztes Snapshot-Bild |
| `/plugins/reolinkproxy/event.cgi?camera=<kamera>&type=<event>&value=<wert>` | Event setzen und optional UDP senden |

## Snapshot API

```text
/plugins/reolinkproxy/snapshot.cgi?camera=<kamera>&debug=1
```

Antwort ist JSON mit Status, Snapshot-URL und optional Debug-Informationen.

Optionale Parameter:

- `profile=sub|main` — Profilwahl (Standard: erst `sub`, dann `main`, sofern nicht gesetzt).
- `timeout=<Sekunden>` — Capture-Timeout (Standard aus den Einstellungen).
- `async=1` — sofort antworten (`202`) und das Ergebnis per MQTT/UDP (`snapshot_ok`) publizieren; für Loxone Virtual Outputs vorgesehen.
- `debug=1` — Versuchsdetails (`attempts`) in der JSON-Antwort.

Pro Kamera läuft nur ein Capture gleichzeitig; parallele Anfragen erhalten `409`.

## Event API

```text
/plugins/reolinkproxy/event.cgi?camera=<kamera>&type=motion&value=1
```

Events werden intern gespeichert und können per UDP ausgegeben werden.
Optionale Parameter: `reset_after=<Sekunden>` setzt den Wert nach Ablauf
automatisch wieder auf `0`; `token=<wert>` wird geprüft, wenn ein
`event_token` in den Einstellungen gesetzt ist. `?help` liefert Beispiele.
Statt `type` wird auch `event` akzeptiert; Werte kommen alternativ per
JSON-Body (`camera`, `type`/`event`, `value`).


## Video und Loxone-Textstatus

| Endpunkt | Bedeutung |
|---|---|
| `/plugins/reolinkproxy/status.cgi?loxone` | Textbasierte HTTP-Werte für Loxone-Befehlserkennung |
| `http://<LOXBERRY>:8090/stream/<KameraName>.mjpg` | Bedarfsgesteuerter MJPEG-Livestream, wenn aktiviert |
| `/plugins/reolinkproxy/snapshots/<KameraName>.jpg` | Zuletzt gespeichertes JPEG, sofern vorhanden |
| `rtsp://<LOXBERRY>:8554/<KameraName>/stream_main` | RTSP-Hauptstream |
| `rtsp://<LOXBERRY>:8554/<KameraName>/stream_sub` | RTSP-Substream |

`?detail` bleibt JSON und ist **nicht** der Endpunkt für die exportierten HTTP-Erkennungsmuster.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Entwicklung und Release

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Binaries aktualisieren

```bash
sha256sum binaries/reolinkproxy-linux-amd64 > binaries/reolinkproxy-linux-amd64.sha256
sha256sum binaries/reolinkproxy-linux-arm64 > binaries/reolinkproxy-linux-arm64.sha256
sha256sum binaries/reolinkproxy-linux-armv7 > binaries/reolinkproxy-linux-armv7.sha256
```

## Release-Dateien

- `release.cfg`
- `prerelease.cfg`
- Plugin-ZIP als GitHub Release Asset

## Testmatrix

| Bereich | Test |
|---|---|
| Installation | Plugin-ZIP installieren |
| Setup Guard | Dienst ohne Kamera gestoppt |
| Sprache | Deutsch/Englisch über LoxBerry und `lang=` |
| Logging | SDK-Sessions im Log-Manager prüfen; Log-Level-Filterung testen |
| Binary | Architektur und Binary prüfen |
| Dienst | Service mit gültiger Kamera starten |
| Snapshot | `snapshot.cgi` erzeugt JPEG |
| MQTT | Topics und Subscriptions prüfen |
| Loxone | Export in Loxone Config importieren |


## Logging-Konventionen

Neue Log-Schreiber über die SDKs kapseln (`RP::logmsg` in Perl, `LBLog` in
Python, Bash-SDK in Shell): `LOGSTART` ist Pflicht für die Registrierung im
Log-Manager, `package` explizit auf `reolinkproxy` setzen, `LOGEND` nicht
vergessen, Datei-Fallback beibehalten. Feste Dateien nur für Service-/
Installations-Skripte in das gemeinsame `reolinkproxy.log`. Details:
[Logging](LOGGING.md).

## Video- und Loxone-Regressionstests

Vor einem Release: `main` und `sub` mit `ffprobe`/VLC testen; MJPEG bei 100 % und reduzierter Skalierung prüfen; Streamstart/-stopp und Akku-Timeout beobachten; Export mit 1, 2, 3 und 5 Kameras erzeugen; eindeutige Loxone-Objektkennungen, HTTP `?loxone`, MQTT/UDP und Snapshot-Befehle prüfen. Ein strukturell valides XML ersetzt keinen Importtest in Loxone Config.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

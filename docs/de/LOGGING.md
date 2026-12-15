<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Logging und Logs-Tab

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Logs-Tab in der WebUI

Der Tab **Logs** bettet den LoxBerry Log-Manager direkt in die Plugin-Seite ein
(`LoxBerry::Web::loglist_html()`, unterstützt LoxBerry v3 und v4). Darunter folgt
eine kurze Fallback-Liste der festen Logdateien für Komponenten, die weiterhin
in eine Datei schreiben (siehe unten).

## Prinzip: eine Session pro Lauf

Jede Komponente schreibt eine eigene Session mit Zeitstempel-Datei
`<Zeitstempel>_<Gruppe>.log` unter `/opt/loxberry/log/plugins/reolinkproxy/`,
die in der LoxBerry-Logdatenbank registriert ist und im Manager gruppiert
nach Name erscheint (z. B. `Export_loxone`, `Generate_env`). Der angezeigte Titel
ist die `LOGSTART`-Meldung der Session (inkl. Prozessnummer).

Konsequenzen:

- Erscheint eine Gruppe im Manager nicht, ist die Komponente seit dem Update
  noch nicht gelaufen. Einfach die zugehörige Aktion auslösen
  (z. B. Snapshot anfordern, Kamera prüfen, Einstellungen speichern & neu starten).
- Mehrere Zeilen derselben Gruppe sind **keine Duplikate**, sondern die Läufe
  der Komponente. Loxberry bereinigt alte Sessions automatisch.

## Log-Level

In `plugin.cfg` ist `CUSTOM_LOGLEVELS=true` gesetzt: Der Level wird im
Log-Manager (Dropdown über der Liste) gewählt — `Aus`, `Fehler`, `Warnungen`,
`Informationen`, `Debug`. Standard nach Neuinstallation ist `Fehler`.

Die SDKs verwerfen Meldungen unterhalb des gewählten Levels. Bei Level `Fehler`
besteht eine Session daher fast nur aus dem Start-/End-Banner (ca. 438 Byte) —
für die Diagnose `Informationen` oder `Debug` wählen. Im Code wird bewusst
nicht gefiltert (Loxberry-Empfehlung); die Filterung übernimmt das SDK.

## Zuordnung: Komponente → Log

| Komponente | Mechanismus | Gruppenname / Datei |
|---|---|---|
| Perl-Skripte und WebUI (`check_camera.pl`, `discovery.pl`, `export_loxone.pl`, `generate_env.pl`, `mqtt_publish.pl`, `uid_check.pl`, `udp_send.pl`, `snapshot.cgi`, `event.cgi`, WebUI-Fehler) | `RP::logmsg` → `LoxBerry::Log` (Session, mit `package=reolinkproxy`, `LOGSTART`/`LOGEND`); Fallback-Dateilog ohne SDK | `check_camera`, `discovery`, `export_loxone`, `generate_env`, `mqtt_publish`, `snapshot_cgi`, `event_cgi`, `udp`, `uid_check`, `webui` |
| Python (`video_gateway.py`, `mqtt_subscriptions_update.py`) | `loxberry.log.LBLog` ab LoxBerry v4; unter v3 Fallback auf feste Datei | `video_gateway` / `mqtt_subscriptions` bzw. `video_gateway.log` / `mqtt_subscriptions.log` |
| Bash (`mqtt_apply_config.sh`, `mqtt_gateway_control.sh`) | `loxberry_log.sh`-SDK, lazy initialisiert; Fallback feste Datei | `mqtt_config` / `mqtt_gateway_control` |
| Service-/Installations-Skripte (`ensure_binary.sh`, `install_binary.sh`, `reolinkproxy_service.sh`, `postroot.sh`) | **Gemeinsame feste Datei** mit Herkunfts-Prefix (`[binary]`, `[install]`, `[service]`, `[upgrade]`) | `reolinkproxy.log` |

Die letzten Skripte laufen bei jedem Servicestart bzw. zur Installation und
müssen ausfallsicher bleiben; SDK-Sessions würden dort Fluten erzeugen. Alles
außerhalb des Managers ist über die Fallback-Liste unter dem Manager erreichbar
(und systemweit im Core-Log-Manager unter „More Logfiles“).

Frühere Einzeldaten (`export_loxone.log`, `binary.log`, `upgrade.log` usw.)
werden nicht mehr beschrieben und in der Fallback-Liste ausgeblendet; sie
bleiben zur Referenz auf der Platte liegen.

## Hinweise

- **Manager leer?** Zuerst eine Aktion der Komponente auslösen.
- **Sessions fast leer?** Log-Level im Manager anheben.
- **LoxBerry 4.0.0.14 / 4.0.0.15:** Bekannte Core-Regression bei `logfile.cgi`
  (Apache `AH01797` / Symlink-Ablehnung) kann das Öffnen einzelner Logs
  verhindern. Loxberry auf eine aktuelle 4.0.1.x-Version aktualisieren;
  das Einbetten des Managers ist davon nicht betroffen.
- Diagnoseausgaben der CLI-Skripte (z. B. `Usage: …`) bleiben bewusst Englisch
  und sind keine UI-Texte; die WebUI selbst ist vollständig DE/EN über die
  Sprachdateien in `templates/lang/`.

## Für Entwickler

Neue Log-Schreiber bitte über die SDKs kapseln (`RP::logmsg` in Perl,
`LBLog` in Python, Bash-SDK in Shell):

- `LOGSTART` ist Pflicht — erst damit wird die Session in der Logdatenbank
  registriert und im Manager sichtbar; ein Level-Aufruf allein genügt nicht.
- `package` explizit setzen (`reolinkproxy`), da `$lbpplugindir` nicht in
  jedem CLI-Kontext befüllt ist.
- `LOGEND` am Ende der Session nicht vergessen.
- Fallback auf feste Dateien beibehalten, damit das Plugin auch ohne
  SDK-Verfügbarkeit (z. B. LoxBerry v3 bei Python) lauffähig bleibt.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

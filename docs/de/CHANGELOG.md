<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="96" height="96">
</p>

## Changelog

[Installation](INSTALLATION.md) · [Konfiguration](KONFIGURATION.md) · [Kameras](KAMERAS.md) · [MQTT/UDP](MQTT_UDP.md) · [Loxone](LOXONE.md) · [Endpunkte/API](ENDPUNKTE.md) · [Statuswerte](STATUSWERTE.md) · [Struktur](STRUKTUR.md) · [Binaries](BINARIES.md) · [Systemd](SYSTEMD.md) · [Tests](TESTS.md) · [Logging](LOGGING.md) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

---

## Stand Dezember 2026 (0.7.1-beta2)

- **WebUI-Sprachen vollständig DE/EN**: Navigation, Seitentitel (`lbheader`) und
  JavaScript-Texte der Kamera-Prüfung kommen jetzt aus den Sprachdateien
  (`templates/lang/`); keine hartkodierten UI-Texte mehr.
- **Logging überarbeitet** (Details: [Logging](LOGGING.md)):
  - Zentrales SDK-Logging in Perl (`RP::logmsg` → `LoxBerry::Log`, Session pro
    Lauf mit `LOGSTART`/`LOGEND`, automatisches Level-Mapping), Python
    (`LBLog` ab LoxBerry v4, Datei-Fallback unter v3) und Bash
    (`loxberry_log.sh` in den MQTT-Steuerskripten).
  - Der Tab **Logs** bettet den LoxBerry Log-Manager ein
    (`LoxBerry::Web::loglist_html()`); der Log-Level ist dort einstellbar
    (`CUSTOM_LOGLEVELS=true`).
  - Service-/Installations-Skripte schreiben in ein gemeinsames Log
    (`reolinkproxy.log` mit `[binary]`/`[install]`/`[service]`/`[upgrade]`);
    nicht mehr wachsende Alt-Logdateien werden in der Fallback-Liste
    ausgeblendet.
- Kompatibel mit **LoxBerry v3 und v4**.

## Dokumentationsstand

Diese Dokumentation beschreibt den aktuellen Funktionsumfang des Plugins neutral, ohne versionsbezogene Änderungsbeschreibung.

Beschriebene Hauptbereiche:

- Reolink UID-/WLAN-Kameras ohne Reolink Hub
- Reolink PoE-/IP-Kameras
- RTSP-/ONVIF-Proxy
- MQTT und UDP
- Loxone Config Export
- Snapshot- und Status-Endpunkte
- Setup Guard und systemd-Dienst
- MQTT-Gateway-Reload mit Prozessbereinigung
- Logging mit SDK-Sessions und eingebettetem Log-Manager ([Logging](LOGGING.md))

## Dokumentierter Funktionsumfang

Die Dokumentation umfasst RTSP Main/Sub mit VLC-Beispielen, MJPEG mit prozentualer Skalierung, bedarfsgesteuerte FFmpeg-Verarbeitung, Snapshot, MQTT/UDP, Akku-Lifecycle, Loxone-Demo und die HTTP-Textschnittstelle `?loxone`. Versionshistorie und Release-Details stehen in den GitHub Releases.

---

[Zurück](README.md)

<p align="center">
  <img src="../assets/reolinkproxy-logo.svg" alt="Reolink Proxy Logo" width="24" height="24"><br>
  <strong>Reolink Proxy</strong><br>
  Loxone · LoxBerry · Reolink Proxy
</p>

# xtreme house 1L

[English](README.md) · **Deutsch**

![xtreme house](brand/logo.png)

Eigene Firmware für den Shelly 1L (ESP8266): ein Relais, zwei Eingänge, Temperaturfühler. Läuft mit und ohne Neutralleiter.
Weboberfläche, Update und Sicherung stammen aus [xtreme-house-core](https://github.com/dr-apple/xtreme-house-core) und sehen aus wie bei allen xtreme-house-Modulen.

## Funktionen

- **1 Relais** mit den Gewerken der anderen Module, dazu Impuls (Summer) und Zeitschalter
- **2 Eingänge** als Schalter, Taster oder Taster mehrfach. Beide schalten das Relais direkt im Gerät, auch ohne WLAN, oder melden sich nur bei Home Assistant
- **Zeitschaltuhr** mit 16 Schaltzeiten je Wochentag, läuft im Gerät auch ohne Home Assistant, siehe [unten](#zeitschaltuhr)
- **Ventile** schließen nach einer festen Höchstzeit von selbst, siehe [unten](#ventile)
- **Schutz** gegen Übertemperatur, Grenze einstellbar
- Der Relaiszustand übersteht Neustart und Stromausfall
- MQTT-Discovery, Raum wird als Bereich übergeben
- Weboberfläche auf Deutsch und Englisch, hell und dunkel, optional mit Passwort
- Im Netzwerk unter dem Gerätenamen erreichbar, z. B. `http://kueche-licht.local`, ohne Namen unter `http://xh1l-<id>.local` (ab 0.1.1)
- Sicherung der Einstellungen, Zugangsdaten verschlüsselt

> **Stand 0.1.1.** Am Shelly 1L geprüft, auch mit echtem Taster, noch nicht mit angeschlossener Last oder ohne Neutralleiter. Alle Testfälle: [Testmatrix](docs/testmatrix.md).

Der Shelly 1L misst keine Leistung, deshalb gibt es hier weder Verbrauch noch Überlastschutz.

## Installation

**Achtung: Die serielle Leiste des Shelly 1L führt Netzspannung, sobald das Gerät am Netz hängt. Zum Flashen immer vollständig vom Netz trennen.**

Nötig ist ein serieller USB-Adapter mit 3,3 V, GPIO0 liegt beim Einschalten an GND. Flashen im Browser mit dem [Webinstaller](https://dr-apple.github.io/xtreme-house-1l/) (Chrome oder Edge) oder auf der Kommandozeile:

```bash
esptool --chip esp8266 write_flash --flash_size 2MB --flash_mode dout 0x0 xh1l.bin
```

Spätere Updates laufen über die Weboberfläche oder in Home Assistant mit der Integration [xtreme house](https://github.com/dr-apple/xtreme-house-integration) ab 0.1.55.

## Weboberfläche

![Steuerung](docs/images/web-steuerung.jpg)

*Einstellungen → Konfiguration*:

![Konfiguration](docs/images/web-konfiguration.jpg)

## Erste Inbetriebnahme

1. Ohne WLAN öffnet das Gerät nach 30 s das offene Setup-Netz `XH1L-Setup` (ohne Passwort). Es schaltet sich ab, sobald ein WLAN verbunden ist.
2. `http://192.168.4.1` öffnen und unter *Einstellungen → Netzwerk* WLAN und MQTT eintragen. *WLAN suchen* zeigt die Netze in der Nähe, antippen übernimmt den Namen.

**WLAN zurücksetzen:** Fünfmal kurz hintereinander den Strom aus- und einschalten (jeweils unter 10 s). Nur die WLAN-Daten werden gelöscht.

**WLAN nicht wiedergefunden:** Findet das Modul 10 Minuten lang nicht ins WLAN zurück, startet es von selbst neu, aber nur solange das Relais aus ist. Ist jemand mit dem Setup-Netz verbunden, wartet es. Uhrzeit und Zeitplan laufen über den Neustart weiter.

**Ohne Neutralleiter** fließt der Strom für den Shelly durch die Lampe. Für die kleinste Last und den Bypass gelten die Angaben von Shelly. Reicht die Last nicht, startet das Gerät ständig neu. Das WLAN läuft deshalb im Sparmodus, die Weboberfläche antwortet dadurch etwas langsamer.

## Eingänge

| Art | Verhalten |
|---|---|
| Schalter | jede Änderung schaltet um |
| Taster | schaltet beim Drücken um |
| Taster mehrfach | einzeln schaltet um; doppelt, dreifach und lang gehen an Home Assistant |

Beide Eingänge schalten dasselbe Relais, zwei Schalter arbeiten also wie eine Wechselschaltung. Mit *Schaltet: nur Home Assistant* meldet der Eingang alles an Home Assistant und schaltet nichts selbst.

## Zeitschaltuhr

Der Reiter *Zeitplan* hat bis zu 16 Schaltzeiten mit Uhrzeit, Wochentagen und Aktion (an oder aus). Einzelne Zeiten oder die ganze Zeitschaltuhr lassen sich pausieren.

- Der Plan liegt im Gerät und läuft auch ohne Home Assistant, MQTT und WLAN. Sommer- und Winterzeit stellt es selbst um
- Die Uhrzeit kommt aus dem Netz. Nach einem Stromausfall schaltet der Plan erst wieder, wenn das Gerät sie einmal geholt hat. Verpasstes holt es nicht nach
- Nach einer Schutzabschaltung schaltet der Plan nichts ein
- In Home Assistant: Schalter *Zeitschaltuhr* und Sensor *Nächste Schaltung*. Bearbeiten lässt sich der Plan dort mit der Integration: Gerät öffnen → *Besuchen*

## Ventile

Mit dem Gewerk *Ventil* schließt das Relais spätestens nach der eingestellten Zeit, 1 bis 1440 Minuten, voreingestellt sind 30.

- Die Abschaltung läuft im Gerät und braucht weder WLAN noch MQTT, Home Assistant oder die Uhrzeit
- Die Zeit zählt ab dem Öffnen. Ein weiterer Befehl zum Öffnen verlängert sie nicht
- Nach einem Neustart oder Stromausfall bleibt das Ventil zu, auch mit *Einschaltverhalten → An* oder *Letzter Zustand*

Gegen ein klemmendes Relais oder Ventil hilft die Abschaltung nicht. Nimm für Wasser ein stromlos geschlossenes Ventil und zusätzlich einen Wassersensor.

## Schutz

Über der eingestellten Temperatur (Standard 80 °C) geht das Relais aus und bleibt gesperrt, bis das Gerät 10 °C kühler ist. Der Fühler misst erst ab etwa 16 °C, darunter bleibt der Wert leer.

**Status-LED:** aus = alles in Ordnung, schnelles Blinken = kein WLAN, langsames Blinken = kein MQTT, dauerhaft an = Schutz hat abgeschaltet.

## Home Assistant

Das Gerät erscheint über MQTT-Discovery als ein Gerät mit Relais, beiden Eingängen und Einstellungen. Taster verknüpfst du mit der Integration [xtreme house](https://github.com/dr-apple/xtreme-house-integration) ab 0.1.55. Den Raum übernimmt Home Assistant nur beim ersten Anlegen, später dort am Gerät ändern.

| Topic | Inhalt |
|---|---|
| `xh1l_<id>/ch01/state`, `…/set` | Relais `ON`/`OFF` |
| `xh1l_<id>/meas/state` | Temperatur `t` in °C und WLAN-Signal `rssi` in dBm als JSON, alle 30 s |
| `xh1l_<id>/plan/state`, `…/plan/set` | Zeitplan als JSON, siehe `week_plan.h` in xtreme-house-core |
| `xh1l_<id>/plan_on/set` | Zeitschaltuhr `ON`/`OFF` |
| `xh1l_<id>/plan_next/state` | Nächste Schaltung als Text |
| `xh1l_<id>_in/ch01/state` | Eingang `ON`/`OFF` (`ch01`, `ch02`; gekoppelt nur mit „Taster mehrfach“) |
| `xh1l_<id>_in/ch01/event/<geste>` | `single`, `double`, `triple`, `long` |
| `xh1l_<id>_in/event` | alle Gesten als JSON |
| `xh1l_<id>/availability` | `online` oder `offline` |

## HTTP-API

| Endpunkt | Methode | Zweck |
|---|---|---|
| `/api/state` | GET | Zustand, Temperatur, Eingänge |
| `/api/relay?ch=1&v=1` | POST | Relais schalten |
| `/api/input?ch=1&v=1` | POST | Eingang simulieren: `1`, `0`, `x` beendet |
| `/api/plan` | GET / POST | Zeitplan |
| `/api/config`, `/api/network` | GET / POST, POST | Einstellungen, WLAN und MQTT |
| `/api/export`, `/api/import` | POST | Sicherung |
| `/api/update?md5=…` | POST | Firmware hochladen, die Prüfsumme ist optional |
| `/api/reboot`, `/api/factory?ok=ja` | POST | Neustart, Werkseinstellungen |

## Entwicklung

- `pio run -e release` baut die Firmware zum Verteilen, sie enthält nie Zugangsdaten.
- `pio run -e local` übernimmt Startwerte aus `src/secrets.h` (Vorlage: `src/secrets.h.example`). Diesen Bau nicht weitergeben.
- `pio run -e sim` ist nur zum Testen: Die Temperatur lässt sich über `/api/sim?t=85` simulieren.
- Logik am Rechner prüfen: `c++ -std=c++17 test/test_logic.cpp -o t && ./t`, ebenso `test/test_wifi.cpp`.

## Lizenz

Privat frei nutzbar, kommerzielle Nutzung nur mit Zustimmung. Siehe [LICENSE](LICENSE). Das Logo ist davon ausgenommen.

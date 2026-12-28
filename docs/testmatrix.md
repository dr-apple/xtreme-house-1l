# Testmatrix xtreme house 1L

**Stand 27.12.2026, Version 0.1.0:** 38 Fälle am Shelly 1L geprüft, alle bestanden. Tastendrücke kamen über die Testeingabe der Firmware (`/api/input`), die Übertemperatur aus dem Testbau `sim`.

**28.12.2026, Version 0.1.1:** echter Taster an der Klemme schaltet das Relais. Update von 0.1.0 per WLAN, Einstellungen und Zeitplan bleiben erhalten.

Noch offen: echter Schalter an den Klemmen, angeschlossene Last, Betrieb ohne Neutralleiter, WLAN-Reset durch fünfmal Aus- und Einschalten.

| Bereich | Geprüft |
|---|---|
| Relais | an, aus, ungültiger Kanal und Rollladen-Befehl abgelehnt |
| Eingänge 1 und 2 | Schalter, Taster, Taster mehrfach (einzeln schaltet, doppelt und lang nicht), nur Home Assistant, Aus |
| Gewerke | Summer 1,5 s, Rollladen-Gewerk abgelehnt |
| Ventil | Restzeit, schließt nach 60 s trotz weiterem Einschaltbefehl, bleibt nach Neustart zu |
| Einschaltverhalten | Ein, Aus, letzter Zustand (an und aus) |
| Zeitschaltuhr | speichern, ungültiger Kanal abgelehnt, schaltet zur Minute |
| Übertemperatur | aus bei 85 °C, bei 75 °C noch gesperrt, bei 69 °C wieder frei |
| Sicherung | Export und Import offen und verschlüsselt, falsches Passwort und fremde Sicherung abgelehnt |
| Firmware | Update über die Weboberfläche, Einstellungen bleiben, Werkseinstellungen |

Am 2.5-Testgerät mit gleichem Code zusätzlich geprüft: falsche Prüfsumme und abgebrochener Upload.

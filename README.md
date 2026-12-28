# xtreme house 1L

**English** · [Deutsch](README.de.md)

![xtreme house](brand/logo.png)

Custom firmware for the Shelly 1L (ESP8266): one relay, two inputs, temperature sensor. Works with and without a neutral wire.
Web interface, update and backup come from [xtreme-house-core](https://github.com/dr-apple/xtreme-house-core) and look the same as on all xtreme house modules.

## Features

- **1 relay** with the same types as the other modules, plus pulse (buzzer) and timer
- **2 inputs** as switch, button or multi button. Both switch the relay directly in the device, even without Wi-Fi, or only report to Home Assistant
- **Schedule** with 16 switching times per weekday, runs in the device even without Home Assistant, see [below](#schedule)
- **Valves** close by themselves after a fixed maximum time, see [below](#valves)
- **Protection** against overheating, adjustable limit
- The relay state survives restarts and power failures
- MQTT discovery, the room is passed on as area
- Web interface in German and English, light and dark, optional password
- Reachable in the network by its device name, e.g. `http://kitchen-light.local`, without a name at `http://xh1l-<id>.local` (from 0.1.1)
- Backup of the settings, credentials encrypted

> **Status 0.1.1.** Tested on the Shelly 1L, including a real button, not yet with a connected load or without a neutral wire. All test cases: [test matrix](docs/testmatrix.md) (German).

The Shelly 1L does not measure power, so there is no consumption and no overload protection.

## Installation

**Warning: the serial header of the Shelly 1L carries mains voltage as soon as the device is connected to mains. Always disconnect it completely before flashing.**

You need a 3.3 V USB serial adapter, with GPIO0 pulled to GND at power-on. Flash in the browser with the [web installer](https://dr-apple.github.io/xtreme-house-1l/) (Chrome or Edge) or on the command line:

```bash
esptool --chip esp8266 write_flash --flash_size 2MB --flash_mode dout 0x0 xh1l.bin
```

Later updates run through the web interface or in Home Assistant with the [xtreme house](https://github.com/dr-apple/xtreme-house-integration) integration 0.1.55 or later.

## Web interface

![Control](docs/images/web-steuerung.jpg)

*Settings → Configuration*:

![Configuration](docs/images/web-konfiguration.jpg)

## First start

1. Without Wi-Fi the device opens the open setup network `XH1L-Setup` (no password) after 30 s. It switches off as soon as a Wi-Fi is connected.
2. Open `http://192.168.4.1` and enter Wi-Fi and MQTT under *Settings → Network*. *Search Wi-Fi* lists nearby networks, tap one to use its name.

**Reset Wi-Fi:** switch the power off and on five times in a row (each time under 10 s). Only the Wi-Fi data is deleted.

**Wi-Fi not found again:** if the module cannot get back into the Wi-Fi for 10 minutes, it restarts by itself, but only while the relay is off. It waits while someone is connected to the setup network. Time and schedule continue across the restart.

**Without a neutral wire** the current for the Shelly flows through the lamp. Shelly's specifications for the minimum load and the bypass apply. If the load is too small, the device keeps restarting. Wi-Fi therefore runs in power-save mode, which makes the web interface respond a little slower.

## Inputs

| Type | Behaviour |
|---|---|
| Switch | every change toggles |
| Button | toggles when pressed |
| Multi button | single toggles; double, triple and long go to Home Assistant |

Both inputs control the same relay, so two switches work like a two-way circuit. With *Controls: Home Assistant only* the input reports everything to Home Assistant and switches nothing itself.

## Schedule

The *Schedule* tab holds up to 16 switching times with time, weekdays and action (on or off). Single times or the whole schedule can be paused.

- The plan is stored in the device and runs without Home Assistant, MQTT and Wi-Fi. It handles daylight saving time itself
- The time comes from the network. After a power failure the plan only resumes once the device has fetched it. Missed times are not made up for
- After a protective shutdown the plan switches nothing on
- In Home Assistant: switch *Zeitschaltuhr* and sensor *Nächste Schaltung*. Edit the plan there with the integration: open the device → *Visit*

## Valves

With the type *Valve* the relay closes after the set time at the latest, 1 to 1440 minutes, 30 by default.

- This runs in the device and needs neither Wi-Fi, MQTT, Home Assistant nor the time of day
- The time counts from opening. Another open command does not extend it
- After a restart or power failure the valve stays closed, even with *Power-on behaviour → On* or *Last state*

This does not help against a stuck relay or valve. For water, use a normally closed valve and an additional water sensor.

## Protection

Above the set temperature (80 °C by default) the relay switches off and stays locked until the device is 10 °C cooler. The sensor only measures from about 16 °C, below that the value stays empty.

**Status LED:** off = all fine, fast blinking = no Wi-Fi, slow blinking = no MQTT, steady on = protection has switched off.

## Home Assistant

The device appears through MQTT discovery as one device with relay, both inputs and settings. Link buttons with the [xtreme house](https://github.com/dr-apple/xtreme-house-integration) integration 0.1.55 or later. Home Assistant only takes over the room when the device is first created, change it there on the device later.

| Topic | Content |
|---|---|
| `xh1l_<id>/ch01/state`, `…/set` | relay `ON`/`OFF` |
| `xh1l_<id>/meas/state` | temperature `t` in °C and Wi-Fi signal `rssi` in dBm as JSON, every 30 s |
| `xh1l_<id>/plan/state`, `…/plan/set` | schedule as JSON, see `week_plan.h` in xtreme-house-core |
| `xh1l_<id>/plan_on/set` | schedule `ON`/`OFF` |
| `xh1l_<id>/plan_next/state` | next switching time as text |
| `xh1l_<id>_in/ch01/state` | input `ON`/`OFF` (`ch01`, `ch02`; while linked only with multi button) |
| `xh1l_<id>_in/ch01/event/<gesture>` | `single`, `double`, `triple`, `long` |
| `xh1l_<id>_in/event` | all gestures as JSON |
| `xh1l_<id>/availability` | `online` or `offline` |

## HTTP API

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/state` | GET | state, temperature, inputs |
| `/api/relay?ch=1&v=1` | POST | switch the relay |
| `/api/input?ch=1&v=1` | POST | simulate an input: `1`, `0`, `x` ends it |
| `/api/plan` | GET / POST | schedule |
| `/api/config`, `/api/network` | GET / POST, POST | settings, Wi-Fi and MQTT |
| `/api/export`, `/api/import` | POST | backup |
| `/api/update?md5=…` | POST | upload firmware, the checksum is optional |
| `/api/reboot`, `/api/factory?ok=ja` | POST | restart, factory reset |

## Development

- `pio run -e release` builds the firmware for distribution, it never contains credentials.
- `pio run -e local` takes start values from `src/secrets.h` (template: `src/secrets.h.example`). Do not share this build.
- `pio run -e sim` is for testing only: the temperature can be simulated through `/api/sim?t=85`.
- Check the logic on a computer: `c++ -std=c++17 test/test_logic.cpp -o t && ./t`, likewise `test/test_wifi.cpp`.

## License

Free for private use, commercial use only with permission. See [LICENSE](LICENSE). The logo is excluded.

![The tracker case, closed and open](docs/hero.png)

# DIY Find My tracker

**A homemade AirTag-style tracker for about €8.** Put it in a bag or on a bike, and passing iPhones report where it is through Apple's Find My network. You see it on a map in [Home Assistant](https://www.home-assistant.io), and at home it can even tell you which room it's near.

- **No GPS, SIM or Wi-Fi.** It only sends short Bluetooth signals.
- **Lasts about 2–4 months** on three AA batteries, or up to about a year with the board's power light removed.
- **Simple parts:** an ESP32-C3 board, a battery holder and a 3D-printed case.

> [!IMPORTANT]
> Use it only for your own things, never to track a person. iPhones warn people when an unknown tracker travels with them. This project isn't affiliated with Apple. It uses the Find My format published by [OpenHaystack](https://github.com/seemoo-lab/openhaystack).

## How it works

```mermaid
flowchart LR
  T[Tracker] -- Bluetooth --> P[Passing iPhones]
  P -- encrypted location --> A[Apple]
  A --> H[Home Assistant]
  T -- at home --> R[Room sensors]
  R --> H
```

1. The tracker sends a short Bluetooth signal every two seconds.
2. A passing iPhone hears it and uploads its own location, encrypted so that only you can read it.
3. Home Assistant collects and decrypts the reports.
4. At home, small ESPHome boards can listen too and show the nearest room.

## The case

It's designed in OpenSCAD and prints flat without supports. The STL and ready-to-print files are in [`case/`](case/).

## Build one

1. **Print** the two case parts.
2. **Solder** the battery holder and three small parts to the board.
3. **Flash** it with one script, which also makes its private keys.
4. **Add** it to Home Assistant.

- **[Beginner's guide](docs/BUILD_GUIDE.md)**: every step in plain language
- **[Setup and reference](docs/SETUP.md)**: parts, wiring, room detection, settings and troubleshooting

## Credits and license

- [OpenHaystack](https://github.com/seemoo-lab/openhaystack) (SEEMOO Lab, TU Darmstadt): the research and protocol this builds on.
- [go-haystack](https://github.com/hybridgroup/go-haystack): key generation and scanning.
- [FindMy.py](https://github.com/malmeloo/FindMy.py) and [hass-FindMy](https://github.com/malmeloo/hass-FindMy): fetching and decrypting reports into Home Assistant.
- [ESPHome](https://esphome.io) Bluetooth proxies and [ESP-IDF](https://github.com/espressif/esp-idf).

The firmware, tools, integration and case in this repository are released under the
[MIT License](LICENSE). "Apple", "AirTag" and "Find My" are trademarks of Apple Inc.;
this project is not affiliated with or endorsed by Apple.

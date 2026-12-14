# METAR Mini XL

**A compact, Wi-Fi-connected aviation weather display for the XIITIA-branded 4.0-inch ESP32 display.**

METAR Mini XL cycles through your selected airports, presenting current reported weather in a readable, color-coded format. Configure it from a phone or computer without editing firmware.

![METAR Mini XL in its case showing the enlarged airport banner and spaced runway row](docs/installer-xl/case.jpg)

[IFR display example](Images/METAR_Mini_IFR.jpg) · [4-inch case on Printables](https://www.printables.com/model/1957007-portrait-desktop-case-for-40-cyd-metar-mini-xl-wea)

## Features

- Up to 20 rotation slots, including repeated airports. Automatic rotation every 3–30 seconds (default 5).
- Color-coded flight categories: VFR green, MVFR blue, IFR red, LIFR magenta.
- Wind, clouds, visibility, altimeter, temperature/dew point, estimated density altitude, reported weather and runway identifiers.
- Automatic runway lookup, filtering and manual runway entry; green highlight for the runway end with the greatest calculated positive headwind.
- Local clock and local, UTC, or observation-age display; observations older than an hour are highlighted.
- 12/24-hour clock; Fahrenheit or Celsius.
- Touchscreen navigation and password-free local setup portal.
- Manual brightness, configurable backlight fade between airport changes (an XL improvement over the original METAR Mini), display inversion, black or white background, and scheduled screen sleep.
- A completed runway database download is cached even when an airport has no matching OurAirports runway rows, preventing a full download on every boot; the cache refreshes periodically. METAR requests run approximately every five minutes in normal operation.

## Hardware

| Item | Quantity | Notes |
|---|---:|---|
| XIITIA 4.0-inch ESP32 display | 1 | 320 × 480 ST7796S LCD, XPT2046 resistive touch, classic ESP32; this is the board used for testing |
| USB data/power cable | 1 | Match the board's connector |
| 5 V USB power supply | 1 | Regulated; 1 A or greater recommended |
| Compatible enclosure | Optional | [4-inch portrait desktop case on Printables](https://www.printables.com/model/1957007-portrait-desktop-case-for-40-cyd-metar-mini-xl-wea) |

The LCD and touch controller share the SPI bus. The firmware uses the LCDwiki pin assignment and portrait orientation. Similarly equipped boards from other brands may work if their display controller, touch controller, resolution, and pin assignment match, but they have not been independently verified. Check touch calibration and display colors on the actual board. Automatic brightness is not available because the board documentation does not identify a light-sensor pin.

## Installation and operation

For a quick install, use the [METAR Mini XL browser installer](https://bradbbot.github.io/METAR-Mini-XL/installer-xl/) in desktop Chrome or Edge. It may erase saved Wi-Fi credentials and settings; configure the device again after flashing.

Alternatively, follow [Installation and compilation](docs/INSTALLATION.md) to upload with Arduino IDE. On first boot, connect to `METAR-Setup` from your phone (no password), and open `http://192.168.4.1/`. Enter airport IDs, select your Wi-Fi network, enter its password, and choose your preferences. See the [Operating guide](docs/USER_GUIDE.md) for runway settings and touchscreen navigation.

## 3D-printed enclosure

The 4-inch portrait desktop case shown above is available on [Printables](https://www.printables.com/model/1957007-portrait-desktop-case-for-40-cyd-metar-mini-xl-wea). Its files are hosted there and are not redistributed in this repository.

## Data and acknowledgments

- METAR observations: [NOAA Aviation Weather Center](https://aviationweather.gov/data/api/).
- Runway data: [OurAirports](https://ourairports.com/data/).
- Libraries: [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI), [ArduinoJson](https://arduinojson.org/), [XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen), and [Arduino ESP32](https://github.com/espressif/arduino-esp32).
- Original METAR Mini by Ron Earp, with contributions by Chip Flemming and ChatGPT. The 4-inch METAR Mini XL adaptation, project updates, and case design by Brad Baisley, with AI assistance from GitHub Copilot.

## Important aviation and security limitations

METAR Mini XL is an informational desktop display, not certified avionics or a substitute for an official weather briefing, current charts, NOTAMs, ATIS or pilot judgment. Reports may be stale, missing or incorrect. Verify observations and their timestamps independently. Runway highlighting is a wind-only calculation, not an operational runway recommendation. Manual runway headings are approximated from runway numbers (magnetic convention), whereas METAR winds and downloaded headings are true; magnetic variation can affect the result. The software does not account for closures, runway length, surface conditions or aircraft limitations.

The setup access point is unprotected and the firmware does not verify HTTPS server certificates. Use setup only in a trusted setting and do not treat fetched data as authenticated. Wi-Fi credentials are saved on the device.

## Software licensing and commercial use

METAR Mini XL is a free, community-oriented project for aviation enthusiasts, pilots and makers. The project-authored firmware is licensed under the [PolyForm Noncommercial License 1.0.0](https://spdx.org/licenses/PolyForm-Noncommercial-1.0.0.html). See [LICENSE](LICENSE) for the license reference and required notice.

You are welcome to build units for personal use or gifts, and to use, modify and share the firmware subject to the license terms. Commercial manufacture and sale of devices incorporating the firmware are not authorized without separate written permission from the copyright holder. The governing license terms control over this summary.

The software is source-available, not OSI-approved open source. Third-party enclosure and library licenses remain separate.

Required Notice: Copyright 2026 Ron Earp (https://github.com/ronearp/Metar-Mini)

See [release notes](docs/RELEASE_NOTES.md).

# METAR Mini XL v4.9

- Adds an observation-age display option: `OBS x minutes ago`.
- Highlights the observation line when the report is at least 60 minutes old.

# METAR Mini XL v4.8

- Vertically centers the enlarged airport and flight-category text in the existing 64-pixel banner.

# METAR Mini XL v4.7

## Hardware adaptation

- Targets the XIITIA-branded 4.0-inch 320 × 480 ESP32 display with ST7796S LCD and XPT2046 resistive touch.
- Uses the LCDwiki GPIO assignment and shared display/touch HSPI bus.
- Enlarges weather rows, clock text, status messages and setup instructions for the portrait display.
- Reflows the weather rows, runway section, clock and touch zones to use the 320 × 480 panel.
- Adds clear vertical spacing between the weather and runway rows.
- Doubles the 4-inch banner text size and centers it in the existing banner.
- Clears the preceding runway status and progress text before each redraw, adds configurable airport-change fade settings (defaults: 200 ms, dim to 30% of manual brightness), and centers the clock text block in the area below its divider.
- Removes automatic brightness because the board documentation does not identify a light-sensor GPIO.
- Adds a browser installer for the XIITIA-branded 4.0-inch board, tested with desktop Chrome/Edge.
- Caches completed runway lookups with no matching records, preventing a full database download after every restart.

Compiled and tested on the physical board with Arduino ESP32 2.0.17, TFT_eSPI 2.5.43, ArduinoJson 7.4.3, and XPT2046_Touchscreen 1.4.

# METAR Mini v4.6

## New features

- Repeated airports in the 20-slot rotation share weather, runway data, and runway settings.
- Estimated density altitude in feet.
- Manual brightness, automatic brightness using the CYD light sensor, and a daily local-time screen schedule.
- Saved display inversion with live preview. Defaults to Off.
- Black or white display background.

## Fixes

- Five-minute METAR refresh, with a normal interval for valid empty HTTP 204 responses.
- The favored runway end keeps its place when the row fills.
- Automatic Wi-Fi retry after an idle startup setup portal and asynchronous Wi-Fi scanning.
- Buffered runway CSV download over HTTP/1.0, periodic cache refresh, shared airport alias matching, and runway listings when only an approximate magnetic heading is available.
- Improved VFR banner contrast, consistent version labels, and three-digit numeric wind directions.

Original METAR Mini by Ron Earp, with contributions by Chip Flemming and ChatGPT. The 4-inch METAR Mini XL adaptation, project updates, and case design by Brad Baisley, with AI assistance from GitHub Copilot.

## METAR Mini v4.5

- Darker VFR green, black background and white headings.
- Automatic, filtered and manual runway modes; alternate W13/KW13 runway matching.
- Manual runway pairs accepted without entering headings.
- Wind notation changed to `direction @ speed kt`.
- Up to 20 airports, Wi-Fi rescan, manual SSID, saved rotation interval and batched METAR requests.
- Original third-party enclosure and documentation included; preferred Aura enclosure linked only.

The uploaded source was preserved except for the agreed wind-format change. No new compilation or bench test was performed for this package. Verify the reconstructed TFT_eSPI header and compile/upload before tagging a release.

- Project-authored firmware licensed under PolyForm Noncommercial 1.0.0; see the root LICENSE file.

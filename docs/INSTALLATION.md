# Installation and compilation

## 1. Install Arduino IDE

Download from https://www.arduino.cc/en/software. In Preferences, add the ESP32 board manager URL if needed:

`https://espressif.github.io/arduino-esp32/package_esp32_index.json`

In Boards Manager, install **esp32 by Espressif Systems**. Select **ESP32 Dev Module**, not ESP32-S3. Set the flash size to 4 MB and select its serial port. Start with an upload speed of 115200 if unsure.

## 2. Install libraries

In Library Manager install TFT_eSPI by Bodmer, ArduinoJson 7 by Benoit Blanchon (the sketch uses `JsonDocument`), and XPT2046_Touchscreen by Paul Stoffregen. WiFi, HTTPClient, WebServer, DNSServer, Preferences and SPI are provided by the ESP32 core. The v4.7 firmware was compiled and tested with Arduino ESP32 2.0.17, TFT_eSPI 2.5.43, ArduinoJson 7.4.3, and XPT2046_Touchscreen 1.4. Use the default partition scheme for the 4 MB ESP32 Dev Module.

## 3. Configure the display library

Copy `TFT_eSPI/Setup_ST7796_METAR.h` from this repository into the installed TFT_eSPI library's `User_Setups` folder. Open the library's `User_Setup_Select.h`, comment out `#include <User_Setup.h>` and enable only:

```cpp
#include <User_Setups/Setup_ST7796_METAR.h>
```

Back up your previous configuration. Library updates can overwrite this change. This setup was tested on a XIITIA-branded 4.0-inch 320 × 480 ST7796S board using the LCDwiki pin assignment: LCD CS 15, DC 2, SCK 14, MOSI 13, MISO 12, reset tied to ESP32 EN, backlight 27 (active high), and touch CS 33 / IRQ 36. The XPT2046 touchscreen shares the display's HSPI bus. Similarly equipped boards may work if their controller, resolution, and pin assignment match, but have not been independently verified. Do not enable another TFT driver simultaneously.

The sketch initializes the display in the order `init()`, `setRotation(0)`, then the saved inversion setting (Off by default). Rotation 0 is portrait. Touch raw-coordinate calibration values are starting values and may need adjustment for the individual panel.

## 4. Compile and upload with Arduino IDE

Open `firmware/METAR_Mini/METAR_Mini.ino`. Connect the board with a USB data cable. Click Verify, then Upload. Open Serial Monitor at 115200 baud for diagnostics. If upload fails, try another cable/port, lower upload speed, or hold BOOT while the IDE connects and release when upload begins. For a browser-based install, use the [METAR Mini XL installer](https://bradbbot.github.io/METAR-Mini-XL/installer-xl/) in desktop Chrome or Edge; it may erase saved settings.

## 5. First boot

Connect to the setup access point, configure Wi-Fi and airports, then save. Allow time for weather and runway downloads. Use 2.4 GHz Wi-Fi with internet access. No external sensor is required.

## Troubleshooting

- Incorrect colors: try **Invert display** in setup and save when the preview looks right. For a blank or scrambled display, check that the active TFT_eSPI setup selects `ST7796_DRIVER`.
- Touch not responding or misaligned: check the XPT2046 library and shared SPI pin definitions. Touch calibration may vary; use the serial `Touch: x,y` output to verify orientation and adjust raw-coordinate mapping if needed.
- Setup page unavailable: stay connected to METAR-Setup even if the phone reports no internet; open the HTTP address manually.
- No weather: check internet, airport identifier, reporting availability and serial diagnostics.
- No runway: allow database retrieval; use manual mode when data is unavailable.
- Automatic brightness is not available: the LCDwiki pin table does not identify a light-sensor GPIO, so this build only provides manual brightness.
- Power issues: use a suitable USB supply and data cable.

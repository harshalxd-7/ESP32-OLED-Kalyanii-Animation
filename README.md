ESP32 OLED Kalyanii Animation

A monochrome animation project running on an ESP32 with a 128x64 SSD1306 OLED display.

The animation consists of 371 frames stored in PROGMEM and rendered pixel-by-pixel using the Adafruit SSD1306 and Adafruit GFX libraries.

Features

- 128x64 monochrome OLED animation
- 371 animation frames
- ESP32 based
- Frame data stored in PROGMEM
- SPI OLED display
- Arduino IDE compatible

Hardware Required

- ESP32 development board
- 128x64 SSD1306 OLED display (SPI)
- Connecting wires
- USB cable

Libraries Required

Install these libraries using Arduino IDE Library Manager:

- Adafruit GFX Library
- Adafruit SSD1306

Pin Connections

| OLED / SPI | ESP32 GPIO |
|---|---:|
| SCK | 18 |
| MISO | 19 |
| MOSI | 23 |
| DC | 16 |
| RESET | 5 |
| CS | 17 |

Installation

1. Download or clone this repository.
2. Open "Kalyanii.ino" in Arduino IDE.
3. Keep "animation.h" in the same sketch folder.
4. Install Adafruit GFX and Adafruit SSD1306 libraries.
5. Select your ESP32 board.
6. Connect the OLED display according to the pin connections.
7. Upload the sketch.

Files

- "Kalyanii.ino" — Main ESP32 sketch and animation playback logic.
- "animation.h" — Animation frames and timing data.

Credits

Project by Harshal.

YouTube: https://youtube.com/@harshalzgaming

---

If you build or modify this project, feel free to explore and experiment with the code.

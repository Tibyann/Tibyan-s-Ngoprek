# Robo Eyes + Joystick (OLED I2C)

**Board:** Arduino Uno R4 WiFi  
**Status:** Jalan normal

## Komponen & Pinout
| Komponen | Pin Modul | Pin Arduino |
|---|---|---|
| OLED 0.96" I2C | SDA / SCL | A4 / A5 |
| Joystick | VRx / VRy / SW | A0 / A1 / D12 |
| Pushbutton (x4) | Diagonal pins | D5–D8 & GND |

## Library yang Dipakai
- `Adafruit SSD1306`
- `FluxGarage_RoboEyes`
- `Pushbutton` (by Pololu)

## Catatan / Hasil
- Tombol D5–D8 pakai internal pull-up otomatis dari library Pololu.
- ![Hasil di Breadboard](assets/hasil.jpg)

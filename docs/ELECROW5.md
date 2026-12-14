# Elecrow 5.0-inch IPS ESP32-S3, experimental

This profile targets the 800 × 480 Elecrow 5-inch IPS ESP32-S3 panel that was tested in this contribution. The device reports an ESP32-S3-WROOM with 16 MB flash and 8 MB octal PSRAM. The repo profile is experimental: the RGB image has been physically checked with color bars and Tessera has been built with the same display settings, but touch interaction in Tessera still needs hardware acceptance.

## Check the exact variant

The supplied resource pack identifies an `ES3C50P` module. Its specification describes resistive touch and lists GPIO18 as `TP_INT`, while its shipped LVGL demo uses the GT911 I²C controller. The tested unit answered as a GT911 at I²C address `0x5D` on GPIO19/20, so this profile uses that tested GT911 variant and polling. Confirm the actual touch controller on a different board revision before using this profile; this file does not support the resistive XPT2046 variant.

The device's 16 MB flash was verified from the ESP32-S3, and the image boots with an OTA-capable 16 MB partition table. Do not replace this with the fork's older 4 MB `no_ota.csv` partition layout.

## Display and backlight

The manufacturer's Arduino RGB demo, the IO allocation spreadsheet and a physical four-color test agree on this 16-bit RGB mapping:

| Signal | GPIO |
|---|---:|
| DE | 40 |
| HSYNC | 39 |
| VSYNC | 41 |
| PCLK | 42 |
| R0–R4 | 45, 48, 47, 21, 14 |
| G0–G5 | 5, 6, 7, 15, 16, 4 |
| B0–B4 | 8, 3, 46, 9, 1 |
| Backlight PWM | 2 |

The color-bar test showed all four expected bands with `rpi_dpi_rgb`, `color_order: RGB`, `invert_colors: true`, PCLK 13.3 MHz, inverted PCLK, HSYNC 4/12/16 and VSYNC 4/10/10 (pulse/front/back porch). These settings are in the board profile. The pixel clock and porches differ from the separate Mastrolind0 CrowPanel fork profile; that profile did not produce the color bars on the tested unit.

## Touch

The tested GT911 answered at `0x5D`, on I²C SDA GPIO19 and SCL GPIO20. Reset is GPIO38. The manufacturer's GT911 test worked after a power cycle. The production profile polls the controller instead of using an interrupt pin because GPIO0 is the ESP32-S3 BOOT strapping pin and is used as PCLK by one published fork configuration; the resource spreadsheet is inconsistent about the actual panel variant. Verify taps on all corners and controls when this profile is run on the target board.

GPIO19/20 are also USB Serial/JTAG signals on the ESP32-S3, so the profile logs through the CH340 UART0 at 115200 baud. The device's USB port may reset it when opened by a serial tool.

## Test record and limitations

- A standalone ESPHome `rpi_dpi_rgb` color-bar build using the table above produced visible red, green, blue and white bands on the tested panel.
- Tessera on the same display configuration was previously seen white before correcting the timing and sync pins. A Tessera build with the corrected pins/timings compiled; touch polling was subsequently selected because the BOOT-pin interrupt configuration did not provide touch input.
- The full Tessera touch/UI path must be confirmed on the glass before this board should be promoted beyond experimental. No resistive-touch model is claimed by this profile.

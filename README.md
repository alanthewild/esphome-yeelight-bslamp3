# ESPHome for the Yeelight Bedside Lamp D2 (Bslamp3)

A standalone ESPHome configuration for the Xiaomi/Yeelight Bedside Lamp D2
(`yeelink.light.bslamp3`, model YLCT01YL). It replaces the stock firmware and runs
locally, with no cloud.

It uses only ESPHome's built-in components: no external components or remote
packages.

## What works

| Feature | Behaviour |
| --- | --- |
| Light | RGB colour and warm white, dimmable to 1%, in Home Assistant |
| Power button | Toggles the lamp |
| Brightness slider | 7 steps, 1% to 100% |
| Colour slider | Warm white, red, orange, green, cyan, blue, magenta |
| Double knock | Toggles the lamp (two knocks 120 to 600 ms apart) |
| Settings in Home Assistant | Knock Control (on/off), Knock Threshold (default 10) |
| Updates | Over Wi-Fi after the first flash, encrypted with the API key |

Not supported: colour temperature (the white LED is a single warm white). Unlike
the Bedside Lamp 2, the D2's touch panel has no lights of its own.

## Hardware

| Part | Detail |
| --- | --- |
| MCU | ESP32 rev 1.0, single core, 4 MB flash |
| Red / green / blue | GPIO13 / GPIO14 / GPIO5, active-high |
| Warm white | GPIO12, active-high |
| LED power | GPIO33 for all LEDs; white also needs GPIO4 |
| Touch panel | I2C 0x50 (SDA GPIO21, SCL GPIO19), event line GPIO16 |
| Motion sensor | I2C 0x27, ID 0x13, interrupt GPIO23 |

Unlike the Bedside Lamp 2, the colour LEDs are active-high, so the Bedside Lamp 2
light component drives them backwards.

**Touch event**, 6 bytes read from 0x50: `07`, power, left state, left position,
right state, right position. States: 0 idle, 1 touched, 2 held, 3 released.
Positions 1 to 7.

**Motion sensor:** it looks like a MiraMEMS DA21x but has no working tap
detection, so knocks use its motion trigger, set up the way the stock firmware
does it.

**PWM:** 3 kHz made red hum. The LED driver ignores pulses under about 0.6 µs, so
19.5 kHz went dark below about 22%. The config uses 9.75 kHz with a 0.8% minimum.
LED drive is capped at 50%; higher has not been tested.

## Flashing

You need a 3.3 V USB-serial adapter for the first flash only.

1. Open the lamp: two screws, then release the flat-cable clips to free the
   controls board. The debug pads on the main board are, in order: GND, TX, RX,
   GPIO0, small GND. There is no 3.3 V pad.
2. Power the lamp from its own adapter. Connect GND, lamp TX to adapter RX, lamp
   RX to adapter TX. **Do not connect the adapter's VCC.**
3. Hold GPIO0 to GND while plugging the lamp in. Power-cycle it this way before
   every esptool command.
4. Check security is off: `espefuse --port PORT --before no-reset summary` should
   show `FLASH_CRYPT_CNT = 0` and `ABS_DONE_0`/`ABS_DONE_1` false. If not, stop.
5. **Back up the stock firmware**, twice, and compare the hashes:
   ```
   esptool --port PORT --before no-reset --baud 115200 read-flash 0 ALL bslamp3-stock.bin
   ```
   115200 baud is reliable; 460800 dropped data. Keep the backup and the eFuse
   summary private: they can contain your Wi-Fi details and the lamp's device key.
6. Copy `secrets.yaml.example` to `secrets.yaml` and fill it in. Add the config to
   ESPHome, build it, and download the **factory** binary.
7. Flash it:
   ```
   esptool --port PORT --before no-reset --baud 115200 write-flash 0x0 bslamp3-firmware.factory.bin
   ```
8. Disconnect GPIO0, power-cycle, and the lamp joins Wi-Fi. Later changes install
   wirelessly.

To restore the stock firmware, write your backup the same way at `0x0`.

## Configuration

- Change `name` and `friendly_name` at the top, especially with more than one lamp.
- Optional: add `use_address:` under `wifi:` if the lamp is on another subnet from
  ESPHome.
- Knock Threshold: lower is more sensitive. The default is 10. The stock firmware's
  sensitivity is 5, but on furniture that made closing a drawer toggle the lamp.
  To tune it, watch the ESPHome log: each bump logs `Knock`, and a toggle logs
  `Double knock`. Use the lowest value where everyday bumps log nothing.

## Tested on

One lamp, stock firmware 2.1.7.0033, with ESPHome 2026.11.2 and Home Assistant
2026.12. Reports from other D2s are welcome, especially if your pins differ.

## Credits

Hardware notes from the community thread
[Custom firmware ESPHome Xiaomi bedside lamp D2](https://community.home-assistant.io/t/custom-firmware-esphome-xiaomi-bedside-lamp-d2/550880),
in particular mmakaay's teardown and touch protocol work, and his
[Bedside Lamp 2 firmware](https://github.com/mmakaay/esphome-xiaomi_bslamp2).

This configuration was developed with the help of an AI assistant (Claude) and
tested on real hardware.

## Disclaimer

Flashing replaces the manufacturer's firmware and may void your warranty. Back up
first. Use at your own risk.

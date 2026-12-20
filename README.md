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

1. Open the lamp by undoing the four screws. Leave the screws that hold the
   internal boards, and the flat-cable clips, alone: the boards don't need to come
   out. Prop the weighted base of the unit up on something so the cable isn't under strain. 
   The debug pads on the main board are, in order: GND, TX, RX,
   GPIO0, small GND. There is no 3.3 V pad. 
   See mmakaay's [photo of the debug pads](https://community.home-assistant.io/t/custom-firmware-esphome-xiaomi-bedside-lamp-d2/550880) 
   in the community thread (I'll upload my own image shortly).
2. Power the lamp from its own adapter. Connect GND, lamp TX to adapter RX, lamp
   RX to adapter TX. **Do not connect the adapter's VCC.**
3. Hold GPIO0 to GND while plugging the lamp in. Power-cycle it this way before
   every esptool command.
4. Change PORT to your own port in the following commands!
   Check security is off: `espefuse --port PORT --before no-reset summary` should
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
  sensitivity is 5, but on furniture, that made closing a drawer toggle the lamp.
  To tune it, watch the ESPHome log: each bump logs `Knock`, and a toggle logs
  `Double knock`. Use the lowest value where everyday bumps log nothing.

## Notes on the process

Everything below was worked out on the lamp itself, with ESPHome's own logging
and Home Assistant. No logic analyser or other test equipment was needed after
the first serial flash.

**Approach.** Each step was a small ESPHome build, installed over Wi-Fi, that
exposed one unknown in Home Assistant or the log. The firmware became its own test
tool, and nothing had to be guessed and left in place.

**Backup and baseline.** The stock flash was read twice and the hashes compared
before anything was written. The first ESPHome build had only Wi-Fi, the API and
OTA, so the serial wires could come off once a wireless update had worked.

**LEDs.** A test build exposed each candidate pin as its own light or switch in
Home Assistant, so each could be turned on alone and its effect seen. This showed:

- The colour channels are active-high. With Bedside Lamp 2 polarity, "off" lit
  full RGB white. Setting each channel to 100% in turn and watching the white
  shift (green "on" turned it pink) identified which were reversed.
- GPIO33 must be on for any LED to light; GPIO4 additionally enables white.
  White came on briefly after a colour and then went dark, which pointed to
  GPIO33 timing out.

**PWM.** Two problems appeared only in use:

- Blue was much brighter than intended, because it shared an ESP32 LEDC timer
  with white at a different frequency. Channels are paired (0+1, 2+3, 4+5), so
  they are now assigned explicitly.
- I noticed a hum when the red LED was active. Raising the frequency to stop red
  humming made everything below about 22% brightness go dark. Working back from 
  that point gave a minimum pulse of about 0.6 µs that the LED driver responds to,
  which set the frequency and minimum duty now used.

**Touch panel.** The event format had already been captured in the community
thread with a logic analyser on the I2C bus. Here the ESP32 reads the panel
itself on each change of the event line (GPIO16) and logs the raw 6 bytes, so
every press and slider step could be watched live in the ESPHome log while
touching the controls. That confirmed the format and the 1 to 7 slider
positions, and showed a state the capture had not: `02`, sent while a control is
held. Because the event line toggles rather than staying low, the panel is also
read every 100 ms while a control is held, so a missed edge cannot leave a
control stuck.

**Knock sensor.** The chip's ID register (0x13) matched the MiraMEMS DA21x
family, so the first attempt used its datasheet's tap detection. Nothing
happened. A diagnostic build then logged the sensor's registers every few
seconds, along with raw acceleration and the largest change since the last
report. The read-back showed the tap settings were not being kept (0x16 read
0x87 after 0xB7 was written; 0x2A and 0x2B read 0), while the motion trigger
the stock firmware uses was working. Double knock is now timed in firmware from
two motion triggers 120 to 600 ms apart. The same log, which records `Knock` for
each bump, was used to set the threshold for a lamp on a chest of drawers.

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

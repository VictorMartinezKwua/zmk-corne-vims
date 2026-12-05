# Eyelash Corne · NERV v4

[Español](README.md)

ZMK configuration for the 48-position Eyelash Corne with nice!nano v2 controllers, a left rotary encoder, a right joystick, and two SSD1306 OLEDs. Use the firmware built for this specific board.

## Keyboard

The four layers are QWERTY, NUMBER, SYMBOL, and Fn. The inner thumb keys send Space and Enter directly and can be held. Hold the NUMBER or SYMBOL thumb to open that layer. From QWERTY, press those two layer thumbs together and hold them to open Fn. The encoder controls volume on all layers. The joystick sends arrows and Enter on QWERTY and controls the mouse on the other layers. Both press and release debounce are set to 8 ms.

[Layer guide in Spanish](studio-keymap.md) · [Key diagram](keymap-drawer/eyelash_corne.svg) · [ZMK keymap](config/eyelash_corne.keymap) · [Firmware settings](config/eyelash_corne.conf)

## Displays

Both screens show the USB or Bluetooth output and the battery percentage for their own half. The left screen shows typing-reactive waves and bars, the NERV logo, Bluetooth profile indicators, and the active layer. The right screen loops a close-up of two intertwined Longinus spears with one-bit pixel shading.

[Screen mockup](docs/examples/nerv-v4/maqueta-nerv.png) · [Animated demo](docs/examples/nerv-v4/demo-nerv-longinus.gif) · [Left at native scale](docs/examples/nerv-v4/izquierda-32x128.png) · [Right at native scale](docs/examples/nerv-v4/derecha-32x128.png)

The previews use sample status values. Animation frames are 32 × 128 pixels in portrait orientation and use a one-bit palette. Edit the [sprite sheets](display/assets) and run `python3 scripts/generate_nerv_frames.py` with Pillow installed to regenerate the firmware frame data.

## Firmware

The [NERV v4 firmware guide](docs/firmware-nerv-v4.md) lists the installed build, the two UF2 hashes, and the flashing procedure in Spanish. The [build matrix](build.yaml) builds one UF2 per half and enables ZMK Studio over USB on the left. The firmware uses the [vendor's hardware definition](https://github.com/a741725193/zmk-new_corne).

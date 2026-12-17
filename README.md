# ZMK config for beekeeb Toucan2

Based on [beekeeb/zmk-keyboard-toucan2](https://github.com/beekeeb/zmk-keyboard-toucan2)
@ `6882c95`, with my Corne keymap ported over.

Lives in its own repo because Toucan2 needs **ZMK v0.3** (Zephyr 3.5), while my
Corne config is on ZMK main / Zephyr 4.1. The Azoteq trackpad driver isn't
ported to Zephyr 4.x yet.

## What's mine vs upstream

| File | Origin |
|---|---|
| `config/toucan.keymap` | Corne keymap (layers 0-8, unchanged) + touch layer + trackpad overrides |
| `config/toucan_{left,right}.conf` | upstream + BT settings from `corne.conf` (TX power +8, experimental conn, 2M PHY off for Linux) |
| `config/west.yml`, `.github/workflows/build.yml` | upstream, but every module pinned to a commit |
| `boards/`, `build.yaml`, `zephyr/`, `config/toucan.json` | upstream, untouched |

## Trackpad

- Finger on the pad → layer 9 (TOUCH): thumbs become mouse buttons
  (left thumbs: middle/left/right click, right thumbs: left/right/middle).
- Hold LOWER or RAISE → 1-finger movement scrolls. Two-finger scroll always works.
- Pinch → Ctrl+- / Ctrl+=.
- 3-finger swipes → Ctrl+Super+arrows (bind in Hyprland).
- Tap = left click, two-finger tap = right click, press and hold = drag.
- Driver settings (invert scroll, sensitivity, etc.): `tps43_trackpad` node in
  `boards/shields/toucan/toucan_right.overlay`.

## Building / flashing

Push → GitHub Actions builds `toucan_left` (with ZMK Studio), `toucan_right`,
and `settings_reset`. Flash the left firmware to the left half, right to the right.
ZMK Studio: unlock via `&studio_unlock` (BT layer, bottom-left key).

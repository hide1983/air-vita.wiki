# Controllers

## Bluetooth (PS Vita 3.60)

The modified **vita-ns-controller** kernel plugin makes the Vita a Bluetooth **PS4 controller** ("Wireless Controller").

1. On the Vita, hold **PAIR** for 2 seconds.
2. On the Mac: System Settings > Bluetooth > add "Wireless Controller".
3. Next times: press a button on the Vita to reconnect.

Wi-Fi and Bluetooth share one chip on the Vita: the picture may stutter while both run.

## Wi-Fi: the AirVita Pad adapter (ESP32-S3)

```
Vita --Wi-Fi--> ESP32-S3 --USB--> Mac (wired PS4 controller)
```

A small ESP32-S3 board plugged into the Mac shows up as a **wired DualShock 4**; the Vita sends it its buttons over Wi-Fi (100 times a second). Nothing to install on the Mac, no Bluetooth.

**Board**: any ESP32-S3 with native USB (DevKitC-1, ESP32-S3-Zero, XIAO ESP32S3…). Tested: [ESP32-S3 Mini](https://amzn.eu/d/0eFrbOGb).

**Programming** (installer, "Wi-Fi controller" step):
1. Plug the board into the Mac (two-port board: **UART** port; single-port board: hold **BOOT** while plugging it in).
2. Pick the port and your Wi-Fi (2.4 GHz, the same as the Vita), click **Program the adapter**.
3. Plug the board's **USB** port into the Mac (single-port board: unplug / replug). The installer sets `pad=wifi` on the Vita.

New router later: **Change the Wi-Fi only** (no need to pair the Vita again).

### LED

| Color | Meaning |
|---|---|
| slow red blink | Wi-Fi not found: wrong name, 5 GHz-only network, or too far |
| fast red blink | Wi-Fi password refused (Wi-Fi 7 router: turn 802.11be off) |
| steady red | connecting (after 20 s it retries with lower transmit power) |
| purple | Wi-Fi OK, but not seen by the Mac (native USB port?) |
| blue | ready, waiting for the Vita |
| green | the Vita sends its buttons |

### Button mapping

| Vita | PS4 controller |
|---|---|
| ✕ ○ □ △, D-pad, sticks | same |
| L / R | L1 / R1 |
| rear touchpad top left / right | L2 / R2 |
| rear touchpad bottom left / right | L3 / R3 |
| SELECT / START | SHARE / OPTIONS |
| HOME button of the menu | PS |
| CAPTURE button of the menu | touchpad click |

The **L / ZL** and **R / ZR** options of the menu swap L1↔L2 / R1↔R2.

The adapter remembers the first Vita that talks to it. To pair another Vita: hold **BOOT** 3 seconds.

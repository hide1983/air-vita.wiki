# Screen mirroring

AirVita is an AirPlay receiver: the Mac sends its screen (H.264, decoded by the Vita's hardware) and its sound (AAC-ELD / ALAC).

## Starting mirroring

- From the Vita: **START MIRRORING** in the menu. The Mac agent drives Control Center for you (Screen Mirroring > "PS Vita"). With `auto_mirror=1` in `config.txt` it starts by itself when AirVita opens.
- From the Mac: Control Center > **Screen Mirroring** > "PS Vita".
- Sound: if needed, pick the Vita in System Settings > Sound > Output.

## Choosing the Mac screen

![Mac screen page](https://raw.githubusercontent.com/hide1983/air-vita/main/AirVita/docs/screenshots/vita-screens.jpg)

**MAC SCREEN** (in the status card of the menu) lists the Mac's screens:
- a **Mac screen** (built-in, external monitor…): the Vita mirrors that one;
- **SEPARATE DISPLAY**: the Vita becomes a screen of its own (extended desktop);
- **MAC SETTING**: AirVita changes nothing, macOS decides.

The green dot shows what the Vita displays right now. The choice is kept by the agent (`screen.txt`) and applied again after each START MIRRORING.

## Moving the mirroring to another AirPlay screen

![Other AirPlay page](https://raw.githubusercontent.com/hide1983/air-vita/main/AirVita/docs/screenshots/vita-airplay.jpg)

**OTHER AIRPLAY** (on the Mac screen page) lists the AirPlay screens the Mac sees (Apple TV, AirPlay TV, another Vita…). Touch one to send the mirroring there instead of the Vita; touch **This Vita** to bring it back.

While the mirroring is on another screen, the [Mac apps](Mac-apps) you open from the Vita go to that screen, full screen — even if the TV is used as an extended display.

To make the list, the agent opens Control Center for a few seconds on the Mac (there is no public macOS API for this).

## Settings (`ux0:data/AirVita/config.txt`)

| Key | Meaning |
|---|---|
| `name=PS Vita` | name of the AirPlay display |
| `width=960`, `height=544` | size announced to the Mac (up to 1920×1088) |
| `fps=60` | 30 or 60 |
| `audio=1` | 0: sound stays on the Mac |
| `audio_buffer=120` | audio buffer in ms (20–500): smaller = less delay, bigger = fewer drops on Wi-Fi |
| `auto_mirror=0` | 1: start mirroring when AirVita opens |

# Remote play (experimental)

> **Experimental.** Pairing, picture, sound or buttons may not work on every setup. Bug reports are welcome (GitHub issues, with `ux0:data/AirVita/log.txt`).

![Remote play](https://raw.githubusercontent.com/hide1983/air-vita/main/AirVita/docs/screenshots/vita-remote-play-menu.jpg)

AirPlay only works on the home network. To play the Mac's games at home **or over the Internet** (4G, another Wi-Fi), AirVita has a built-in **Moonlight** client and the Mac runs **[Sunshine](https://github.com/LizardByte/Sunshine)**.

## Setup (installer, "Remote" step)

1. Install and open **Sunshine** on the Mac (allow screen recording and accessibility), create a login in its web page.
2. Enter that login in the installer: AirVita then pairs by itself at home (the agent types the PIN into Sunshine).
3. Optional: the Moonlight app (Vita Moonlight `XYZZ00002`, VitaMoon `VMOON0001`) as a fallback, picture quality, UPnP.
4. Away from home: the router's address (or a dynamic DNS name), and port forwarding.

## Router ports

- To the **Mac**: TCP **47984, 47989, 48010** and UDP **47998–48000, 48002, 48010** (not needed if Sunshine's UPnP works)
- To the **AirVita Pad adapter**: UDP **47820**
- Do **not** open 47990 (Sunshine settings) or 47800 (AirVita agent).
- Give the Mac and the adapter a fixed address (static DHCP lease).

## Playing

1. In AirVita: **Remote play** > **Home** or **Internet** > **Pair** (first time only).
2. Touch a game. The screen is a mouse (slide, touch = click, two fingers = right click).
3. **SELECT + START** (2 s): back to AirVita, the game keeps running; **Quit the game** stops it.

Buttons: Sunshine cannot create a controller on macOS, so buttons go through the Bluetooth controller (at home) or the AirVita Pad adapter.

Sunshine apps on macOS: "Detached Commands" `open -a "Name"` or `open steam://rungameid/<id>`, Undo `osascript -e 'quit app "Name"'`.

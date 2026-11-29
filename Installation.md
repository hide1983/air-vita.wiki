# Installation

The **AirVita Installer** is a Mac app that does everything: no VitaSDK, no Terminal, no FTP client.

## 1. Get the installer

Download `Installer-AirVita-<version>.zip` from the *Releases* tab of the repository when a release is published, or [build it yourself](Building-from-source). Unzip it and drag **Installer AirVita** into Applications.

First launch: the app is not signed by a registered Apple developer.
- **macOS 15 and later**: open it once, then System Settings > Privacy & Security > **Open Anyway**.
- **macOS 13–14**: right-click the app > **Open** > Open.

## 2. Follow the steps

The language can be changed at any time with the **Français | English** picker at the bottom left.

| Step | What happens |
|---|---|
| **Welcome** | what you need |
| **PS Vita** | open **VitaShell** and press **SELECT** (FTP screen). The installer finds the Vita, sends and installs AirVita, adds the Bluetooth controller plugin to taiHEN's config (with a backup `config_avant_airvita.txt`) |
| **Mac** | installs the **Mac agent**, opens the Accessibility panel to allow it, lets you pick your favorite apps (12 at most) |
| **Settings** | AirPlay name, sound, Bluetooth or Wi-Fi controller, automatic mirroring, language — sent to the Vita |
| **Wi-Fi controller** | programs the ESP32-S3 adapter (firmware + your Wi-Fi) — see [Controllers](Controllers) |
| **Remote** | Sunshine login, Moonlight versions, picture quality, router ports — see [Remote play](Remote-play) |
| **Done** | restart the Vita, start AirVita |

## 3. First use

1. Restart the Vita (to load the controller plugin), then start **AirVita**.
2. Touch **START MIRRORING** (or on the Mac: Control Center > Screen Mirroring > "PS Vita").
3. The first time the Vita talks to the Mac, the Mac shows an "AirVita" window: click **Allow**.
4. Bluetooth controller: hold **PAIR** for 2 s on the Vita, then add "Wireless Controller" in the Mac's System Settings > Bluetooth.

Quit AirVita: hold **SELECT + START** for 2 seconds.

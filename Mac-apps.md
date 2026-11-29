# Mac apps

![Favorite apps](https://raw.githubusercontent.com/hide1983/air-vita/main/AirVita/docs/screenshots/vita-apps.jpg)

The **Mac agent** (`airvita-agent`, installed by the installer) lets the Vita open, show and quit applications on the Mac.

- **Favorites**: chosen in the installer (Mac step > "Choose the applications…", 12 at most), kept in `~/Library/Application Support/AirVita/apps.txt`.
- **Open**: the applications currently open on the Mac (in the Dock, 16 at most).

## Modes

| Mode | Touching an app |
|---|---|
| **OPEN** | opens it, then moves it to the Vita screen and puts it full screen (`app_fullscreen=0` to only open it) |
| **ON THE VITA** | moves an already open app to the Vita screen, full screen |
| **QUIT** | quits it normally (it may ask to save, on the Mac) |

![Open apps](https://raw.githubusercontent.com/hide1983/air-vita/main/AirVita/docs/screenshots/vita-apps-open.jpg)

Where the app goes:
- Vita used as a **separate display**: the screen named like the Vita.
- Vita **mirroring** a Mac screen: that Mac screen (the main one, or the one chosen with MAC SCREEN).
- Mirroring moved to **another AirPlay screen**: that screen (the mode button says "Mode: on <screen>").

Security: only the apps of `apps.txt` can be opened or quit, and only by a Vita approved once on the Mac (list in `tokens.txt`; delete it to remove all approvals).

Some games manage their own full screen and cannot be moved: set the screen in the game's options.

# Troubleshooting

## Logs

| Where | File |
|---|---|
| Vita | `ux0:data/AirVita/log.txt` |
| Mac agent | `~/Library/Logs/airvita-agent.log` |
| Controller plugin for Moonlight | `ux0:data/AirVita/remote_pad.log` |
| ESP32-S3 adapter | installer > Wi-Fi controller > **Board log** (UART port) |

## Common problems

**The installer does not find the Vita** — VitaShell must be open with its FTP screen (SELECT), on the same Wi-Fi as the Mac. You can type the address shown by VitaShell.

**START MIRRORING does nothing** — give `airvita-agent` the Accessibility permission (System Settings > Privacy & Security > Accessibility). After reinstalling the agent, remove it from the list and add it again. macOS updates can change Control Center: the agent log lists what it found.

**Apps do not go full screen on the Vita** — same Accessibility permission. Some games handle their own full screen: set the screen in the game's options.

**Apps open on the Mac instead of the TV** — choose the TV in **Other AirPlay** from AirVita (the agent remembers the display that appears). Mirroring started from the Mac's Control Center is not known to the agent.

**The Wi-Fi adapter LED blinks red quickly although the password is right** — Wi-Fi 7 router (e.g. Freebox Ultra): turn Wi-Fi 7 (802.11be) off, or use a separate 2.4 GHz WPA2-AES network.

**AirVita does not find the adapter** — installer > Wi-Fi controller > **Check the adapter on the Wi-Fi** (with VitaShell's FTP open): it gives the adapter's address to the Vita. You can also set `pad_ip=` in `config.txt`.

**A held button acts like several presses (Wi-Fi adapter)** — update AirVita and reprogram the adapter (since November 2026 the Vita sends 100 packets/s and the adapter waits 900 ms before releasing). The `AVPAD-STATUS` line shows `gaps` / `maxgap`: above 900 ms, the Wi-Fi is too busy.

**Remote play: "MITM attack detected" while pairing** — fixed in current versions; update AirVita.

**Getting screenshots off the Vita** — take them with PS + START, then `bash AirVita/docs/fetch_vita_screenshots.sh <Vita IP>` (VitaShell FTP open).

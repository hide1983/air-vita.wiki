# Requirements

| For | You need |
|---|---|
| **PS Vita** | a PS Vita (1000 or 2000 model) on firmware **3.60 to 3.74** with **HENkaku / Ensō or h-encore**, **taiHEN** and **VitaShell** (its FTP server is used for the installation) |
| **Bluetooth controller** | firmware **3.60** only (the kernel plugin does not start on other versions); otherwise, use the Wi-Fi adapter |
| **Mac** | **macOS 13 Ventura** or later, Apple Silicon or Intel, on the **same network** as the Vita |
| **Mac agent** | the **Accessibility** permission (System Settings > Privacy & Security), given once |
| **Wi-Fi adapter** (optional) | an **ESP32-S3 board with native USB** — tested: [ESP32-S3 Mini](https://amzn.eu/d/0eFrbOGb) — and a **2.4 GHz** Wi-Fi |
| **Remote play** (optional, experimental) | [Sunshine](https://github.com/LizardByte/Sunshine) on the Mac; away from home, a router that forwards the ports (or UPnP) |
| **Building it yourself** | [VitaSDK](https://vitasdk.org), Apple developer tools, cmake, about 2 GB free: `make_release.sh` installs what is missing |

Notes:
- Wi-Fi and Bluetooth share the same chip on the Vita: with the Bluetooth controller, the picture may stutter a little. The Wi-Fi adapter avoids this.
- Wi-Fi 7 routers (Freebox Ultra…): turn Wi-Fi 7 (802.11be) off, otherwise the ESP32-S3 does not connect.

# Building from source

Everything at once (on the Mac):

```sh
git clone https://github.com/hide1983/air-vita
cd air-vita/AirVita/installer
bash make_release.sh
```

Step **0/7 Dependencies** checks and installs what is missing: Apple developer tools, cmake (Homebrew), **VitaSDK** (official bootstrap, with your permission; otherwise see <https://vitasdk.org>) and the VitaSDK packages:

```sh
vdpm install zlib libpng libvita2d openssl-1.1.1 curl expat lame mpg123 ffmpeg
```

Do not install the old `openssl` package (1.0.2): it conflicts with curl's 1.1.1.

Then: controller plugin, AirVita VPK, Moonlight plugin, ESP32-S3 firmware (arduino-cli, downloaded into `installer/.tools`), Mac agent (Intel + Apple Silicon), installer. Result: `dist/Installer AirVita.app` and `dist/Installer-AirVita-<version>.zip`.

Options: `DEPS=OFF` (check only), `DS4=OFF` (Pro Controller instead of PS4), `KERNEL_INPUT=OFF`, `PAD_FIRMWARE=OFF`, `AIRVITA_LANG=fr|en`.

One by one:

```sh
cd vita-ns-controller && cmake -S . -B build && cmake --build build      # Bluetooth plugin
cd AirVita && cmake -S . -B build && cmake --build build                  # AirVita VPK
cd AirVita/mac-agent && ./install.sh                                      # Mac agent
```

Repository layout: `AirVita/` (Vita app), `AirVita/mac-agent/`, `AirVita/esp32-pad/`, `AirVita/remote-pad/`, `AirVita/installer/`, `vita-ns-controller/`.

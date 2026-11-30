# 64x64 Pixel Art LED Desk Display (ESP32-S3)

![64 x 64 pixel art LED desk display in its 3D-printed shell](images/cover.jpg)

A small desk display with 64 x 64 RGB LEDs in a 3D-printed shell. A Waveshare ESP32-S3 matrix controller plays GIF, PNG, WebP and BMP pixel art from a microSD card or from the Makapix Club community, shows clock faces and weather widgets, and takes live pixels from a computer. You control it from a web browser; it runs from a USB-C supply. No soldering and no breadboard.

Remix of [p64](https://github.com/fabkury/p64) by fabkury, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (pictures, code, drawings) are in `source/upstream/` of this repository; the print files are in `print-files/`.

### What you are building

A small desk display with 64 x 64 RGB LEDs in a 3D-printed shell. It runs from a USB-C supply and you control it from a web browser. It plays GIF, PNG/APNG, WebP and BMP pixel art from a microSD card or from the Makapix Club community, shows clock faces and weather widgets, and can show live pixels streamed from a computer.

This guide builds the solder-free version (called p64a upstream): a Waveshare ESP32-S3 matrix controller plugged straight onto a Waveshare 64 x 64 panel, two right-angle USB-C adapters, a printed shell and six screws. You need no breadboard and no soldering.

Print files in this package:

- `p64_enclosure_print.stl` - the shell, already in print orientation
- `p64_enclosure_print.3mf` - the same shell for home printers
- `p64_enclosure_service.stl` - the shell with 0.45 mm extra clearance, for print services that use nylon or resin
- `p64_cradle_insert.stl` - a small U-shaped insert that holds the USB-C adapters

### Parts

The Bill of Material PDF lists the shop parts: controller, panel, USB-C supply, right-angle adapters, M3 x 10 mm button-head screws, a USB-C data cable, super glue, an optional microSD card and filament.

Check these points before you order:

- **Controller:** Waveshare ESP32-S3-RGB-Matrix (SKU 34422). It has an ESP32-S3 with 32 MB flash and 16 MB PSRAM, two USB-C ports (POWER and USB), a microSD slot, BOOT and RESET buttons and a HUB75 connector.
- **Panel:** Waveshare RGB-Matrix-P2-64x64, 2 mm pitch. The GOB version (SKU 33838) and the standard version (SKU 23706) fit the same shell.
- **Panel power lead:** you need the short VH4 2-pin lead with red and black wires. Waveshare lists it in the box of the GOB panel. The upstream guide says it came with the controller; if neither of your boxes has one, ask the seller before you start.
- **USB-C supply:** 5 V, 3 A or more. Waveshare recommends 5 V 4 A for this panel at full brightness; a laptop port may not be enough for bright content.
- **Right-angle adapters:** the back window of the shell is sized for an adapter body of about 19.3 x 12.7 x 8.0 mm with a 7.7 mm plug. Adapters of a very different shape may not fit.

### 1. Put the firmware on it

Do this first, while the controller is easy to reach. The firmware is pre-built; you do not need any developer tools.

1. Connect your computer to the controller's **USB** port with a USB-C data cable. The **POWER** port carries no data, and a charge-only cable cannot flash.
2. Open the web flasher at https://fabkury.github.io/p64/web-flasher/ in Chrome or Edge.
3. Choose the newest release, click **Connect**, pick the board in the dialog and click **Flash the firmware**.
4. If flashing does not start: hold **BOOT**, tap **RESET**, release **BOOT**, then try again.

Command-line alternative: download the four files of the newest release from https://github.com/fabkury/p64/releases and flash them with esptool 5 (replace `COM7` with your port):

```
esptool --chip esp32s3 --port COM7 --baud 460800 write-flash 0x0 bootloader.bin 0x8000 partition-table.bin 0x19000 ota_data_initial.bin 0x60000 p64-firmware.bin
```

Check: the panel shows p64 starting. Later updates install over Wi-Fi from the web page's Update section.

### 2. Print the shell

- Material: PLA or PETG, 0.2 mm layers, 3 to 4 perimeters, 20 % infill, no supports.
- The shell needs a bed of at least 140 x 140 mm and weighs about 82 g. It is already in print orientation.
- Use 0.1 to 0.2 mm elephant-foot compensation so the screw holes and the panel seat stay true.
- The cradle insert is a 2 g part. A resin printer does it best (sole down). On an FDM printer it is at the limit of a 0.4 mm nozzle, so check its walls.
- No printer? Upload `p64_enclosure_print.stl` and `p64_cradle_insert.stl` to a print service: the shell in black PLA (FDM), the insert in black resin (SLA).

Check: the six screw holes are clear and the insert slides between its two rails on the inside of the back wall.

### 3. Assemble

Work with the power unplugged. You need the 2 mm hex key that fits the screws.

1. Plug the controller onto the panel's **HUB75 IN** connector. The pins and the connector key only fit one way.
2. Connect the panel power lead: the white VH4 plug into the panel, the **red** wire into **5V** and the **black** wire into **GND** at the controller's screw terminals.
3. Push one right-angle adapter fully onto each of the controller's two USB-C ports, bodies pointing toward the edge of the panel frame. Leave the panel frame as it is; nothing needs cutting.
4. Dry fit: lower the panel into the shell with the controller at the **bottom** and the adapters pointing at the back window. Put the insert between its rails, flat against the back wall, around the adapter bodies. Everything should seat without force. Take the panel out again.
5. Glue the insert: put a thin bead of super glue along the outer edge of its sole (or use double-sided tape). Seat the panel again so the adapters position the insert, fit two screws and let the glue set. Never glue the insert with the panel out: the adapters decide its height.
6. Fit all six M3 x 10 mm screws from the back. Snug, not tight.
7. Plug the supply into **POWER**, the left port seen from behind. **USB**, on the right with a groove beside it, is the computer port.

Check: the panel sits flat, the adapters stay put when you plug and unplug a cable, and the display stands on its own.

### 4. First run

1. Optional: with the power off, insert a FAT32 microSD card with your artwork in the folder `p64/animations/`.
2. Power on. With no saved network, a Wi-Fi network named **p64-setup** appears within about a minute. Join it. If the setup page does not open by itself, browse to http://192.168.4.1.
3. Choose your **2.4 GHz** Wi-Fi network, type its password, optionally name the device and save. It reboots; join your own network again.
4. Open http://p64.local (or `http://p64-<name>.local` for a named device). If `.local` names do not work on your network, use the address from your router's client list.
5. Set your time zone under **Settings > Widgets** (Time). Choose **Local** to play card files, or **Promoted** for community artwork without an account.

Check: artwork plays and the next and pause buttons on the Home page respond. If the picture is turned, choose the upright rotation in **Settings > Display** (the default is 270 degrees).

Everyday controls: a firm single tap on the shell shows the next artwork, a double tap the previous one.

### Troubleshooting

| Symptom | What to check |
|---|---|
| Cannot open p64.local | Find the IP address in your router's client list; the phone or computer must be on the same network. |
| Wrong Wi-Fi saved | Wait about a minute for p64-setup to appear, then open http://192.168.4.1 and save the right network. |
| Clock shows --:-- and downloads wait | Your network must let the device reach a time server (NTP, UDP port 123). |
| No artwork | Check the selected playset, the card and the internet connection; Promoted needs internet and the correct time. |
| Dark panel | Check pause, the night schedule and brightness. |
| Flicker or restarts | Use a proper 5 V 3 A (or larger) supply on POWER, not a laptop port. |
| Card not recognised | Use FAT32 and reseat the card. |
| Locked out | Hold **BOOT** for 10 seconds at power-on to reset to factory settings. This erases Wi-Fi, settings and the PIN but leaves card files alone. |

More: the owner's guide in the upstream project (https://github.com/fabkury/p64/blob/01903e630d97582b9660e03da06c2a2f02b20d99/docs/using-p64.md) covers playsets, widgets, the night schedule, live streaming and the HTTP API.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-p64-esp32-pixel-art-display/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=p64-esp32-pixel-art-display)
- [Bill of Material (PDF)](docs/64x64%20Pixel%20Art%20LED%20Desk%20Display%20%28ESP32-S3%29%20-%20remix%20of%20p64%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/64x64%20Pixel%20Art%20LED%20Desk%20Display%20%28ESP32-S3%29%20-%20remix%20of%20p64%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the solder-free shell (STL and 3MF), the looser-fit service shell and the USB-C cradle insert, unchanged from the original.
- `source/upstream/` - the original p64 repository at commit `01903e63`: firmware source under `firmware/`, enclosure sources and outputs under `enclosure/`, the documentation under `docs/`, README and the Apache 2.0 `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: fabkury, p64 - https://github.com/fabkury/p64 (commit `01903e63`).

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`). Third-party components and assets in `source/upstream/` keep their own licences, listed in `source/upstream/docs/credits.md`; the Adafruit board file under `source/upstream/enclosure/input/adafruit-5880/` is CC BY-SA 3.0.

Changes in this repository: a new build guide and Bill of Material for the solder-free version, and the print files collected in `print-files/`. The firmware, enclosure and documentation files are unchanged.

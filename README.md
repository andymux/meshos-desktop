# MeshOS Desktop

MeshOS Desktop for ESP32-P4 boards, based on BMDS by Jason Howard (MIT licence, see `NOTICE`).
This repository holds the built firmware only.

## Installing

Use the MeshOS configurator at https://meshcore.co.uk/configurator/ and pick your board. It reads
`manifest.json` here and flashes the board's full image set from `firmware/<version>/`.

By hand: unzip your board's `MeshOS-Desktop-<board>-<version>.zip` and, inside that folder, run

    esptool --chip esp32p4 write-flash @flash_args

A full install replaces the bootloader, the OS, the recovery system and the built-in apps. Settings and
installed apps live on the microSD card and are kept.

## Updates

Each release also has one update package per board. A board fetches its own from the newest release:

    https://github.com/andymux/meshos-desktop/releases/latest/download/meshos-desktop-BOARD.bmup

| Board | Full install | Update package |
|---|---|---|
| Waveshare ESP32-P4-WIFI6-Touch-LCD-7B | `MeshOS-Desktop-7b-<version>.zip` | `meshos-desktop-waveshare_esp32p4_7b.bmup` |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-7B, chip v3 (newer boards) | `MeshOS-Desktop-7b-v3-<version>.zip` | `meshos-desktop-waveshare_esp32p4_7b-v3.bmup` |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5 | `MeshOS-Desktop-ws35-<version>.zip` | `meshos-desktop-waveshare_esp32p4_35.bmup` |
| Olimex ESP32-P4-PC | `MeshOS-Desktop-olimex-<version>.zip` | `meshos-desktop-olimex_esp32p4_pc.bmup` |
| Tanmatsu | `MeshOS-Desktop-tanmatsu-<version>.zip` | `meshos-desktop-tanmatsu.bmup` |
| Elecrow CrowPanel Advance 5" ESP32-P4 | `MeshOS-Desktop-crowpanel5-<version>.zip` | `meshos-desktop-elecrow_crowpanel_p4_50.bmup` |

Newer Waveshare 7B boards carry ESP32-P4 chip revision v3, which needs its own build (from 1.0.6). The
configurator reads the chip revision and installs the right one; by hand, `esptool chip-id` shows it (v3.x:
use the `-v3` zip). A board only ever installs an update built for its own chip revision.

Updates are signed with MeshOS Desktop's update key (id `1ed6961bdca4b703`): a board installs them from the
MeshOS App Store ("MeshOS Desktop" row) and checks the board and the signature first.

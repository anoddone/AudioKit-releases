# AudioKit firmware releases

Firmware for the AudioKit music player. An AudioKit on WiFi checks this
repository once a day. When there is a new version, its web page shows
**Software update** with what changed and an **Install update** button.

- `main/latest.json`: the current release (version, notes, download, checksum,
  signature). The AudioKit installs an image only if it is signed with the
  AudioKit release key.
- `main/AudioKit-<version>.bin`: the update the AudioKit downloads.
- `main/AudioKit-<version>-factory.bin`: the whole flash, for installing over
  USB (`esptool.py write_flash 0x0 AudioKit-<version>-factory.bin`). Settings
  are kept only by the update and by a PlatformIO upload, not by this image.

The source code is kept in a separate repository.

## Third-party software

The AudioKit firmware is built with these libraries, used unchanged:

| Library | Version | Licence | Source |
|---|---|---|---|
| arduino-audio-tools | 1.2.6 | LGPL-3.0 | https://github.com/pschatzmann/arduino-audio-tools/tree/v1.2.6 |
| arduino-libhelix (Helix MP3/AAC decoders) | commit f6e55a3 | LGPL-3.0 | https://github.com/pschatzmann/arduino-libhelix/tree/f6e55a307c7577c5e3dfe1bf424a61075235fa08 |
| ESP32-A2DP | 1.8.10 | Apache-2.0 | https://github.com/pschatzmann/ESP32-A2DP/tree/v1.8.10 |
| ArduinoJson | 7.4.3 | MIT | https://github.com/bblanchon/ArduinoJson/tree/v7.4.3 |
| Improv WiFi Library | 0.0.2 | MIT | https://github.com/jnthas/Improv-WiFi-Library |
| Arduino core for ESP32 | 3.3.11 | LGPL-2.1 | https://github.com/espressif/arduino-esp32 |
| ESP-IDF | 5.5.5 | Apache-2.0 | https://github.com/espressif/esp-idf |

ESP-IDF's Bluetooth A2DP source (`btc_a2dp_source.c`) is patched at build
time: the count of SBC frames owed per media tick is 32-bit instead of 8-bit,
and the SBC bitpool can be capped (the AudioKit's "sound quality" setting).

The LGPL libraries are linked into the firmware image. To build the firmware
with a modified version of one of them, ask for the AudioKit's object files
and build instructions by opening an issue in this repository; they are sent
free of charge.

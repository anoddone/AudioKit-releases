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

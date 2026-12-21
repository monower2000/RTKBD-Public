# RTKBD ESP-IDF 1.2.286 preview

One application source at [RTKBD commit 398832a23b](https://github.com/monower2000/RTKBD/commit/398832a23be0ea048c56fdb7ae5ed04e026e4136) was compiled for the classic ESP32 and two ESP32-S3 PSRAM configurations. [WT32-ETH01](wt32-eth01/README.md) and [T-Call](tcall/README.md) use the **same ESP32 OTA app** and separate factory profiles in their 4 MB full images. [AirPlus](airplus/README.md) uses 8 MB octal PSRAM and [CellPlus](cellplus/README.md) uses 2 MB quad PSRAM, so each has its own S3 OTA app and board-specific 16 MB full image. Each board directory contains full flash, OTA, manifest, checksums, and instructions.

The [preview OTA manifest](ota-manifest.json) selects by target, flash size, and S3 board profile. The default OTA manifest remains on 1.2.284 while physical validation is pending. Do not install an S3 image on the other S3 board.

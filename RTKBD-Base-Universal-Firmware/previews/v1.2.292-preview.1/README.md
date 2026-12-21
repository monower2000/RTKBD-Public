# RTKBD ESP-IDF 1.2.292 preview

One application source at [RTKBD commit f47a7a392b](https://github.com/monower2000/RTKBD/commit/f47a7a392bbac779fe7c47c6d517cc24564b5680) was compiled for the classic ESP32 and two ESP32-S3 PSRAM configurations. [WT32-ETH01](wt32-eth01/README.md) and [T-Call](tcall/README.md) use the **same ESP32 OTA app** and separate factory profiles in their 4 MB full images. [AirPlus](airplus/README.md) uses 8 MB octal PSRAM and [CellPlus](cellplus/README.md) uses 2 MB quad PSRAM, so each has its own S3 OTA app and board-specific 16 MB full image. Each board directory contains full flash, OTA, manifest, checksums, and instructions.

This preview raises the network socket budget and limits local portal clients to prevent remote heartbeat and portal failures under concurrent connections. CellPlus also shows the red blinking "No battery" solar warning. Hardware validation is pending.

The [preview OTA manifest](ota-manifest.json) selects by target, flash size, and S3 board profile. The default OTA manifest remains on 1.2.284 while physical validation is pending. Each full image carries the same defaults.json with the fixed RTKBD-RECOVERY upstream STA profile in its factory partition; OTA alone does not update that partition. Do not install an S3 image on the other S3 board.

# RTKBD ESP-IDF 1.2.295 preview

One application source at [RTKBD commit a130ddb51e](https://github.com/monower2000/RTKBD/commit/a130ddb51e4cc47fe8cee230c6db43a28a8a4ab8) was compiled for the classic ESP32 and two ESP32-S3 PSRAM configurations. [WT32-ETH01](wt32-eth01/README.md) and [T-Call](tcall/README.md) use the **same ESP32 OTA app** and separate factory profiles in their 4 MB full images. [AirPlus](airplus/README.md) uses 8 MB octal PSRAM and [CellPlus](cellplus/README.md) uses 2 MB quad PSRAM, so each has its own S3 OTA app and board-specific 16 MB full image. Each board directory contains full flash, OTA, manifest, checksums, and instructions.

All four boards now share the same partition offsets and sizes except logs. The 4 MB boards have 192 KB of logs, and the 16 MB boards have 12,480 KB. Local downloads stream the full recorded history. Full flash is required to migrate from an earlier layout; OTA alone cannot change partition tables. Hardware validation is pending.

The [preview OTA manifest](ota-manifest.json) selects by target, flash size, and S3 board profile. Use it only after a matching full flash migration. The default OTA manifest remains on 1.2.284 while physical validation is pending. Each full image carries the same defaults.json with the fixed RTKBD-RECOVERY upstream STA profile in its factory partition. Do not install an S3 image on the other S3 board.

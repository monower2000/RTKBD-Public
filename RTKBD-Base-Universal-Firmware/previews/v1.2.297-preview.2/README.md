# RTKBD ESP-IDF 1.2.297 all-board preview

Built from [RTKBD source commit 2dc9d02d6031f6089ba7a91b771fda79dd4559f5](https://github.com/monower2000/RTKBD/commit/2dc9d02d6031f6089ba7a91b771fda79dd4559f5) with ESP-IDF 5.2.5. This preview has matching full-flash and OTA images for WT32-ETH01, T-Call, AirPlus, and CellPlus. Hardware validation is pending.

The NTRIP sender holds one RTCM frame in flight and skips later frames during a TCP stall instead of building a multi-frame backlog. The board-specific manifests provide partition maps and SHA-256 hashes. The [preview OTA manifest](ota-manifest.json) selects the classic ESP32 image or the matching AirPlus/CellPlus ESP32-S3 image.

Download the full image for first provisioning or partition-layout migration. OTA alone does not change partition tables. See each board folder for install instructions and checksums. This preview does not replace the default OTA manifest.

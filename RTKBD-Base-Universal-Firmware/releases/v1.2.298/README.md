# RTKBD ESP-IDF 1.2.298 stable OTA release

This stable OTA-only release contains application images for classic ESP32, AirPlus ESP32-S3, and CellPlus ESP32-S3. It includes no full-flash or partition migration images. Hardware validation is pending.

| MCU family | Board | OTA download | Manifest |
| --- | --- | --- | --- |
| Classic ESP32 | WT32-ETH01 / T-Call | [ESP32 OTA](classic/rtkbd-base-idf-ota-esp32-1.2.298.bin) | [Manifest](classic/manifest.json) |
| ESP32-S3 | AirPlus | [AirPlus OTA](s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298.bin) | [Manifest](s3/airplus/manifest.json) |
| ESP32-S3 | CellPlus | [CellPlus OTA](s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298.bin) | [Manifest](s3/cellplus/manifest.json) |

Use only the OTA for the matching board profile and an existing compatible partition layout. OTA cannot change the partition table or factory data. For first provisioning or partition migration, use the board-specific full-flash image from the retained 1.2.297 preview, then apply this 1.2.298 OTA. Confirm that the installed partition layout matches the board before updating.

[MCU-aware OTA manifest](ota-manifest.json) · [Release metadata](release.json) · [SHA-256 checksums](SHA256SUMS)

Built with ESP-IDF 5.2.5 from RTKBD source commit `1884834011efaf2c61bee89ac8e254b934b4885b`.

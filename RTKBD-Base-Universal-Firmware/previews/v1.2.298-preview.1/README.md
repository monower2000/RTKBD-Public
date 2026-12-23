# RTKBD ESP-IDF 1.2.298 OTA-only preview

This preview contains application OTA files for the shared classic ESP32 build, RTKBD-AirPlus, and RTKBD-CellPlus. The ESP32 image serves RTKBD-Wire WT32-ETH01 and RTKBD-Cell T-Call. AirPlus and CellPlus use separate S3 images because their PSRAM configurations differ.

This publication contains OTA application files only. It does not include full-flash images, partition tables, factory data, or recovery data. Use it only on a device with the existing compatible partition layout and matching MCU/board profile. An OTA update cannot migrate a device to a different partition layout.

Hardware validation is pending. The stable OTA manifest remains unchanged. Select the matching file below for manual OTA upload through the device's authenticated firmware update page.

| Board | MCU target | OTA image |
| --- | --- | --- |
| WT32-ETH01 / T-Call | ESP32 | `esp32/rtkbd-base-idf-ota-esp32-1.2.298-preview.1.bin` |
| AirPlus | ESP32-S3 N16R8 | `airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298-preview.1.bin` |
| CellPlus | ESP32-S3 A7670G profile | `cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298-preview.1.bin` |

`ota-manifest.json` contains MCU, flash-size, board selector, URL, and SHA-256 data for automatic OTA clients configured to use this preview manifest. Per-board manifests contain the same image identity details. `SHA256SUMS` covers every file in this preview directory.

Built with ESP-IDF 5.2.5 from RTKBD source commit `1884834011efaf2c61bee89ac8e254b934b4885b`.

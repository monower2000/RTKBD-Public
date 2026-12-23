# RTKBD ESP-IDF 1.2.298 OTA-only preview

OTA applications are grouped by MCU family. The classic ESP32 image is shared by RTKBD-Wire WT32-ETH01 and RTKBD-Cell T-Call. The S3 builds are separate because AirPlus and CellPlus use different PSRAM configurations.

| MCU family | Board | OTA application | Manifest |
| --- | --- | --- | --- |
| Classic ESP32 | WT32-ETH01 / T-Call | [ESP32 OTA](classic/rtkbd-base-idf-ota-esp32-1.2.298-preview.1.bin) | [Manifest](classic/manifest.json) |
| ESP32-S3 | AirPlus | [AirPlus OTA](s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298-preview.1.bin) | [Manifest](s3/airplus/manifest.json) |
| ESP32-S3 | CellPlus | [CellPlus OTA](s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298-preview.1.bin) | [Manifest](s3/cellplus/manifest.json) |

This publication contains OTA application files only. It does not include full-flash images, partition tables, factory data, or recovery data. Use an image only on the matching MCU/board profile and a device with the compatible existing partition layout. OTA cannot migrate a device to a different partition layout.

Hardware validation is pending. The stable OTA manifest remains unchanged. The [preview OTA manifest](ota-manifest.json) contains MCU, flash-size, board selector, URL, and SHA-256 data. [SHA-256 checksums](SHA256SUMS) cover every file in this preview directory.

Built with ESP-IDF 5.2.5 from RTKBD source commit `1884834011efaf2c61bee89ac8e254b934b4885b`.

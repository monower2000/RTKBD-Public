# RTKBD Base Universal Firmware

Firmware release artifacts for the RTKBD universal base receiver.

## Latest stable release: 1.2.298

The [v1.2.298 stable release](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.298) updates the default [OTA manifest](ota-manifest.json) for classic ESP32, AirPlus, and CellPlus. It is OTA-only; hardware validation is pending.

| MCU family | Board | OTA download |
| --- | --- | --- |
| Classic ESP32 | WT32-ETH01 / T-Call | [ESP32 OTA](releases/v1.2.298/classic/rtkbd-base-idf-ota-esp32-1.2.298.bin) |
| ESP32-S3 | AirPlus | [AirPlus OTA](releases/v1.2.298/s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298.bin) |
| ESP32-S3 | CellPlus | [CellPlus OTA](releases/v1.2.298/s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298.bin) |

Use only the image matching the MCU and board profile on a device with a compatible existing partition layout. For first provisioning or partition-layout migration, use a board-specific full-flash image from the retained [1.2.297 update](previews/v1.2.297-preview.2/README.md), then apply the 1.2.298 OTA. The OTA cannot alter partition tables or factory data.

[Release README](releases/v1.2.298/README.md) · [Release checksums](releases/v1.2.298/SHA256SUMS)

## Recent preview updates

| Update | Summary | Preview details |
| --- | --- | --- |
| 1.2.298 | Network memory diagnostics and warning-level serial/persistent logs; OTA-only | [README](previews/v1.2.298-preview.1/README.md) |
| 1.2.297 | One-frame NTRIP backpressure; OTA and full-flash images | [README](previews/v1.2.297-preview.2/README.md) |

The stable release uses the build previously published as preview 1.2.298-preview.1. Hardware validation remains pending. The source is built with ESP-IDF 5.2.5.

## Archived full-flash package

The [1.2.284 release](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284) retains classic ESP32 full-flash images and an older OTA image. Root `release.json` and `SHA256SUMS` are the archived 1.2.284 package metadata/checksums; use the 1.2.298 OTA manifest above for current updates.

## MCU-aware OTA manifest

The default manifest selects by ESP-IDF target, physical flash size, and optional board profile. Classic ESP32 boards share one image. AirPlus and CellPlus use separate ESP32-S3 images for their distinct PSRAM and board configurations.

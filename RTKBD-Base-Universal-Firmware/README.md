# RTKBD Base Universal Firmware

Firmware release artifacts for the RTKBD universal base receiver.

## Latest release

- [RTKBD Base Universal Firmware 1.2.284](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284)

The local `release.json` lists the 1.2.284 OTA image and the separate 4 MB full-flash images for WT32-ETH01 and T-Call. Use the image for the connected board.

## Latest preview downloads

The [1.2.298 OTA-only preview](previews/v1.2.298-preview.1/README.md) adds bounded heap/TLS heartbeat diagnostics and retains warnings, errors, and faults in serial and persistent logs. Hardware validation is pending; the stable OTA manifest remains on 1.2.284.

### 1.2.298 — OTA only

| MCU family | Board | OTA download |
| --- | --- | --- |
| Classic ESP32 | WT32-ETH01 / T-Call | [ESP32 OTA](previews/v1.2.298-preview.1/classic/rtkbd-base-idf-ota-esp32-1.2.298-preview.1.bin) |
| ESP32-S3 | AirPlus | [AirPlus OTA](previews/v1.2.298-preview.1/s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298-preview.1.bin) |
| ESP32-S3 | CellPlus | [CellPlus OTA](previews/v1.2.298-preview.1/s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298-preview.1.bin) |

[OTA manifest](previews/v1.2.298-preview.1/ota-manifest.json) · [SHA-256 checksums](previews/v1.2.298-preview.1/SHA256SUMS)

### 1.2.297 — previous all-board update

The [1.2.297 preview](previews/v1.2.297-preview.2/README.md) includes the one-frame NTRIP backpressure behavior, plus OTA and full-flash files for each supported board.

| MCU family | Board | OTA download | Full-flash download |
| --- | --- | --- | --- |
| Classic ESP32 | WT32-ETH01 | [OTA](previews/v1.2.297-preview.2/wt32-eth01/rtkbd-base-idf-ota-esp32-1.2.297-preview.2.bin) | [Full flash](previews/v1.2.297-preview.2/wt32-eth01/rtkbd-base-idf-full-wt32-eth01-1.2.297-preview.2.bin) |
| Classic ESP32 | T-Call | [OTA](previews/v1.2.297-preview.2/tcall/rtkbd-base-idf-ota-esp32-1.2.297-preview.2.bin) | [Full flash](previews/v1.2.297-preview.2/tcall/rtkbd-base-idf-full-tcall-1.2.297-preview.2.bin) |
| ESP32-S3 | AirPlus | [OTA](previews/v1.2.297-preview.2/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.297-preview.2.bin) | [Full flash](previews/v1.2.297-preview.2/airplus/rtkbd-base-idf-full-airplus-1.2.297-preview.2.bin) |
| ESP32-S3 | CellPlus | [OTA](previews/v1.2.297-preview.2/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.297-preview.2.bin) | [Full flash](previews/v1.2.297-preview.2/cellplus/rtkbd-base-idf-full-cellplus-1.2.297-preview.2.bin) |

## Publishing and OTA notes

The 1.2.298 preview is OTA-only and works only with a compatible existing partition layout. OTA cannot migrate partition tables or add factory defaults. Use a matching full-flash image for first provisioning or partition-layout migration.

Full-flash publications include the board-specific full image, matching OTA app, manifest with board/target/layout and hashes, checksums, and install README. OTA-only previews include the OTA apps, MCU-aware manifest, checksums, and install README without a full-flash image.

The shared OTA manifest selects by ESP-IDF target, physical flash size, and optional board profile. Classic ESP32 boards use 4 MB flash; AirPlus and CellPlus use ESP32-S3 with 16 MB flash and separate images for their PSRAM configurations. The stable manifest remains on the hardware-validated 1.2.284 release until a preview is validated.

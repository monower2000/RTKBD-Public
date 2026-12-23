# RTKBD Base Universal Firmware

Firmware release artifacts for the RTKBD universal base receiver.

## Latest stable release: 1.2.299

The [v1.2.299 stable release](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.299) includes five board-specific full-flash images and MCU-matched OTA files. The classic ESP32 OTA is shared by RTKBD-Air, RTKBD-Wire, and RTKBD-Cell. AirPlus and CellPlus use separate S3 OTA files. Hardware validation is pending.

<table>
<thead><tr><th>Board</th><th>OTA image</th><th>Full-flash image</th></tr></thead>
<tbody>
<tr><td>RTKBD-Air</td><td rowspan="3"><a href="releases/v1.2.299/classic/rtkbd-base-idf-ota-esp32-1.2.299.bin">Shared ESP32 OTA</a></td><td><a href="releases/v1.2.299/classic/air/rtkbd-base-idf-full-air-1.2.299.bin">RTKBD-Air full image</a></td></tr>
<tr><td>RTKBD-Wire</td><td><a href="releases/v1.2.299/classic/wire/rtkbd-base-idf-full-wire-1.2.299.bin">RTKBD-Wire full image</a></td></tr>
<tr><td>RTKBD-Cell</td><td><a href="releases/v1.2.299/classic/cell/rtkbd-base-idf-full-cell-1.2.299.bin">RTKBD-Cell full image</a></td></tr>
<tr><td>RTKBD-AirPlus</td><td><a href="releases/v1.2.299/s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.299.bin">AirPlus S3 OTA</a></td><td><a href="releases/v1.2.299/s3/airplus/rtkbd-base-idf-full-airplus-1.2.299.bin">RTKBD-AirPlus full image</a></td></tr>
<tr><td>RTKBD-CellPlus</td><td><a href="releases/v1.2.299/s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.299.bin">CellPlus S3 OTA</a></td><td><a href="releases/v1.2.299/s3/cellplus/rtkbd-base-idf-full-cellplus-1.2.299.bin">RTKBD-CellPlus full image</a></td></tr>
</tbody>
</table>

[MCU-aware default OTA manifest](ota-manifest.json) · [Release README](releases/v1.2.299/README.md) · [SHA-256 checksums](releases/v1.2.299/SHA256SUMS)

Use the OTA only on the matching board profile with a compatible installed partition layout. Full flashing erases saved settings and logs; review the board manifest and back up configuration first.

## Retained previews

| Update | Summary | Preview details |
| --- | --- | --- |
| 1.2.298 | Network memory diagnostics and warning-level serial/persistent logs; OTA-only | [README](previews/v1.2.298-preview.1/README.md) |
| 1.2.297 | One-frame NTRIP backpressure; OTA and full-flash images | [README](previews/v1.2.297-preview.2/README.md) |

Built from the current RTKBD source with ESP-IDF 5.2.5. Hardware validation is pending.

## MCU-aware OTA manifest

The default manifest selects by ESP-IDF target, physical flash size, and optional board profile. Classic ESP32 boards share one image. AirPlus and CellPlus use separate ESP32-S3 images for their distinct PSRAM and board configurations.

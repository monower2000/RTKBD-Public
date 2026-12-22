# RTKBD-CellPlus T-A7670X-S3-Standard firmware 1.2.297 preview

Built from [RTKBD source commit 2dc9d02d6031f6089ba7a91b771fda79dd4559f5](https://github.com/monower2000/RTKBD/commit/2dc9d02d6031f6089ba7a91b771fda79dd4559f5) with ESP-IDF 5.2.5. Hardware validation is pending.

This release limits the NTRIP transmit queue to one RTCM frame. If TCP stalls, newer frames are skipped and counted in the device log instead of accumulating into a stale backlog.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-cellplus-1.2.297-preview.2.bin` | Complete 16 MB full-flash image, including both OTA slots and board factory profile |
| `rtkbd-base-idf-ota-esp32s3-cellplus-1.2.297-preview.2.bin` | Matching esp32s3 OTA application |
| `manifest.json` | Board, partition, source, and image SHA-256 metadata |
| `SHA256SUMS` | SHA-256 checksums for this board’s files |

For initial provisioning or partition-layout migration, flash the full image at offset `0x0` on **RTKBD-CellPlus T-A7670X-S3-Standard** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-cellplus-1.2.297-preview.2.bin
```

The OTA image is for a device already using the current 1.2.296 partition layout. OTA does not update the partition table. Full flashing erases saved settings and logs; back them up first. For an existing compatible layout, install the OTA file through the device’s authenticated OTA interface. Hardware validation is pending and this preview does not change the default OTA manifest.

# RTKBD-AirPlus ESP32-S3 N16R8 firmware 1.2.297 preview

Built from [RTKBD source commit 2dc9d02](https://github.com/monower2000/RTKBD/commit/2dc9d02d6031f6089ba7a91b771fda79dd4559f5) with ESP-IDF 5.2.5. Hardware validation is pending.

This change limits NTRIP transmit buffering to one RTCM frame. If TCP stalls, later frames are skipped and logged rather than queued into a stale burst. The firmware reports skipped frame/byte counts and slow completed writes.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-airplus-1.2.297-preview.1.bin` | Complete 16 MB flash image with both OTA slots and AirPlus factory profile |
| `rtkbd-base-idf-ota-esp32s3-airplus-1.2.297-preview.1.bin` | ESP32-S3 application for AirPlus and its 16 MB partition layout |
| `manifest.json` | Board, partition, source, and image SHA-256 metadata |
| `SHA256SUMS` | SHA-256 checksums for the listed files |

For initial provisioning or partition-layout migration, flash the full image at offset `0x0` on **RTKBD-AirPlus ESP32-S3 N16R8** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-airplus-1.2.297-preview.1.bin
```

Use the OTA image only on an AirPlus already using the 1.2.296 partition layout. Full flash erases saved settings and previous logs. Back them up first. This preview is not hardware validated and is not the default OTA manifest.

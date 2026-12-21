# RTKBD-AirPlus ESP32-S3 N16R8 firmware 1.2.293 preview

Built from [RTKBD source commit 310878ed2a](https://github.com/monower2000/RTKBD/commit/310878ed2af8a36a9babb5d87dfde8dcd05a3ce8) with ESP-IDF 5.2.5. Physical hardware validation is pending.

8 MB octal PSRAM and onboard LC29H profile.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-airplus-1.2.293-preview.1.bin` | Complete 16 MB flash image, including both OTA slots and the board factory profile |
| `rtkbd-base-idf-ota-esp32s3-airplus-1.2.293-preview.1.bin` | esp32s3 application for this board and its 16 MB partition layout |
| `manifest.json` | Board profile, source commit, partition ranges, and image SHA-256 hashes |
| `SHA256SUMS` | Checksums for the images, manifest, and this README |

For initial provisioning or recovery, flash the full image at offset `0x0` on **RTKBD-AirPlus ESP32-S3 N16R8** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-airplus-1.2.293-preview.1.bin
```

For an existing installation with the matching MCU and 16 MB partition layout, upload the OTA application through the device firmware update page. A full flash erases existing settings; back them up before flashing. Change the default portal password after first boot.

This build lets mbedTLS use the normal allocator, so TLS allocations can spill to PSRAM when available. NTRIP briefly waits on TCP send backpressure and delays reconnect after closing a source mount. Remote and NTRIP behavior need hardware validation.

The fixed RTKBD-RECOVERY upstream STA profile (password 12345678) comes from the same byte-for-byte defaults.json in the factory partition of every board. Older full images lack it; OTA alone cannot add it. Full flashing erases existing settings, so back them up first. This preview is outside the default OTA manifest until board validation is complete.

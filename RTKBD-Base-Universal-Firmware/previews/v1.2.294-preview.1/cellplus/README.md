# RTKBD-CellPlus LilyGO T-A7670X-S3-Standard firmware 1.2.294 preview

Built from [RTKBD source commit 01e908b32d](https://github.com/monower2000/RTKBD/commit/01e908b32d65c5ae754293302cc1e0f3ff005e6a) with ESP-IDF 5.2.5. Physical hardware validation is pending.

2 MB quad PSRAM, A7670G data-only PPP, and external LC29H BS on QWIIC UART CN5 GPIO44/43.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-cellplus-1.2.294-preview.1.bin` | Complete 16 MB flash image, including both OTA slots and the board factory profile |
| `rtkbd-base-idf-ota-esp32s3-cellplus-1.2.294-preview.1.bin` | esp32s3 application for this board and its 16 MB partition layout |
| `manifest.json` | Board profile, source commit, partition ranges, and image SHA-256 hashes |
| `SHA256SUMS` | Checksums for the images, manifest, and this README |

For initial provisioning or recovery, flash the full image at offset `0x0` on **RTKBD-CellPlus LilyGO T-A7670X-S3-Standard** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-cellplus-1.2.294-preview.1.bin
```

For an existing installation with the matching MCU and 16 MB partition layout, upload the OTA application through the device firmware update page. A full flash erases existing settings; back them up before flashing. Change the default portal password after first boot.

This build removes the shared heartbeat and portal HTTP mutex, allowing both independent clients to operate concurrently. It extends tunnel response send time to nine seconds and delays NTRIP source reconnect by 20 seconds after a close. Remote and NTRIP behavior still need hardware validation. CellPlus solar input status reports a flashing red "No battery" when solar input is sensed and the battery ADC reads near zero; its threshold is not validated on hardware.

The fixed RTKBD-RECOVERY upstream STA profile (password 12345678) comes from the same byte-for-byte defaults.json in the factory partition of every board. Older full images lack it; OTA alone cannot add it. Full flashing erases existing settings, so back them up first. This preview is outside the default OTA manifest until board validation is complete.

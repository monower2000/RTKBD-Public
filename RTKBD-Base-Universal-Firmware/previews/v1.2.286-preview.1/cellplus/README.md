# RTKBD-CellPlus LilyGO T-A7670X-S3-Standard firmware 1.2.286 preview

Built from [RTKBD source commit 398832a23b](https://github.com/monower2000/RTKBD/commit/398832a23be0ea048c56fdb7ae5ed04e026e4136) with ESP-IDF 5.2.5. Physical hardware validation is pending.

2 MB quad PSRAM, A7670G data-only PPP, and external LC29H BS on QWUART GPIO48/45.

Connect LC29H BS TX to CellPlus QWUART RX GPIO48 and LC29H BS RX to QWUART
TX GPIO45. The separate I2C Qwiic connector uses GPIO3/2 and is not the
GNSS UART port. Use the ESP-USB connector for flashing and power.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-cellplus-1.2.286-preview.1.bin` | Complete 16 MB flash image, including both OTA slots and the board factory profile |
| `rtkbd-base-idf-ota-esp32s3-cellplus-1.2.286-preview.1.bin` | esp32s3 application for this board and its 16 MB partition layout |
| `manifest.json` | Board profile, source commit, partition ranges, and image SHA-256 hashes |
| `SHA256SUMS` | Checksums for the images, manifest, and this README |

For initial provisioning or recovery, flash the full image at offset `0x0` on **RTKBD-CellPlus LilyGO T-A7670X-S3-Standard** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-cellplus-1.2.286-preview.1.bin
```

For an existing installation with the matching MCU and 16 MB partition layout, upload the OTA application through the device firmware update page. A full flash erases existing settings; back them up before flashing. Change the default portal password after first boot.

This preview is outside the default OTA manifest until board validation is complete.

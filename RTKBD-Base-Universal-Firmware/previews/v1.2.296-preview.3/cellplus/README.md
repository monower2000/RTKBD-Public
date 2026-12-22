# RTKBD-CellPlus LilyGO T-A7670X-S3-Standard firmware 1.2.296 preview

Built from [RTKBD source commit a4523eba66](https://github.com/monower2000/RTKBD/commit/a4523eba66a69cfa63d1b7eea5ef779b3e712929) with ESP-IDF 5.2.5. Physical hardware validation is pending. TCP keepalive option application is now logged per NTRIP and remote tunnel connection.

2 MB quad PSRAM, A7670G data-only PPP, and external LC29H BS on QWIIC UART CN5 GPIO44/43.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-cellplus-1.2.296-preview.3.bin` | Complete 16 MB flash image, including both OTA slots and the board factory profile |
| `rtkbd-base-idf-ota-esp32s3-cellplus-1.2.296-preview.3.bin` | esp32s3 application for this board and its 16 MB partition layout |
| `manifest.json` | Board profile, source commit, partition ranges, and image SHA-256 hashes |
| `SHA256SUMS` | Checksums for the images, manifest, and this README |

For initial provisioning or recovery, flash the full image at offset `0x0` on **RTKBD-CellPlus LilyGO T-A7670X-S3-Standard** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-cellplus-1.2.296-preview.3.bin
```

The OTA file is only for devices already using the 1.2.296 partition table. Earlier releases have different factory/coredump offsets and S3 OTA sizes; OTA alone cannot migrate them. To install this layout, back up settings and logs, then flash the board-specific full image. Full flash erases saved settings and previous logs. Change the default portal password after first boot.

This build gives every board the same 1,856 KB OTA slots, 64 KB factory and coredump partitions, and common offsets. Only logs differ: 192 KB on 4 MB boards and 12,480 KB on 16 MB boards. The local log download streams the complete log without the old 32 KB export cap. The remote tunnel still limits response frames to 64 KB; download large logs through the local portal. Hardware validation is pending.

The fixed RTKBD-RECOVERY upstream STA profile (password 12345678) comes from the same byte-for-byte defaults.json in the factory partition of every board. Older full images lack it; OTA alone cannot add it. Full flashing erases existing settings, so back them up first. This preview is outside the default OTA manifest until board validation is complete.

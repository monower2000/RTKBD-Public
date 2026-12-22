# RTKBD-CellPlus LilyGO T-A7670X-S3-Standard firmware 1.2.296 preview

Built from [RTKBD source commit 184b4126a0](https://github.com/monower2000/RTKBD/commit/184b4126a0b5434cf0a20757e757fdf3702c0986) with ESP-IDF 5.2.5. Physical hardware validation is pending.

2 MB quad PSRAM, A7670G data-only PPP, and external LC29H BS on QWIIC UART CN5 GPIO44/43.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-cellplus-1.2.296-preview.1.bin` | Complete 16 MB flash image, including both OTA slots and the board factory profile |
| `rtkbd-base-idf-ota-esp32s3-cellplus-1.2.296-preview.1.bin` | esp32s3 application for this board and its 16 MB partition layout |
| `manifest.json` | Board profile, source commit, partition ranges, and image SHA-256 hashes |
| `SHA256SUMS` | Checksums for the images, manifest, and this README |

For initial provisioning or recovery, flash the full image at offset `0x0` on **RTKBD-CellPlus LilyGO T-A7670X-S3-Standard** only:

```bash
python -m esptool --chip esp32s3 -p PORT write_flash 0x0 rtkbd-base-idf-full-cellplus-1.2.296-preview.1.bin
```

The OTA file is only for devices already using the 1.2.296 partition table. Earlier releases have different factory/coredump offsets and S3 OTA sizes; OTA alone cannot migrate them. To install this layout, back up settings and logs, then flash the board-specific full image. Full flash erases saved settings and previous logs. Change the default portal password after first boot.

This preview keeps the common partition layout from 1.2.295 and adds a 4 KB sector-based circular log. When full, it erases only the next sector, advances the oldest retained record, and continues logging. Local downloads and heartbeat delivery follow the ring in chronological order; a heartbeat cursor resets to the oldest record if overwritten. First boot with this format clears the older linear logs once to initialize ring metadata. Failed STA probes try direct DNS queries to 1.1.1.1 and 8.8.8.8 for diagnosis. Repeated failed probes and heartbeats use bounded backoff. Hardware validation is pending.

The fixed RTKBD-RECOVERY upstream STA profile (password 12345678) comes from the same byte-for-byte defaults.json in the factory partition of every board. Older full images lack it; OTA alone cannot add it. Full flashing erases existing settings, so back them up first. This preview is outside the default OTA manifest until board validation is complete.

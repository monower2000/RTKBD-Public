# RTKBD-CellPlus firmware 1.2.303

CellPlus ESP32-S3 firmware with boot-time modem identity probing. The device queries IMEI and checks for a registered operator for up to 60 seconds while staying in command mode. PPP remains deferred; AT commands are not sent during PPP. Hardware validation is pending.

Built with ESP-IDF 5.2.5 from source commit `d7fb000bf05b3f3591e462575681f542f0ed6192`.

- [CellPlus OTA image](https://raw.githubusercontent.com/monower2000/RTKBD-Public/main/RTKBD-Base-Universal-Firmware/releases/v1.2.303/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.303.bin)
- [CellPlus full-flash image](https://raw.githubusercontent.com/monower2000/RTKBD-Public/main/RTKBD-Base-Universal-Firmware/releases/v1.2.303/cellplus/rtkbd-base-idf-full-cellplus-1.2.303.bin)
- [Board manifest](manifest.json) · [Checksums](SHA256SUMS)

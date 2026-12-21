# RTKBD-AirPlus ESP32-S3 N16R8 preview

This prerelease contains firmware version 1.2.284 built from RTKBD source
commit `df59505` with ESP-IDF 5.2.5. Hardware validation is pending.

| File | Purpose |
| --- | --- |
| `rtkbd-base-idf-full-airplus-1.2.284-preview.1.bin` | Complete 16 MB flash image for initial provisioning or recovery |
| `rtkbd-base-idf-ota-airplus-1.2.284-preview.1.bin` | ESP32-S3 application image for OTA on an AirPlus with the matching 16 MB partition table |
| `release-1.2.284-airplus-preview.1.json` | Board, source, flash ranges, image sizes, and SHA-256 hashes |
| `SHA256SUMS-airplus-1.2.284-preview.1` | Checksums for the published files |

The full image embeds the AirPlus factory profile, including the onboard
LC29H on UART2 (RX GPIO1, TX GPIO2), and initializes both OTA slots. Flash it
at offset `0x0` on an AirPlus ESP32-S3 N16R8. The OTA file is an application
image; upload it through the device's firmware update flow only after the
AirPlus partition table and factory profile are installed. The original
ESP32 WT32-ETH01 and T-Call images are for different chips and flash layouts.

Change the default portal password after first boot. The prerelease has not
been verified on physical AirPlus hardware.

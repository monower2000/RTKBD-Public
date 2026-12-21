# RTKBD Base Universal Firmware

Firmware release artifacts for the RTKBD universal base receiver.

## Latest release

- [RTKBD Base Universal Firmware 1.2.284](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284)

The local `release.json` lists the 1.2.284 OTA image and the separate 4 MB full-flash images for WT32-ETH01 and T-Call. Use the image for the connected board.

## AirPlus preview

The [AirPlus ESP32-S3 N16R8 prerelease](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284-airplus.1) contains a 16 MB full-flash image, a matching S3 OTA image, a manifest with the nine embedded partition ranges, SHA-256 checksums, and a [release README](airplus/v1.2.284-airplus.1/README.md). Its firmware reports version 1.2.284, but this image was built from RTKBD source commit `df59505` and has not been verified on hardware. Flash the full image at offset `0x0` on an AirPlus board only. The existing 4 MB images and OTA file are for the original ESP32 boards.

## Publishing rule

Every new board firmware publication must include exactly these deliverables:

1. A board-specific full flash image.
2. A matching OTA application image for the same chip target and version.
3. A manifest naming both images, the board, target, flash layout, sizes, and SHA-256 hashes.
4. A SHA-256 checksum file covering the full image, OTA image, manifest, and README.
5. A release README with flashing and OTA instructions.

Verify all checksums and partition ranges before publishing. Keep individual
partition payload archives out of firmware publications.

# RTKBD Base Universal Firmware

Firmware release artifacts for the RTKBD universal base receiver.

## Latest release

- [RTKBD Base Universal Firmware 1.2.284](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284)

The local `release.json` lists the 1.2.284 OTA image and the separate 4 MB full-flash images for WT32-ETH01 and T-Call. Use the image for the connected board.

## AirPlus preview

The [AirPlus ESP32-S3 N16R8 prerelease](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284-airplus.1) contains a 16 MB full-flash image, a manifest with the nine embedded partition ranges, and checksums. Its firmware reports version 1.2.284, but this image was built from RTKBD source commit `df59505` and has not been verified on hardware. Flash the full image at offset `0x0` on an AirPlus board only. The existing 4 MB images and OTA file are for the original ESP32 boards.

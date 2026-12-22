# RTKBD ESP-IDF 1.2.297 AirPlus preview

Built from [RTKBD source commit 2dc9d02](https://github.com/monower2000/RTKBD/commit/2dc9d02d6031f6089ba7a91b771fda79dd4559f5) with ESP-IDF 5.2.5. This preview contains the AirPlus ESP32-S3 N16R8 OTA app and matching full-flash image. Hardware validation is pending.

The NTRIP sender now holds one RTCM frame at a time and skips newer frames while that frame is blocked, preventing a multi-frame backlog from accumulating. See [AirPlus instructions and files](airplus/README.md) and the [preview OTA manifest](ota-manifest.json).

Install the full image first when migrating from an older partition layout. OTA alone cannot update partition tables. This preview is not the default OTA release.

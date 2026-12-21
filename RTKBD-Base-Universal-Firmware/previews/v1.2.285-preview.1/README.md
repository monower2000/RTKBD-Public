# RTKBD ESP-IDF 1.2.285 preview

One application source at [RTKBD commit 9579fcd32e](https://github.com/monower2000/RTKBD/commit/9579fcd32ebfe3f3aecfb263820836032a8f4c77) was compiled for two MCU targets. [WT32-ETH01](wt32-eth01/README.md) and [T-Call](tcall/README.md) use the **same ESP32 OTA app** and separate factory profiles in their 4 MB full images. [AirPlus](airplus/README.md) uses the ESP32-S3 N16R8 app and a 16 MB full image. Each board directory contains full flash, OTA, manifest, checksums, and instructions.

The [preview OTA manifest](ota-manifest.json) has separate ESP32 and ESP32-S3 entries. The default OTA manifest remains on 1.2.284 while physical validation is pending. Do not install the ESP32 image on AirPlus or the S3 image on classic ESP32 boards.

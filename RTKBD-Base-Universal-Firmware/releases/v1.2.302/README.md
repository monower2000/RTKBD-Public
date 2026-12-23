# RTKBD Base Universal Firmware 1.2.302 stable release

Stable release for five board profiles, built with ESP-IDF 5.2.5 from RTKBD source commit `937e48567e551fd049ba42f94975119dce7d863a`. The classic ESP32 OTA is shared by RTKBD-Air, RTKBD-Wire, and RTKBD-Cell. AirPlus and CellPlus have separate ESP32-S3 OTA images. Full-flash images are board-specific and include each board's factory profile. Hardware validation is pending.

<table>
<thead><tr><th>Board</th><th>OTA image</th><th>Full-flash image</th></tr></thead>
<tbody>
<tr><td>RTKBD-Air</td><td rowspan="3"><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/classic/rtkbd-base-idf-ota-esp32-1.2.302.bin">Shared ESP32 OTA</a></td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/classic/air/rtkbd-base-idf-full-air-1.2.302.bin">RTKBD-Air full image</a></td></tr>
<tr><td>RTKBD-Wire</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/classic/wire/rtkbd-base-idf-full-wire-1.2.302.bin">RTKBD-Wire full image</a></td></tr>
<tr><td>RTKBD-Cell</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/classic/cell/rtkbd-base-idf-full-cell-1.2.302.bin">RTKBD-Cell full image</a></td></tr>
<tr><td>RTKBD-AirPlus</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.302.bin">AirPlus S3 OTA</a></td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/s3/airplus/rtkbd-base-idf-full-airplus-1.2.302.bin">RTKBD-AirPlus full image</a></td></tr>
<tr><td>RTKBD-CellPlus</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.302.bin">CellPlus S3 OTA</a></td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/s3/cellplus/rtkbd-base-idf-full-cellplus-1.2.302.bin">RTKBD-CellPlus full image</a></td></tr>
</tbody>
</table>

Use OTA only on the matching MCU and board profile with a compatible installed partition layout. A full-flash image erases settings and logs. See each board manifest before flashing.

IMEI and operator are queried once during the boot-time status probe. RSSI is refreshed in command mode when the modem is inactive; probing is deferred until LTE fallback and no AT queries are sent during PPP.

[MCU-aware OTA manifest](https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/ota-manifest.json) · [Release metadata](https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/release.json) · [SHA-256 checksums](https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.302/RTKBD-Base-Universal-Firmware/releases/v1.2.302/SHA256SUMS)

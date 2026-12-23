# RTKBD Base Universal Firmware 1.2.301 stable release

Stable release for five board profiles, built with ESP-IDF 5.2.5 from RTKBD source commit `df73122cece503515bf870aa31e99144796f4cf4`. The classic ESP32 OTA is shared by RTKBD-Air, RTKBD-Wire, and RTKBD-Cell. AirPlus and CellPlus have separate ESP32-S3 OTA images. Full-flash images are board-specific and include each board's factory profile. Hardware validation is pending.

<table>
<thead><tr><th>Board</th><th>OTA image</th><th>Full-flash image</th></tr></thead>
<tbody>
<tr><td>RTKBD-Air</td><td rowspan="3"><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/classic/rtkbd-base-idf-ota-esp32-1.2.301.bin">Shared ESP32 OTA</a></td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/classic/air/rtkbd-base-idf-full-air-1.2.301.bin">RTKBD-Air full image</a></td></tr>
<tr><td>RTKBD-Wire</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/classic/wire/rtkbd-base-idf-full-wire-1.2.301.bin">RTKBD-Wire full image</a></td></tr>
<tr><td>RTKBD-Cell</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/classic/cell/rtkbd-base-idf-full-cell-1.2.301.bin">RTKBD-Cell full image</a></td></tr>
<tr><td>RTKBD-AirPlus</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.301.bin">AirPlus S3 OTA</a></td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/s3/airplus/rtkbd-base-idf-full-airplus-1.2.301.bin">RTKBD-AirPlus full image</a></td></tr>
<tr><td>RTKBD-CellPlus</td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.301.bin">CellPlus S3 OTA</a></td><td><a href="https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/s3/cellplus/rtkbd-base-idf-full-cellplus-1.2.301.bin">RTKBD-CellPlus full image</a></td></tr>
</tbody>
</table>

Use OTA only on the matching MCU and board profile with a compatible installed partition layout. A full-flash image erases settings and logs. See each board manifest before flashing.

Modem APN and enable settings persist to NVS. Blank password and SIM PIN inputs keep saved secrets. Operator, signal, and IMEI queries run before a data session starts.

[MCU-aware OTA manifest](https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/ota-manifest.json) · [Release metadata](https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/release.json) · [SHA-256 checksums](https://raw.githubusercontent.com/monower2000/RTKBD-Public/v1.2.301/RTKBD-Base-Universal-Firmware/releases/v1.2.301/SHA256SUMS)

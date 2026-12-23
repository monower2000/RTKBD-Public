# RTKBD Base Universal Firmware 1.2.298 stable release

Stable release for five board profiles. The classic ESP32 OTA is shared by RTKBD-Air, RTKBD-Wire, and RTKBD-Cell. AirPlus and CellPlus have separate ESP32-S3 OTA images. Full-flash images are board-specific and include each board's factory profile. Hardware validation is pending.

<table>
<thead><tr><th>Board</th><th>OTA image</th><th>Full-flash image</th></tr></thead>
<tbody>
<tr><td>RTKBD-Air</td><td rowspan="3"><a href="classic/rtkbd-base-idf-ota-esp32-1.2.298.bin">Shared ESP32 OTA</a></td><td><a href="classic/air/rtkbd-base-idf-full-air-1.2.298.bin">RTKBD-Air full image</a></td></tr>
<tr><td>RTKBD-Wire</td><td><a href="classic/wire/rtkbd-base-idf-full-wire-1.2.298.bin">RTKBD-Wire full image</a></td></tr>
<tr><td>RTKBD-Cell</td><td><a href="classic/cell/rtkbd-base-idf-full-cell-1.2.298.bin">RTKBD-Cell full image</a></td></tr>
<tr><td>RTKBD-AirPlus</td><td><a href="s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298.bin">AirPlus S3 OTA</a></td><td><a href="s3/airplus/rtkbd-base-idf-full-airplus-1.2.298.bin">RTKBD-AirPlus full image</a></td></tr>
<tr><td>RTKBD-CellPlus</td><td><a href="s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298.bin">CellPlus S3 OTA</a></td><td><a href="s3/cellplus/rtkbd-base-idf-full-cellplus-1.2.298.bin">RTKBD-CellPlus full image</a></td></tr>
</tbody>
</table>

Use an OTA image only on the matching profile and a device with a compatible partition layout. A full-flash image erases existing settings and logs. Review the board manifest and back up configuration before full flashing.

[MCU-aware OTA manifest](ota-manifest.json) · [Release metadata](release.json) · [SHA-256 checksums](SHA256SUMS)

Built with ESP-IDF 5.2.5 from RTKBD source commit `9e32a8d4f53c3270e9bd7ba7c097b8880b31d90b`.

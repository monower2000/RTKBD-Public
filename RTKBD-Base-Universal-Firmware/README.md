# RTKBD Base Universal Firmware

Firmware release artifacts for the RTKBD universal base receiver.

## Latest release

- [RTKBD Base Universal Firmware 1.2.284](https://github.com/monower2000/RTKBD-Public/releases/tag/v1.2.284)

The local `release.json` lists the 1.2.284 OTA image and the separate 4 MB full-flash images for WT32-ETH01 and T-Call. Use the image for the connected board.

## Latest OTA-only preview

The [1.2.298 OTA-only preview](previews/v1.2.298-preview.1/README.md) adds bounded heap and TLS heartbeat diagnostics and limits serial/persistent logs to warnings, errors, and faults. OTA files are organized by MCU family:

### Classic ESP32

- [WT32-ETH01 / T-Call OTA](previews/v1.2.298-preview.1/classic/rtkbd-base-idf-ota-esp32-1.2.298-preview.1.bin)

### ESP32-S3

- [AirPlus OTA](previews/v1.2.298-preview.1/s3/airplus/rtkbd-base-idf-ota-esp32s3-airplus-1.2.298-preview.1.bin)
- [CellPlus OTA](previews/v1.2.298-preview.1/s3/cellplus/rtkbd-base-idf-ota-esp32s3-cellplus-1.2.298-preview.1.bin)

The preview also includes an MCU-aware OTA manifest, per-board manifests, and checksums. It contains no full-flash images; use only on a device with the compatible existing partition layout. Hardware validation is pending and the default OTA manifest remains on 1.2.284.

## 1.2.297 NTRIP backpressure preview

The [1.2.297 all-board preview](previews/v1.2.297-preview.2/README.md) holds one RTCM frame in flight and skips later frames during TCP stalls to prevent a growing stale queue. It includes matching OTA and full-flash images for WT32-ETH01, T-Call, AirPlus, and CellPlus. Hardware validation is pending; the default OTA manifest remains on 1.2.284.

## CellPlus T-SIM7670G-S3 preview

The [1.2.288 preview](previews/v1.2.288-preview.1/README.md) contains a
T-SIM7670G-S3 SIM7670G variant. It is not the image for an A7670G board.
Use the matching board full image; hardware validation is pending.

## CellPlus A7670G wiring preview

The [1.2.289 preview](previews/v1.2.289-preview.1/README.md) selects the
T-A7670X-S3-Standard with A7670G and 2 MB quad PSRAM as the CellPlus release
board. LilyGO's schematic confirms modem UART GPIO5/4, DTR/RING GPIO7/6,
PWRKEY GPIO46, and the four-pin QWIIC UART CN5 on GPIO44/43 for the LC29H.
GPIO48/45 and PPS GPIO17 belong to the separate GPS shield header J3.
Modem RTS/CTS shares GPIO48/45 and is disabled in firmware; the application
console uses ESP-USB Serial/JTAG because QWIIC UART shares UART0 pads.
The portal now shows the A7670G PWRKEY polarity correctly. Hardware validation
is pending.

## TCP reconnect preview

The [1.2.290 preview](previews/v1.2.290-preview.1/README.md) bounds NTRIP and
remote-tunnel TCP connection attempts, bounds the tunnel handshake, and closes
the tunnel when remote credentials are unavailable. The in-code fallback DNS
addresses remain 1.1.1.1 and 8.8.8.8 when DHCP provides no DNS address.
Physical network testing is pending.

## CellPlus solar status preview

The [1.2.291 preview](previews/v1.2.291-preview.1/README.md) shows CellPlus
solar input in Battery Status. When solar input is detected and battery sense
voltage is near zero, the same row flashes red "No battery". The 1.2.291
prerelease includes full flash, OTA, manifest, SHA-256 checksums, and a README
for each of the four release boards. Battery presence detection still needs
hardware validation; the default OTA manifest remains on 1.2.284.

## Remote socket capacity preview

The [1.2.292 preview](previews/v1.2.292-preview.1/README.md) increases the
ESP-IDF lwIP socket budget to 24 and limits local portal clients to five.
AirPlus logs from 1.2.290 showed remote heartbeat and portal requests failing
to create sockets while NTRIP and the remote tunnel remained connected. The
new images leave socket capacity for those concurrent connections. Hardware
validation is pending; the default OTA manifest remains on 1.2.284.

## TLS memory and NTRIP reconnect preview

The [1.2.293 preview](previews/v1.2.293-preview.1/README.md) addresses an
AirPlus serial log where remote heartbeats initially succeeded, then TLS RSA
verification failed from an allocation error despite free PSRAM. mbedTLS now
uses the normal allocator, which can fall back to PSRAM on S3 and works on
classic ESP32 boards without PSRAM. NTRIP briefly waits through TCP send
backpressure and delays retry after closing a source mount. Hardware validation
is pending; the default OTA manifest remains on 1.2.284.

## Concurrent remote HTTP preview

The [1.2.294 preview](previews/v1.2.294-preview.1/README.md) removes the
shared HTTP mutex that made portal requests return 503 during heartbeats. It
extends remote tunnel response sends to nine seconds and waits 20 seconds
after a NTRIP source closes before retrying the mount. Each board includes
full flash, OTA, manifest, checksums, and README. Hardware validation is
pending; the default OTA manifest remains on 1.2.284.

## Expanded persistent logs preview

The [1.2.295 preview](previews/v1.2.295-preview.1/README.md) gives every
board the same partition offsets and sizes except logs. WT32-ETH01 and
T-Call have 192 KB of logs; AirPlus and CellPlus have 12,480 KB. The local
portal streams the complete log without the old 32 KB export cap. Migrating
from earlier partition tables requires a board-specific full flash, which
erases saved settings and previous logs. Hardware validation is pending; the
default OTA manifest remains on 1.2.284.

## Circular logs and network retry preview

The [1.2.296 preview.5](previews/v1.2.296-preview.5/README.md) retains the 4 KB
circular log and queued TCP backpressure fix. It also reconnects if a pending NTRIP
transmit backlog remains for two minutes, or if TCP reports a fatal error / the
16 KB queue fills. That bounds recovery when the stack accepts no further progress.
Hardware validation is pending; default OTA remains 1.2.284. Previews .1–.4 are superseded.

## Factory recovery Wi-Fi in 1.2.287 preview

The [1.2.287 preview.3](previews/v1.2.287-preview.3/README.md) adds the fixed
`RTKBD-RECOVERY` upstream STA profile with password `12345678` to
the identical `defaults.json` in every board's factory partition. Each board
keeps its hardware identity in a separate `board.json`. Slot 0 is read only and
cannot be disabled or overridden through user Wi-Fi profiles. Older full
images lack this factory entry, so an OTA update alone will not add it. Flash
the board-specific full image after backing up settings, or add the upstream
network to a user slot on an older installation. Hardware validation is
pending and the default OTA manifest still advertises 1.2.284.

## Unified 1.2.285 preview

The [1.2.285 preview](previews/v1.2.285-preview.1/README.md) is built from one
ESP-IDF source commit. WT32-ETH01 and T-Call share an identical ESP32 OTA app
and have board-specific full images; AirPlus uses an ESP32-S3 app and a 16 MB
full image. Each board directory includes full flash, OTA, manifest, SHA-256
checksums, and a README. Physical hardware validation is pending, so the
default OTA manifest continues to advertise 1.2.284.

## CellPlus and unified 1.2.286 preview

The [1.2.286 preview](previews/v1.2.286-preview.1/README.md) adds RTKBD-CellPlus
on the LilyGO T-A7670X-S3-Standard. It contains full flash, OTA, manifest,
SHA-256 checksums, and instructions for CellPlus, AirPlus, WT32-ETH01, and
T-Call. CellPlus uses the A7670G for LTE data through PPP and an external
LC29H BS on the board's QWUART port. The ESP32 boards continue to share one
OTA app; the two S3 boards have separate OTA apps because their PSRAM modes
differ. Hardware validation is pending and the default OTA manifest remains
on 1.2.284.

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

## MCU-aware OTA manifest

The shared [OTA manifest](ota-manifest.json) selects an application image by
ESP-IDF chip target, physical flash size, and optional board profile. The
original ESP32 builds use the 4 MB partition table with two 1,856 KB OTA
slots. AirPlus uses the ESP32-S3 16 MB table with two 8,064 KB OTA slots. Both
tables have the same partition names and roles. The application source is
shared, but each MCU target needs its own compiled image.

The currently published 1.2.284 T-Call full image contains an application
different from the standalone ESP32 OTA file. The shared manifest therefore
limits that OTA file to WT32-ETH01 until a common ESP32 application image has
been validated for both boards.

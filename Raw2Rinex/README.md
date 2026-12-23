# Raw2Rinex Android release

Raw2Rinex is an offline Android converter for SingularXYZ/ComNav static raw `.XYZ` recordings and RTCM3 streams to RINEX 3.04.

## Latest release

- [Download Raw2Rinex 2.2.6 release APK](https://github.com/monower2000/RTKBD-Public/releases/download/raw2rinex-v2.2.6/Raw2Rinex-2.2.6-release.apk)
- [Release page, debug APK, and SHA-256 checksums](https://github.com/monower2000/RTKBD-Public/releases/tag/raw2rinex-v2.2.6)

The app supports Full Multi-GNSS, Failsafe, and CSRS GPS + GLONASS + Galileo at 30-second intervals. RTCM raw is first in the input selector, followed by SingularXYZ raw. For recordings spanning more than one GPS date, the app enables a daily-output checkbox and date dropdown. Outputs are saved without a prompt under `/storage/emulated/0/RTKBD/output`. Optional ZIP export converts to RINEX first, then creates and validates the ZIP.

Created by Monower Sohel  
(c) rtkbd.com 2026

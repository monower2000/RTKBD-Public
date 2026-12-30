# RTKBD Raw2Rinex Android release

RTKBD Raw2Rinex is an offline Android converter for SingularXYZ/ComNav static raw `.XYZ` recordings and RTCM3 streams to RINEX 3.04.

## Latest release

- [Download RTKBD Raw2Rinex 2.3.0 release APK](https://github.com/monower2000/RTKBD-Public/releases/download/raw2rinex-v2.3.0/Raw2Rinex-2.3.0-release.apk)
- [Release page, debug APK, and SHA-256 checksums](https://github.com/monower2000/RTKBD-Public/releases/tag/raw2rinex-v2.3.0)

The converter supports Full Multi-GNSS, Failsafe, and CSRS GPS + GLONASS + Galileo output at 30-second intervals. RTCM raw is first in the input selector, followed by SingularXYZ raw. For recordings spanning more than one GPS date, the app enables a daily-output checkbox and date dropdown. Daily ZIP output keeps the selected date in its filename and finishes as `.zip`. Converter files are saved without a prompt under `/storage/emulated/0/RTKBD/Raw2Rinex/output`.

## Offline PPP

The PPP tab accepts a RINEX observation file. It analyzes the observation span and available dual-frequency systems, prepares precise products and ANTEX, and then enables local static float PPP processing. The processing uses 30-second epochs to limit memory use. A generated `.pos` solution can be exported from the app.

The PPP workflow is an initial implementation. APK compilation and native-library packaging were verified, but live product retrieval and end-to-end solution generation were not validated in this environment. Review PPP output before using it for surveying. Accuracy depends on the observation data, product availability, antenna calibration, and the model selected by the processing engine.

## Build details

Version 2.3.0 uses application ID `com.rtkbd.xyz2rinex`. Debug and release APKs include RTKLIB-based native PPP libraries for `armeabi-v7a`, `arm64-v8a`, `x86`, and `x86_64`. The release APK has the same signing certificate as 2.2.7.

Created by Monower Sohel  
(c) rtkbd.com 2026

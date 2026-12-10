# RTKBD MyGNSS

MyGNSS is an Android GNSS receiver and field data logger built around RTKLIB. It reads raw GNSS measurements from the device and can process positions using SPP, DGPS, or RTK when suitable observations and corrections are available. It supports NTRIP and TCP correction profiles, plus position, skyplot, and recording views.

## Download

- [Download the latest signed APK](https://github.com/monower2000/RTKBD-Public/releases/latest/download/rtkbd-mygnss-latest.apk)
- [Latest release notes](https://github.com/monower2000/RTKBD-Public/releases/latest)

The APK link stays the same when new versions are released.

## বাংলা ভিডিও নির্দেশিকা

- [ভয়েস ও ক্যাপশনসহ ৫৯ সেকেন্ডের পোর্ট্রেট অ্যাপ walkthrough](https://github.com/monower2000/RTKBD-Public/releases/latest/download/MyGNSS-Student-Guide-BN.mp4)
- [ভিডিওর বাংলা ক্যাপশন (SRT)](MyGNSS-Student-Guide-BN.srt)
- [বিস্তারিত বাংলা ব্যবহার নির্দেশিকা (PDF)](MyGNSS-User-Guide-BN.pdf)

## Data and limitations

App data is stored under `/storage/emulated/0/RTKBD/MyGNSS`, including profiles and recorded GNSS files. Raw-measurement and carrier-phase support depends on the Android device and its GNSS chipset; solution quality also depends on satellite visibility and correction data.

**Educational purpose only; not suitable for professional surveying.**

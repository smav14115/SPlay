# SPlay Android TV branding

This update adds the black/neon-purple SPlay launcher identity.

## Added resources
- `app/src/main/res/mipmap-mdpi/ic_launcher.png` through `mipmap-xxxhdpi`
- matching `ic_launcher_round.png` legacy launcher assets
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml`
- `app/src/main/res/drawable/ic_launcher_foreground.png`
- `app/src/main/res/drawable/ic_launcher_background.xml`
- `app/src/main/res/drawable-nodpi/banner.png` (320 × 180 Android TV banner)

## Manifest
The application now declares `android:icon`, `android:roundIcon`, and
`android:banner`. The existing `LEANBACK_LAUNCHER` intent filter was retained.

## Build
From the repository root, run:

    gradle assembleDebug

The debug APK is normally written to:

    app/build/outputs/apk/debug/app-debug.apk

No application logic, WebView URL, Gradle versions, or activity behaviour was changed.

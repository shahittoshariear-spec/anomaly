# Anomaly (PS5 Remote Play for Android) — Android App Icon Set

Repository: https://github.com/shahittoshariear-spec/anomaly

## Included Assets

1. **Google Play Store Listing (`play_store/ic_launcher-playstore.png`)**
   - `512 x 512 px`, 24-bit opaque sRGB PNG (full square, no rounded corners or outer shadows per Google Play Console specifications).

2. **Drop-In Android `res/` Resources (`res/`)**
   - `mipmap-anydpi-v26/ic_launcher.xml` & `ic_launcher_round.xml`: Adaptive launcher icons with `<background>`, `<foreground>`, and `<monochrome>` layers (Android 8.0+ adaptive & Android 13+ Material You themed icons).
   - `drawable/ic_launcher_background.xml`, `ic_launcher_foreground.xml`, `ic_launcher_monochrome.xml`: Resolution-independent Android VectorDrawables.
   - `mipmap-mdpi` through `mipmap-xxxhdpi`: Fallback raster PNGs (`ic_launcher.png`, `ic_launcher_round.png`, `ic_launcher_foreground.png`, `ic_launcher_background.png`, `ic_launcher_monochrome.png`).
   - `drawable-mdpi` through `drawable-xxxhdpi`: White-on-transparent notification status bar icons (`ic_stat_anomaly.png`).

3. **Master & Vector Sources (`source/`)**
   - `1024 x 1024 px` master PNG layers + scalable `ic_launcher_foreground.svg` and `ic_launcher_monochrome.svg`.

## Integration (`AndroidManifest.xml`)

Copy the contents of `res/` into `app/src/main/res/` and configure `<application>`:

```xml
<application
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round" ... >
```

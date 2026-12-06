# Modifications to Chiaki-ng

This project is a modified build of Chiaki-ng commit
`43728af2e639fecb8a7af1cd68c29820a40de973` (see `work/chiaki-ng`). The original source
is available at <https://github.com/streetpea/chiaki-ng>.

## Branding

- `android/app/build.gradle`: application id `app.anomaly.remoteplay`, version 1.10.0,
  arm64-v8a and armeabi-v7a, local signing.
- `android/settings.gradle`: project name `Anomaly`.
- `android/app/src/main/res/values/strings.xml`: app name and main title.
- `android/app/src/main/res/values/colors.xml`: dark/cyan theme matching the icon.
- `android/app/src/main/res/mipmap-*`, `ic_launcher_background.xml`: supplied Anomaly icon.
- File provider authority, log file prefix and exported-settings filename renamed to
  Anomaly.
- Added an **About Anomaly** entry with version, credits and license information.

## 1.0.1 crash and layout fixes

- `android/app/src/main/res/layout/activity_main.xml`: use fully-qualified class names for
  the two CoordinatorLayout behaviors. The previous `.main.*` names resolved against the
  application id (`app.anomaly.remoteplay`) instead of the code namespace
  (`com.metallic.chiaki`), causing a `ClassNotFoundException` while inflating the main
  activity.
- Added `android:fitsSystemWindows="true"` to the main, registration, manual console,
  registration progress, settings, PSN login and controller test layouts so Android 15
  edge-to-edge does not place toolbars under the status bar.
- `settings/ControllerTestActivity.kt`: require the full `SOURCE_GAMEPAD` flag instead of
  any matching source bit, so touchscreens are not listed as gamepads.

## 1.2.0 features and fixes

- Seven selectable themes (`common/Preferences.Theme`, `common/ThemeManager.kt`,
  `common/ThemedActivity.kt`, `ThemeOverlay.Anomaly.*` styles): Electric Violet (default),
  Anomaly Cyan, Graphite, Emerald, Rust, Honey and Lapiz. Activities apply the overlay
  before `super.onCreate` and recreate if the theme changes in Settings.
- Stream exit is now the stop action: an `OnBackPressedDispatcher` callback shuts the
  session down, shows a brief "Remote Play stopped" toast and finishes. No stop button was
  added to the stream UI.
- Fullscreen toggle: a Settings switch and an in-stream overlay icon control immersive
  system bars. Tapping the video surface shows the overlay, so controls remain reachable
  with fullscreen disabled.
- Battery/thermal improvements: motion sensors are now opt-in (default off) and sample at
  50 Hz instead of 250 Hz when enabled; the stream already uses hardware decoding and a
  SurfaceView, and still stops decoding when the activity pauses.
- Fixed overlay show/hide animations fighting each other.
- Fixed the PSN outlined button rendering with the dark primary color instead of the accent.
- Moved the PSN sign-in button above the Account ID field so it is visible without scrolling.
- Guarded the PSN WebView teardown if the activity was never fully created.
- Stopped using a per-toolbar theme context so toolbar colors inherit the selected theme.

## 1.1.0 features and bug fixes

- Virtual controls preference with four modes: always show, hide when a physical
  controller is connected, always hide, and ask every time Remote Play starts. The mode is
  resolved when a stream opens and reacts to controller connect/disconnect events.
- In-stream virtual-control switch is now session-only; it no longer overwrites the saved
  mode.
- `stream/LaunchAnimationView.kt`: animated logo entry transition (converging lines, pulse,
  radial burst and fade) wired into `StreamActivity`, plus a Settings preview.
- Registration progress/success screen replaces the live registration log. Success shows
  "Signed in successfully" and returns home after 1.6 seconds; failure keeps the log behind
  a "View details" button.
- Modern UI pass: dark surfaces, cyan accents, rounded cards, a redesigned empty state, a
  proper app bar with subtitle, restyled registration screen, and a manual-console card.
- Fixed duplicate registration setting `RESULT_OK` before the overwrite/discard choice, so
  discarding could still report success.
- Wrapped duplicate overwrite (delete + insert + manual-host assignment) in a Room
  transaction so it cannot delete a registration without saving the replacement.
- Fixed both touch-control fragments cancelling each other's input collector; each fragment
  now has its own job.
- Fixed the login-pin / quit / create-error dialogs being assigned to a shadowed local, which
  left the activity's dialog reference null and could stack dialogs.
- Ignored intentional session-quit events while the activity is paused, so backgrounding the
  stream no longer closes the activity instead of reconnecting on resume.
- Cleared virtual-control touch state when the controls are hidden, preventing stuck buttons.
- Moved the controller-test device filter to require the full `SOURCE_GAMEPAD` flag and use
  the single-argument `getMotionRange`, so it no longer lists touchscreens or misses ranges.
- Let volume keys through in the controller test screen.
- Fixed the duplicate `android:checked="true"` radio button that left both PS5 and PS4 8+
  visually selected.
- Refreshed the auto-bitrate flow when FPS or codec changes, not only resolution.
- Guarded the PSN sign-in WebView/thread against callbacks after the activity is destroyed.
- Made virtual-control visibility observation robust when fragments are restored before the
  stream ViewModel is initialised.

## New features

- `regist/PsnLoginActivity.kt` and `res/layout/activity_psn_login.xml`: in-app PSN OAuth
  sign-in. The redirect authorization code is exchanged for a token, the PSN user id is
  converted to the 8-byte account id and returned to the registration screen.
- `regist/RegistActivity.kt`, `res/layout/activity_regist.xml`: **Sign in to PlayStation
  Network** button which fills the PSN Account ID automatically.
- `settings/ControllerTestActivity.kt` and `res/layout/activity_controller_test.xml`:
  diagnostic screen showing connected gamepads, axis ranges and live key/motion events.
  Added to `res/xml/preferences.xml` and `SettingsFragment.kt`.
- `session/StreamInput.kt`: support for third-party HID gamepads:
  - D-pad events delivered as `KEYCODE_DPAD_*` key events
  - right-stick axes reported as `AXIS_RX`/`AXIS_RY` instead of `AXIS_Z`/`AXIS_RZ`
  - triggers reported as `AXIS_GAS`/`AXIS_BRAKE`
  - trigger ranges normalized from each axis's reported minimum/maximum, so pads that
    rest at -1 behave correctly

## Windows build fixes

These only affect the build environment; streaming behavior is unchanged.

- `CMakeLists.txt`, `lib/CMakeLists.txt`: use prebuilt OpenSSL static libraries from
  `android/app/src/main/cpp/openssl` instead of building OpenSSL as an external project.
- `cmake/JsoncExternalProject.cmake`, `cmake/MiniupnpcExternalProject.cmake`: copy headers
  into the include bridge instead of creating symbolic links, which fail without Windows
  developer mode.
- `lib/protobuf/CMakeLists.txt`: do not rewrite `PATH` when cross-compiling on a Windows
  host; CMake splits the Windows `PATH` on semicolons and the command fails.
- `android/app/build.gradle`: pass the bundled host `protoc` to CMake.
- Vendored host `protoc.exe` and generated `third-party/nanopb/generator/proto/nanopb_pb2.py`
  so the protocol bindings build without a system protoc.

## 1.3.0 interface changes

- `common/ThemeManager.kt`: palette resolution for previews and a shared overlay lookup.
- `settings/ThemePickerActivity.kt`, `settings/ThemePreviewAdapter.kt` and the associated
  layouts: full-screen theme picker with live preview.
- `common/ThemedActivity.kt`: captures the current screen and crossfades it into the
  rebuilt activity whenever the theme changes, including on return from Settings.
- `res/values/styles.xml`: seven per-palette alert-dialog themes and a themed popup menu,
  so dialogs and card menus follow the selected accent instead of Material defaults.
- `common/RegisteredHost.kt`, `common/ManualHost.kt`, `common/AppDatabase.kt`: optional
  `custom_name` columns, DAO updates and database migration 2 → 3.
- Console rename action in the card menu (`main/MainActivity.kt`,
  `main/DisplayHostRecyclerViewAdapter.kt`, `main/MainViewModel.kt`).
- `stream/LaunchAnimationView.kt`: rewritten launch sequence with theme-aware colors,
  impact rings, sparks and tap-to-skip.
- `main/MainActivity.kt`, `settings/SettingsActivity.kt` and layouts: direct settings icon,
  redesigned console cards, modernised settings and manual-entry screens, and no export
  section in preferences.

## Not yet implemented

- PSN holepunch / internet Remote Play (the desktop Chiaki-ng feature). The Android JNI
  and UI do not expose it in this build.

## v1.4.0 — latency

- `video-decoder.c`: request MediaCodec's `low-latency` path when configuring the
  decoder. Unsupported codecs ignore the key; devices that honour it stop holding an
  extra frame before rendering.
- `StreamActivity.kt`: throttle rumble. The previous observer called `cancel()` and
  restarted a one-second vibration on every rumble packet (up to 60 times per second) on
  the main thread, which is also the thread that dispatches controller key/motion events.
  Rumble is now only re-issued when the amplitude changes by 8/255 or after 400 ms.
  This removes a source of input hitching without changing the feel of the rumble.

Controller input itself was already event-driven: `StreamInput` calls
`session.setControllerState()` directly from `dispatchKeyEvent` and
`onGenericMotionEvent`, so no polling change was needed.

## v1.4.1 — startup crash fix

`libchiaki-jni.so` declares `liboboe.so` as a required shared library. A clean build
does not copy the prefab Oboe library into the APK (1.3.0 only had it as a leftover build
artifact), so `System.loadLibrary` failed at startup and the app closed immediately.

Fixed by checking the stripped Oboe library into
`android/app/src/main/jniLibs/<abi>/liboboe.so` for `arm64-v8a` and `armeabi-v7a`. These
are byte-identical to the files in the working 1.3.0 APK. Every ELF dependency of the
packaged libraries is now present in the APK for both ABIs.

## v1.5.0 — display-off survival and input overhead

- `StreamActivity.kt`: when `onPause()` happens because the display is not interactive
  (`PowerManager.isInteractive` false), the session is left running. Backgrounding the
  app with the screen on still pauses it. `FLAG_KEEP_SCREEN_ON` is also applied to the
  window in addition to the layout's `keepScreenOn`.
- `chiaki-jni.c` / `Chiaki.kt`: expose `chiaki_session_request_idr` as
  `ChiakiNative.sessionRequestIdr`. `StreamSession.attachToSurfaceView` calls it whenever
  the surface is (re)attached, so video resumes with a keyframe after the display returns
  instead of waiting for one or showing corruption.
- `StreamInput.kt`: cache `motionEnabled` once and only perform the display-rotation
  correction when motion controls are enabled. This removes a `WINDOW_SERVICE` lookup and
  `defaultDisplay.rotation` query from every controller event for gamepad-only use.

## v1.6.0 — automatic landscape

- `preferences.xml` / `strings.xml` / `Preferences.kt`: new General switch
  `stream_auto_landscape` ("Landscape when streaming"), default on.
- `StreamActivity.kt`: when the switch is on, `onCreate` sets
  `requestedOrientation = SCREEN_ORIENTATION_SENSOR_LANDSCAPE`. The activity already lists
  `orientation|screenSize` in `configChanges`, so this does not recreate it and the user
  can flip between the two landscape sides.

## v1.7.0 — remote-play diagnostics

- `manualconsole/RemotePlayProbe.kt`: sends the Chiaki SRCH discovery packet
  (`device-discovery-protocol-version:00030010`) to the entered host on UDP 9302, with a
  3 s timeout, and parses `host-name` / `host-type` from the reply.
- `EditManualConsoleActivity` + `activity_edit_manual.xml` + strings: **Test connection**
  button, result line, and a hint listing the ports to forward (UDP 9295-9299 and 9302).
  The field also accepts a pasted URL, whose scheme and trailing slash are stripped.
- `LaunchAnimationView`: duration 2600 ms -> 2100 ms.

## v1.7.1 — Bluetooth audio

- `audio-output.cpp`: the output used to request an exclusive low-latency Oboe stream and
  only log when that failed, which is what happened on A2DP. It now tries, in order,
  exclusive low-latency, shared low-latency, and shared default, and uses the first
  configuration that both opens and starts. Attributes are set to `Usage.Media` /
  `ContentType.Movie`. A failed open no longer attempts to start a null stream.
- `AudioOutputCallback::onErrorAfterClose`: on `ErrorDisconnected` (headphones or earbuds
  connected/removed) an atomic flag is set; `android_chiaki_audio_output_frame` reopens
  the stream on the new route from the session's audio thread, so the managed stream is
  never destroyed inside its own callback.

## v1.8.0 — in-app updates

- New `update` package:
  - `UpdateChecker`: fetches the latest GitHub release, parses tag, notes and the first
    `.apk` asset, and compares dotted versions.
  - `UpdateInstaller`: checks `canRequestPackageInstalls`, opens the unknown-sources
    screen when needed, downloads to `cacheDir/updates`, and hands the file to the system
    installer through the existing FileProvider.
  - `UpdateDialogs`: check flow, release-notes dialog, permission dialog, and a
    non-cancelable download dialog with a horizontal progress bar.
- `MainActivity`: daily startup check when `auto_check_updates` is on (new preference,
  default true), tracked with `last_update_check`.
- `SettingsFragment` / `preferences.xml`: "Check for updates" row and the auto-check
  switch; `DataStore` maps the new boolean key.
- Manifest: `REQUEST_INSTALL_PACKAGES`; `filepaths.xml` gains `cache-path updates/`.
- `MainActivity`: host list item animator set to 220 ms add/move, 180 ms change/remove.

## v1.9.0 — controller mapping and input latency

- **Configurable PS/Home/dock button.** Settings → *Controller PS / dock button* maps the
  key that pads such as the EASYSMX M20 send for their PS, Home or dock button to any of:
  PS (default), Options, Share, Touchpad click, L3, R3, L2, R2, Cross, Moon, Box, Pyramid,
  L1, R1, or nothing. `session/StreamInput.kt` intercepts `KEYCODE_BUTTON_MODE`,
  `KEYCODE_BUTTON_C`, `KEYCODE_HOME` and `KEYCODE_ASSIST` and substitutes the configured
  action; `Preferences.DockButton` and the `dock_button` key back the setting. The existing
  **Controller test** screen shows the raw key code, so the correct button can be confirmed
  before choosing a mapping.
- **Allocation-free controller state assembly.** `StreamInput.controllerState` used to
  build the merged state with two calls to the allocating `ControllerState.or` infix plus a
  `zip`/`toTypedArray` for every key and motion event. At a 125–250 Hz pad report rate that
  produced steady garbage and GC jitter on the input path. The merged state is now written
  into a single reusable instance; the touchpad click bit is still included and the
  rotation/motion rules are unchanged. The JNI side copies the state synchronously, so the
  reuse is safe.

## v1.10.0 — icon refresh and final polish

- Replaced the Android launcher resources with the new Anomaly icon set:
  adaptive background/foreground/monochrome vectors, `mipmap-anydpi-v26`, density PNGs
  (mdpi–xxxhdpi), round icons, notification icons and a regenerated `atv_banner.png`.
- `about_message` now takes `%1$s`; `SettingsFragment` passes `BuildConfig.VERSION_NAME`.
  `build.gradle` enables `buildConfig`, fixing the About dialog being stuck at 1.3.0.
- `StreamActivity.applySurfaceFrameRate()` calls
  `Surface.setFrameRate(maxFPS, FRAME_RATE_COMPATIBILITY_FIXED_SOURCE)` on API 30+ from
  the SurfaceHolder callback, so the display can match the stream's 30/60 fps rate instead
  of running at the panel maximum. This reduces power use and judder on high-refresh
  phones.

## Repository packaging

- Upstream `README.md` was preserved as `README.chiaki-ng.md`; the Anomaly README is the
  repository front page.
- Upstream `.github` workflows, issue templates and funding metadata were removed so that
  tagging this repository does not run Chiaki-ng's CI or release pipeline.
- The About dialog links to this repository instead of mentioning a local source folder.
- Both arm64-v8a and armeabi-v7a APK splits are built.
- `lib/protobuf/nanopb_pb2.py` is bundled and copied into the nanopb generator directory at
  configure time, because a fresh submodule checkout does not contain it and generating it
  requires protoc on `PATH`.
- OpenSSL 1.1.1w static libraries and a Windows `protoc` binary are vendored under
  `android/app/src/main/cpp/` for self-contained builds. Their licenses are included.

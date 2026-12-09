# WH Launchery — Android APK

This Android Studio project packages the **three original screens exported from your Stitch ZIP** in a full-screen Android WebView app:

- Home launcher
- Settings
- Radio player

Target layout: 7-inch head unit, 1024×600, landscape.

## Build APK with Android Studio

1. Open the `AndroidCarLauncher` folder in Android Studio.
2. Install Android SDK Platform 35 if Android Studio asks.
3. Use JDK 17 and let Gradle sync.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Find the debug APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- The Stitch HTML screens are preserved in `app/src/main/assets/screens/`; only their internal links were adjusted so the three pages navigate within the app.
- The Stitch screens load Tailwind CSS, fonts and some images from external URLs, so internet access is required for those remote resources.
- This is a WebView APK wrapper for the supplied Stitch UI, not a native reimplementation.
- The UI radio screen is not connected to the car's physical FM/AM tuner, CAN bus, steering-wheel keys, or vehicle APIs.
- The app declares Android HOME intent support; whether it can be selected as the default home app depends on the head unit's Android build.

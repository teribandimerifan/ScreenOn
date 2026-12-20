# Screen On
Companion to ScreenOff. Quick Settings tile + app that keeps the screen on (wake lock in a foreground service). Includes a one-shot "wake screen" activity: `adb shell am start -a app.screenon.WAKE`.

## Build the APK
- Android Studio: open this folder, then Build > Build APK(s).
- Command line (JDK 17 + Android SDK): `gradle :app:assembleDebug` -> app/build/outputs/apk/debug/app-debug.apk
- No PC: push to a GitHub repo; the included workflow builds the APK (Actions > Build APK > artifact).

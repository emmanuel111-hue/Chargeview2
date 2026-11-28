# CHARGEVIEW

Native Android (Kotlin, Jetpack Compose, Material 3, DataStore). Android 11+ (API 30), target 35.
No third-party dependencies beyond AndroidX.

## Build
1. Install Android Studio Ladybug (2024.2) or newer. Open the `ChargeView` folder.
2. Let Gradle sync (it downloads Gradle 8.9 and the Android SDK 35 platform if missing).
3. Debug APK: **Build > Build APK(s)**. Output: `app/build/outputs/apk/debug/app-debug.apk`.
4. Install: copy the APK to the phone and open it, or `adb install app-debug.apk`.

Command line (after Studio has synced once): `gradle wrapper` then `./gradlew assembleDebug`.

### Release APK
Create `keystore.properties` in the project root:
```
storeFile=/path/to/your.jks
storePassword=...
keyAlias=...
keyPassword=...
```
Then `./gradlew assembleRelease` (or Build > Generate Signed Bundle / APK).
Without that file the release build is unsigned and will not install.

## Make it open while charging
**Recommended (no special permissions):** Settings > Display > Screen saver > choose CHARGEVIEW,
then set "When to start" to while charging (wording varies by manufacturer).

**Optional faster launch:** In CHARGEVIEW > Settings turn on "Open when charging starts" and allow
"Display over other apps" and, on Android 14+, "Full-screen notifications". Without those,
a tap-to-open notification appears when the charger is connected.

## Android limits
- Apps cannot start screens from the background without permission (Android 10+). Hence the screensaver route.
- The charger-connected broadcast only reaches running processes, so the optional route uses a foreground service
  with a visible notification.
- A screensaver follows the phone's own rotation; forced landscape applies to the activity (Preview and instant launch).
- Android 15 tightened overlay-based launches; if instant launch does not fire on your device the
  notification or the screensaver still work.
- Wattage and charging speed are not reliably exposed by Android, so they are not shown.
- Brightness applies only while CHARGEVIEW is on screen.


## GitHub Actions
The workflow at `.github/workflows/build.yml` builds the debug APK on pushes to
`main`/`master`, pull requests, or when started manually from the Actions tab.
It installs Java 17, Android SDK Platform 35 and Build Tools 35.0.0, and accepts
Android SDK licences non-interactively. The generated `app-debug.apk` is uploaded
as the `ChargeView-debug-apk` workflow artifact.

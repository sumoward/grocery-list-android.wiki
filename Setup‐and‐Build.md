# Setup and Build

## Prerequisites

- **JDK 17** (CI uses Temurin 17)
- **Android SDK Platform 35** (`compileSdk = 35`, `targetSdk = 35`, `minSdk = 26` / Android 8.0+)
- **Android Build Tools 34.0.0**
- Android Studio (or command-line `ANDROID_HOME` configured)

The project uses Android Gradle Plugin `8.7.3`, Kotlin `2.0.21`, and KSP `2.0.21-1.0.28` via the included Gradle wrapper (`./gradlew` or `gradlew.bat`).

## Local Commands

```sh
# Run JVM unit tests (Categories, ListSections, Recurrence, ShareFormatter)
./gradlew testDebugUnitTest

# Build debug APK
./gradlew assembleDebug

# Run Android lint
./gradlew lint

# Install debug APK to a connected device or emulator
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

On Windows, replace `./gradlew` with `gradlew.bat`.

## Continuous Integration

GitHub Actions (`.github/workflows/android.yml`, workflow **Android checks**) runs automatically on every push to `master` and every pull request:

```sh
./gradlew --no-daemon --init-script .github/maven-central-mirror.init.gradle testDebugUnitTest assembleDebug lint
```

## App Metadata

- **Application ID:** `com.sumoward.grocerylist`
- **Current Version:** `0.2.0` (`versionCode = 2`)
- **Runtime Permissions:** None required (no dangerous permissions requested in `AndroidManifest.xml`)
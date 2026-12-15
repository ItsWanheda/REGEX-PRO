# Android App Build Guide

Regex Pro is packaged for Android with Capacitor. The native app contains the existing static web app under `src/`; no remote website is loaded at startup.

## Requirements

- Node.js 22 or newer
- Android Studio (for local IDE builds)
- Android SDK Platform 36 and Android Build Tools 36.0.0
- Java 21 (the CI build uses Temurin 21)

The app supports Android 7.0 (API 24) and newer through Capacitor 8.

## Build locally

From the repository root:

```bash
npm install
npm run android:add
npm run android:sync
npm run android:open
```

Run `npm run android:add` only once per local checkout. After changing files in `src/`, run:

```bash
npm run android:sync
```

In Android Studio, build the debug APK using **Build → Build Bundle(s) / APK(s) → Build APK(s)**. The generated APK is normally located at:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

The generated `android/` directory is intentionally ignored by Git; it can be regenerated from the tracked Capacitor configuration and package dependencies.

## Download the automated APK

The `.github/workflows/android-apk.yml` workflow builds an APK after relevant pushes to `main`, and can also be started manually:

1. Open the repository's **Actions** tab.
2. Select **Android APK**.
3. Open a successful run.
4. Download the `regex-pro-android-...` artifact ZIP.
5. Extract the ZIP and install `Regex-Pro-1.1.2.apk` on an Android device.

The workflow verifies the APK signature and publishes a SHA-256 checksum in the artifact.

## Installation notes

- On the phone, allow installation from the browser or file manager used to open the APK when Android prompts for permission.
- The APK is debug-signed and intended for direct testing/sideloading.
- A Google Play release should use a protected, long-lived release keystore and a signed Android App Bundle. Do not reuse or publish a debug signing key.
- App history, favorites, and saved editor state use the app's local browser storage. They are separate from the user's desktop browser storage and are removed if the app's data is cleared.

## App configuration

- Application ID: `com.itswanheda.regexpro`
- Display name: `Regex Pro`
- Web asset directory: `src/`
- Capacitor version: `8.6.2`
- Android minimum SDK: API 24
- Target/compile SDK: API 36

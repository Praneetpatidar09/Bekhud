# MUSE — Phase 1 foundation

MUSE is an offline-first Android music player. This starter project establishes the native Kotlin + Jetpack Compose app shell.

## Requirements

- Windows 10/11
- Android Studio (stable channel)
- JDK 17 (use Android Studio's bundled JBR)
- Android SDK Platform 35
- Android SDK Build-Tools installed through SDK Manager
- Spare Android device with Android 8.0 / API 26 or newer

## Open and run

1. Extract the ZIP to a normal writable folder, e.g. `C:\Dev\MUSE`.
2. Open Android Studio.
3. Choose **Open** and select the extracted `MUSE` folder (the one containing `settings.gradle.kts`).
4. If prompted, use the Gradle JDK bundled with Android Studio (JDK 17).
5. Allow Gradle sync to finish. The first sync requires internet to download build dependencies; the installed app itself will not need internet.
6. On the phone, enable Developer options and USB debugging.
7. Connect the phone by USB, accept the debugging prompt, and select it in Android Studio.
8. Press Run.

## Build an APK

In Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Expected output:
`app/build/outputs/apk/debug/app-debug.apk`


## Compatibility notes

- `minSdk = 26` means Android 8.0 and newer.
- `compileSdk = 35` and the pinned dependency versions are a conservative starter baseline, not a claim that these are the newest releases. Android Studio may recommend a compatible SDK or plugin update.
- No `INTERNET` permission is declared in the manifest.
- This Phase 1 shell does not scan or play music yet. Those are Phase 2 and Phase 3.
- Android 13+ uses `READ_MEDIA_AUDIO`; Android 12L and older use `READ_EXTERNAL_STORAGE` at runtime. We will implement this correctly in the scanner phase.
- Kiosk / Device Owner provisioning is deliberately not enabled in Phase 1.

## Phase 1 acceptance checklist

- [ ] Gradle sync succeeds
- [ ] App builds
- [ ] App installs on spare phone
- [ ] MUSE launch screen appears
- [ ] App can be closed normally

The ZIP intentionally omits the generated Gradle wrapper scripts/JAR. Use Android Studio's Gradle sync and Build menu for this first setup. If you want command-line builds later, generate the wrapper from Android Studio's Gradle task or an installed Gradle distribution.

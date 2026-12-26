# Carscope for Android

This is the Carscope web app wrapped as an Android app (Capacitor). I could not compile it in my
workspace (no Android SDK / blocked download hosts), so it is UNTESTED as an APK. Build it with
one of the two ways below.

## Way 1: GitHub builds it for you (no computer software needed)
1. Create a free GitHub account and a new empty repository.
2. Upload every file in this folder (keep the folders, including `.github/workflows`).
   Do not upload `node_modules`.
3. Open the repository's **Actions** tab. "Build Carscope APK" runs by itself (a few minutes).
4. Open the finished run, download **Carscope-apk**, unzip it and install `app-debug.apk` on your phone
   (allow "install unknown apps" for your browser/Files app when asked).

## Way 2: Android Studio on a computer
1. Install Node.js and Android Studio.
2. In this folder run: `npm install` then `npx cap sync android`
3. Open the `android` folder in Android Studio and wait for Gradle to finish.
4. Build > Build Bundle(s) / APK(s) > Build APK(s). The APK is in `android/app/build/outputs/apk/debug/`.

## First run
Open the app, tap the gear icon (Home screen, top right), paste your Anthropic API key and tap Save key.
The key stays on your phone. Every scan is billed to your Anthropic account, and the key is never
inside the APK, so you can share the APK without sharing your key (each person adds their own).

## Notes
- The in-app live camera works here, and the gallery button still lets you upload a photo.
- This is a debug-signed APK, fine for installing yourself. The Play Store needs a release-signed build.

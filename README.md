# FitLog Android App (APK Builder)

This project wraps the dark-mode **FitLog** exercise calendar app into a native Android app (`com.fitlog.app`) with OLED dark status/navigation bars, persistent local storage, and JSON import support.

## Option 1: Build the APK automatically on GitHub (no Android Studio needed)
1. Create a new free repository on GitHub and upload all files from this folder.
2. Open the **Actions** tab in your GitHub repo and run **Build FitLog APK** (or let it run automatically on push).
3. Download the **FitLog-debug-apk** artifact, unzip it, and install `app-debug.apk` on your Android phone.

## Option 2: Build the APK in Android Studio
1. Open this folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Find the compiled APK at `app/build/outputs/apk/debug/app-debug.apk`.

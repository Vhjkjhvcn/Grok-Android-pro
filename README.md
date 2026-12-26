# Grok Android Pro

Android WebView wrapper for the website configured in `MainActivity`.

## Requirements

- JDK 17
- Android SDK Platform 35
- Android SDK Build Tools 35.0.0

The project uses the Gradle 8.9 wrapper, so a separate Gradle installation is
not required. The app targets Android SDK 35 and supports Android 6.0 (API 23)
and newer.

## Configure the website

Change `START_URL` in
`app/src/main/java/com/vhjkjhvcn/grokandroidpro/MainActivity.java` to use a
different HTTPS or HTTP start page. The manifest enables internet access and
HTTP/HTTPS links remain in the WebView, while other link schemes are delegated
to an external app.

## Build the APK

From the repository root, run:

```sh
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
Open the project in Android Studio to build or install it on a device. GitHub
Actions also builds the APK on pushes and pull requests; download it from the
workflow run's artifacts.

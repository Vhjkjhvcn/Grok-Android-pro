# Grok Android Pro

Android WebView wrapper for the website configured in `MainActivity`.

## Build the APK

Install JDK 17 and Android SDK Platform 35, then run:

```sh
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
Open the project in Android Studio to build or install it on a device. GitHub
Actions also builds the APK on pushes and pull requests; download it from the
workflow run's artifacts.

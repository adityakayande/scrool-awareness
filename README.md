# Scroll Awareness

An Android app that tracks Instagram scrolling activity and helps users become more aware of their Reels consumption.

## Features

- Tracks scrolling activity while Instagram is in use.
- Shows a floating on-screen counter.
- Sends notifications with scrolling and watch-time updates.
- Provides daily goals and tracking settings.

## Download

Download the latest **Scroll Awareness APK** from the [Actions](../../actions/workflows/android-apk.yml) page:

1. Open the latest successful **Android APK** workflow run.
2. Scroll to **Artifacts**.
3. Download **scroll-awareness-debug-apk** and extract the APK.
4. Install the APK on your Android phone. You may need to allow installation from your browser or file manager.

The APK is a debug build generated automatically whenever code is pushed to the repository. Android may show a warning when installing apps from outside the Play Store.

## Setup

1. Install and open the app.
2. Follow the in-app prompts to enable its Accessibility service and notification permissions.
3. Allow the required background operation settings so tracking can continue while you use Instagram.

## Build from source

Requirements: JDK 17 and Android SDK.

```bash
git clone https://github.com/adityakayande/scrool-awareness.git
cd scrool-awareness
./gradlew assembleDebug
```

The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

## Privacy

The app uses Android's Accessibility Service to detect scrolling activity in Instagram. Review the source code and Android permissions before enabling the service.

## Tech stack

Kotlin · Android SDK · Android Accessibility Service

# Sweet Match

A small, offline-friendly matching game wrapped with Capacitor for Android.

## Build the debug APK

The GitHub Actions workflow builds the app on every push and when run manually.
Download `sweet-match-apk` from the workflow run's **Artifacts** section.

To build locally, install Node.js 24 and Java 21, then run:

```sh
npm ci
npx cap add android
npm run android:debug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

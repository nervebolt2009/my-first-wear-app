## Build and run the Wear OS sample

This repository contains a minimal Wear OS app skeleton.

To open and run it locally:

- Open the project in Android Studio (recommended). Android Studio will download required SDKs and Gradle plugins.
- Or, if you have the Android SDK and `gradle` installed, run:

```bash
./gradlew assembleDebug
```

Notes:
- A proper Android SDK (with Wear system images/emulator or a physical Wear device) is required to build and run the app.
- Codespaces usually do not include Android build tooling or emulators — open the project in Android Studio on your machine for the easiest verification.

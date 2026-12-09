QUADRANS VI - Native Android project

This project wraps the supplied Quadrans VI index.html in an Android WebView.
The HTML is bundled in app/src/main/assets, so the app does not require hosting
or an internet connection for its local clock interface.

PROJECT ROOT CONTENTS
- app/                 Android application and bundled HTML
- build.gradle         Android Gradle Plugin declaration
- settings.gradle      Gradle project settings
- gradle.properties    Gradle settings

UPLOAD INSTRUCTIONS
Upload the CONTENTS of this quadrans_android folder to the ROOT of the GitHub
repository. Do not upload the outer quadrans_android folder as an extra level.
Keep the existing .github/workflows/build-apk.yml workflow in your repository.

The repository root should contain app/, build.gradle, settings.gradle and
gradle.properties, alongside .github/workflows/build-apk.yml.

The GitHub Actions workflow should run Gradle assembleDebug from this root.
The generated debug APK is app/build/outputs/apk/debug/app-debug.apk.

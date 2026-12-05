SANDEEP FARMBOOK ANDROID PROJECT

This archive is arranged with the Android project at the repository root.
For GitHub Actions to detect the build workflow, the repository must contain
.github/workflows/android-apk.yml at its ROOT (not inside a nested project folder).

The workflow builds a debug APK and publishes it as an Actions artifact named
Sandeep-FarmBook-APK.

Important: uploading this ZIP as a single file to GitHub does NOT unpack it.
The project files must be extracted and uploaded so that app/, build.gradle,
settings.gradle, gradle.properties, and .github/ appear at the repository root.

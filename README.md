# Infinite Space Explorer
This is a "toy" project made in order to understand better how to develop a mobile game. It uses cocos2d-x for the sake of begin cross-platform (even though it only uses two platforms: iOS and Android) and tries to use modern C++ techniques.

## Android Port Notes

The Android Studio project under `proj.android-studio` has been updated to build with a modern Android toolchain:

- Android Gradle Plugin `8.5.2`
- Gradle `8.7`
- `compileSdk` / `targetSdk` `34`
- Android NDK `28.2.13676358`

### Debug Build

From `proj.android-studio`:

```powershell
$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'
$env:Path="$env:JAVA_HOME\bin;$env:Path"
cmd /c gradlew.bat assembleDebug --console=plain
```

The generated debug APK is:

- `proj.android-studio/app/build/outputs/apk/debug/SpaceExplorerPort-debug.apk`

### Important Limitation

This repo currently only contains Android prebuilt native libraries for `armeabi-v7a`. That means the imported game can now be built and packaged for debug on Android, but it is **not Play Store ready yet** because Google Play requires 64-bit native support, typically `arm64-v8a`, for apps that ship native code.


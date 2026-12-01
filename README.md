# Mechanical Heart / 机械攻心

Unity Android Gradle export for PICO VibeLab. The build uses
Unity 6000.3.22f1, IL2CPP, arm64-v8a, Android SDK 36, and NDK 27.2.12479018.

The locally compiled native binary and its metadata are recorded in
`.vibelab-prebuilt.json`. With the Unity-bundled toolchain, the local
verification ran `:launcher:assembleRelease` and confirmed
`:unityLibrary:buildIl2Cpp SKIPPED`. The local APK is stored separately.

Version 1.3 (Android version code 2) uses package ID `com.damao.jixiegongx`. Video see-through, room capture,
and Multiview are enabled in the exported manifest.

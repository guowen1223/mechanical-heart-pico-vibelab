# Mechanical Heart

Unity 6 Android Gradle export prepared for PICO VibeLab. The repository root is the exported Gradle project; submit the GitHub repository URL and the full 40-character commit ID shown by `git rev-parse HEAD`.

## Build configuration

- Unity: `6000.3.22f1`, Gradle template 22
- Scripting backend: IL2CPP; ABI: `arm64-v8a`
- Android SDK: compile / target 36; minimum 29
- NDK: `27.2.12479018`
- Application ID: `com.damao.jixiegongx`
- Release entry point: `com.unity3d.player.UnityPlayerActivity`
- Release output: one APK from the `launcher` application module

The precompiled `libil2cpp.so` is required by VibeLab and is 90,183,936 bytes, below GitHub's 100 MB per-file limit. IL2CPP intermediate sources, local build outputs, APKs, signing keys, and local SDK configuration are not included. Unity's generated toolchain paths in the Gradle project properties are preserved for the PICO build service.

## Local release build

Use the Android SDK and JDK bundled with the same Unity editor version as the export. Set `$androidPlayer` to that editor's `Editor/Data/PlaybackEngines/AndroidPlayer` directory, then run from the repository root:

```powershell
$androidPlayer = '<Unity installation>/Editor/Data/PlaybackEngines/AndroidPlayer'
$env:ANDROID_HOME = Join-Path $androidPlayer 'SDK'
$env:ANDROID_SDK_ROOT = $env:ANDROID_HOME
& (Join-Path $androidPlayer 'OpenJDK/bin/java.exe') `
    -cp (Join-Path $androidPlayer 'Tools/gradle/lib/gradle-launcher-9.1.0.jar') `
    org.gradle.launcher.GradleMain :launcher:assembleRelease --console=plain --no-daemon
```

## Verification

The export was built successfully on Windows before and after cleanup. The final build skipped IL2CPP compilation and matched the pre-cleanup native libraries and `global-metadata.dat`; APK alignment checks passed. No file in this repository exceeds 100 MB. VibeLab cloud-build acceptance and headset runtime testing remain to be verified on the platform.

The export includes binary Unity player data required by the game. This is a Gradle submission project, not a source-only Unity project; any publication or redistribution of bundled game assets remains subject to the applicable rights and licenses.

# Building from Source

This page covers local builds of the debug APK, the exact toolchain the CI uses, and how to produce a signed release if you need one.

---

## Toolchain

| Tool | Version / requirement |
| --- | --- |
| JDK | 17 (CI uses Temurin 17; the Gradle/AGP config targets Java 17) |
| Android SDK | Platform **36**, Build-Tools **36.0.0**, platform-tools |
| Gradle | 8.13, via the included wrapper (do not install separately) |
| Android Gradle Plugin | 8.13.2 (from the version catalogue) |
| Python for Chaquopy | A 64-bit Python 3 with `pip`/`venv` on `PATH`; CI pins **3.11** |
| Kotlin | 2.2.20 |
| Disk | A few GB for Gradle caches + Android SDK |
| Network | Required for the first dependency resolution and Chaquopy artifacts |

> The app targets **Java 17 bytecode**. Building with a newer JDK may work, but JDK 17 is the supported and tested configuration. Using an older JDK (11 or below) fails.

---

## 1. Clone

```bash
git clone https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE.git
cd OFFLINE-PYTHON-IDE
```

The GitLab mirror, if you use it, is `https://gitlab.com/lenkasunil722/offline-python-ide.git`.

---

## 2. Install the Android SDK pieces

If you already have Android Studio, its SDK Manager can install these. Otherwise, with command-line tools:

```bash
sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0"
```

Point Gradle at the SDK in either way:

- export `ANDROID_HOME` (or `ANDROID_SDK_ROOT`) to the SDK directory, or
- create `local.properties` at the repo root (git-ignored):

```properties
sdk.dir=/path/to/Android/Sdk
```

Accepted licenses are required; an unaccepted license fails the build with a clear SDK error.

---

## 3. Provide a build Python

Chaquopy runs a host Python during the build to prepare the embedded interpreter:

```kotlin
chaquopy {
    defaultConfig {
        version = "3.11"
        buildPython(System.getenv("CHAQUOPY_BUILD_PYTHON") ?: "python3")
    }
}
```

- Default: `python3` from `PATH`.
- Override:

```bash
export CHAQUOPY_BUILD_PYTHON=/usr/bin/python3.11
```

- The interpreter must be 64-bit and able to create virtual environments. On minimal Linux images install `python3-venv`/`python3-pip`.
- The **target** runtime is always Python 3.11; only the *build* interpreter is configurable.

Check it:

```bash
python3 --version
python3 -c "import venv, pip; print('ok')"
```

---

## 4. Build

```bash
./gradlew :app:assembleDebug
```

On Windows:

```bat
gradlew.bat :app:assembleDebug
```

Output:

```
app/build/outputs/apk/debug/app-debug.apk
```

First build downloads Gradle 8.13, AGP, Compose, Hilt, Chaquopy, and the Python runtime artifacts; expect several minutes and a few hundred MB of caches.

### Useful variants

```bash
./gradlew :app:assembleDebug --stacktrace    # verbose failures
./gradlew :app:clean :app:assembleDebug      # full rebuild
./gradlew :app:installDebug                  # install to a connected device
```

`gradle.properties` already sets:

```properties
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
```

If the build runs out of memory, raise `-Xmx`.

---

## 5. Install on a device

With platform-tools and USB debugging:

```bash
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Or let Gradle do it:

```bash
./gradlew :app:installDebug
```

### Supported ABIs

```kotlin
ndk { abiFilters += listOf("arm64-v8a", "x86_64") }
```

- `arm64-v8a` — nearly all modern phones and tablets.
- `x86_64` — emulators, some tablets, ChromeOS.

64-bit system images are required; 32-bit-only devices are unsupported.

### Emulator

Use an `x86_64` AVD with Android 8.0+ and hardware acceleration where available. Chaquopy's Python is a native library, so an ABI mismatch shows up as an install or startup failure rather than a Gradle error.

---

## 6. Tests and lint

```bash
./gradlew :app:testDebugUnitTest          # JVM unit tests (incl. 1M property cases)
./gradlew :app:lintDebug                   # Android lint
./gradlew :app:assembleDebugAndroidTest    # compile instrumentation APK
./gradlew :app:connectedDebugAndroidTest   # run instrumentation on device/emulator
```

The CI runs the first three plus `assembleDebug`, but not `connectedDebugAndroidTest` (no emulator in the job). See [Testing](Testing).

---

## 7. Build configuration reference

### Root `build.gradle.kts`

Declares plugins with `apply false`; versions come from `gradle/libs.versions.toml`.

### `settings.gradle.kts`

```kotlin
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "OfflinePythonIde"
include(":app")
```

`FAIL_ON_PROJECT_REPOS` means adding repositories in module build files will fail the build.

### `app/build.gradle.kts` highlights

```kotlin
namespace = "dev.cue.offlinepythonide"
compileSdk = 36
defaultConfig {
    applicationId = "dev.cue.offlinepythonide"
    minSdk = 26
    targetSdk = 36
    versionCode = 1
    versionName = "1.0.0"
}
compileOptions { sourceCompatibility = JavaVersion.VERSION_17; targetCompatibility = JavaVersion.VERSION_17 }
kotlinOptions { jvmTarget = "17" }
packaging {
    resources { excludes += setOf("META-INF/DEPENDENCIES", "META-INF/LICENSE*", "META-INF/NOTICE*") }
    jniLibs { useLegacyPackaging = true }
}
testOptions { unitTests.isIncludeAndroidResources = true }
```

- There is **no signing configuration**; every Gradle build is debug-signed.
- `kapt { correctErrorTypes = true }` supports Hilt.
- Compose is enabled via `buildFeatures`.

### Version catalogue

`gradle/libs.versions.toml` is the single source for plugin/library versions. Update it rather than hardcoding versions in build files.

---

## 8. Optional: producing a signed release

The repository intentionally contains no keystore or signing secrets. To produce a production-signed APK locally:

1. Create a keystore:

```bash
keytool -genkeypair -v -keystore release.jks -alias app \
  -keyalg RSA -keysize 4096 -validity 10000
```

2. Add a `signingConfigs` block and reference it from `buildTypes.release` in `app/build.gradle.kts`, reading credentials from environment variables or a local properties file.
3. Build:

```bash
./gradlew :app:assembleRelease
```

4. Keep the keystore and passwords out of Git (`.gitignore` already excludes `*.apk`, but not `*.jks` — add it).

For CI, store the keystore and passwords as encrypted repository secrets and decode them in a workflow step. The current workflow does **not** do this; it publishes debug builds only.

> Debug and release signatures are different. Switching between them requires uninstalling the previous app, which deletes local projects and packages.

---

## 9. Common build problems

| Symptom | Cause / fix |
| --- | --- |
| `SDK location not found` | Set `ANDROID_HOME` or `local.properties` |
| `Failed to install the following Android SDK packages` | Accept licenses, install platform 36 / build-tools 36.0.0 |
| `sdkmanager: command not found` | cmdline-tools not on `PATH`; the CI now uses `android-actions/setup-android` |
| `Python not found` / Chaquopy build error | Install a 64-bit Python 3 with venv; set `CHAQUOPY_BUILD_PYTHON` |
| `Unsupported class file major version` | Use JDK 17 |
| `Could not resolve …` | First build needs network; corporate proxies need Gradle config |
| `OutOfMemoryError` | Increase `org.gradle.jvmargs` |
| `Execution failed for task ':app:lintDebug'` | Read the lint report at `app/build/reports/lint-results-debug.html` |
| APK install fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Different signing key; uninstall the old app |
| `INSTALL_FAILED_NO_MATCHING_ABIS` | Device ABI not in `arm64-v8a`/`x86_64` |

More in [Troubleshooting & FAQ](Troubleshooting-and-FAQ).

---

## 10. Relationship to CI

The GitHub Actions workflow (`.github/workflows/android-release.yml`) performs the same steps on `ubuntu-latest`:

1. JDK 17 (Temurin),
2. Gradle cache,
3. Python 3.11,
4. `android-actions/setup-android` with platform 36 and build-tools 36.0.0,
5. `testDebugUnitTest`, `lintDebug`, `assembleDebugAndroidTest`, `assembleDebug`,
6. rename the APK, upload it, and create a GitHub Release.

See [CI & Releases](CI-and-Releases).

---

## Related pages

- [Testing](Testing) — what the build runs.
- [CI & Releases](CI-and-Releases) — the automated pipeline.
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — error catalogue.

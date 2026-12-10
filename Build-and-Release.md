# Build and Release

## Toolchain

Every version is pinned in `gradle/libs.versions.toml` and was checked against Google Maven or
Maven Central when the project was created.

| Component | Version | Note |
|---|---|---|
| Android Gradle Plugin | 8.13.2 | latest 8.x |
| Gradle | 8.14.8 | wrapper committed |
| Kotlin | 2.5.0 | |
| JDK | 17 | |
| compileSdk / targetSdk | 36 | |
| minSdk | 24 | Android 8.0 |
| Compose BOM | 2026.05.00 | holds all Compose versions |
| Media3 (ExoPlayer) | 1.11.1 | `minCompileSdk 36` — exactly at our ceiling |
| navigation-compose | 2.9.8 | |
| lifecycle | 2.9.4 | |
| activity-compose | 1.10.1 | |
| core-ktx | 1.16.0 | |
| datastore-preferences | 1.1.7 | |
| kotlinx-serialization-json | 1.13.0 | |
| kotlinx-coroutines | 1.11.0 | |

### Why AndroidX is not on the newest release

The 2026.11 / 2026.12 releases of Compose, Navigation and Lifecycle require `compileSdk 37`
**and** AGP 9.1+. AGP 8.13 tops out at 36. Pinning the newest fails at `checkDebugAarMetadata`:

```
Dependency 'androidx.navigation:navigation-compose-android:2.10.2' requires libraries and
applications that depend on it to compile against version 37 or later of the Android APIs.
```

Media3 1.11.1 is the one dependency sitting on the boundary: its AAR metadata declares
`minCompileSdk=36`, which this project meets.

## Gradle configuration

```kotlin
android {
    namespace = "com.hex.gitaodia"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.hex.gitaodia"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0.0"
    }

    androidResources { noCompress += "mp3" }
    buildFeatures { compose = true }
}

kotlin {   // outside android { }, which is the usual mistake
    compilerOptions { jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17) }
}
```

No KSP, no KAPT, no annotation processor anywhere — which removes the usual version lockstep
between Kotlin and KSP.

## Building locally

```bash
./gradlew :app:assembleDebug
```

Needs JDK 17, Android SDK platform 36, build-tools 36.0.0.

A fresh clone builds a **silent** app because the audio is not committed:

```bash
python3 tools/fetch_audio.py 600
python3 tools/build_audio_assets.py
./gradlew :app:assembleDebug
```

## Continuous integration

`.github/workflows/android.yml` — on push to `main` and manual dispatch.

**Permissions:** `contents: write` for release creation.
**Concurrency:** grouped per ref, `cancel-in-progress: true`.

| # | Step | Detail |
|---|---|---|
| 1 | Check out | `actions/checkout@v4` |
| 2 | JDK 17 | `actions/setup-java@v4`, Temurin |
| 3 | Gradle | `gradle/actions/setup-gradle@v4` |
| 4 | Cache audio | `actions/cache@v4` on `build/audio-src`, key `audio-<hash of fetch_audio.py>` |
| 5 | Fetch audio | up to 4 attempts × 600 s, succeeds only on exit 0 |
| 6 | Build assets | asserts alignment, copies, writes manifest |
| 7 | Assemble | `./gradlew :app:assembleDebug --no-daemon --stacktrace` |
| 8 | Name APK | `GitaOdia-<version>.apk` |
| 9 | Upload artifact | 30-day retention |
| 10 | Publish release | `gh release create v<version>-b<run>` |

### Observed timings

| Run | Duration | Why |
|---|---|---|
| First (cold) | 2 m 30 s | 116 MB audio download dominates |
| Later (warm cache) | under 1 min | audio restored from cache |

### Release tags

`v<versionName>-b<run_number>`, e.g. `v1.0.0-b1`. The run number means repeated builds of the
same version never collide.

## Signing

The workflow produces a **debug-signed** APK: it installs and runs anywhere, but the debug key
is generated per runner, so each build has a different signer and it is not distribution-ready.

A store-bound build needs, as the owner's step: a keystore in repository secrets, a
`signingConfigs` block, a `release` build type referencing it, `bundleRelease` for an AAB, and
an R8 decision (currently `isMinifyEnabled = false`). None of that is configured here on
purpose — a committed keystore is a security incident.

## Versioning

```kotlin
versionCode = 1          // must increase for every published build
versionName = "1.0.0"    // appears in the APK filename and the release title
```

| versionName | versionCode | Change |
|---|---|---|
| 1.0.0 | 1 | first Odia-only build |

## Repository permissions for automation

If you wire this up on a fresh account:

- **Contents: Read and write** — to push code.
- **Workflows: Read and write** — without it, any push touching `.github/workflows/` is rejected
  even when Contents is correct.
- The App must be **installed** on the repository, not merely authorized. Authorization
  identifies the user; installation grants permissions. An authorized-only app produces
  `403 Resource not accessible by integration` on every write.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

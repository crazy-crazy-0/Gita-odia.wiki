# Troubleshooting

Every problem below was hit while building this project. Symptom, cause, fix.

---

## Build

### `requires libraries and applications that depend on it to compile against version 37`

```
Dependency 'androidx.navigation:navigation-compose-android:2.10.2' requires libraries and
applications that depend on it to compile against version 37 or later of the Android APIs.
```

**Cause:** the newest AndroidX releases need `compileSdk 37` and AGP 9.1+, which AGP 8.13 does
not support.

**Fix:** keep Compose BOM `2026.05.00`, navigation-compose `2.9.8`, lifecycle `2.9.4`. Do not
bump these without also moving to AGP 9.

---

### `Unresolved reference: compilerOptions`

**Cause:** the `kotlin { compilerOptions { … } }` block was placed inside `android { }`.

**Fix:** move it to the top level of `app/build.gradle.kts`.

---

### `Could not resolve plugin artifact 'com.android.application:…'`

**Cause:** Gradle could not reach Google Maven. Behind a proxy, Gradle does not read
`HTTPS_PROXY` the way `curl` does.

**Fix:**

```bash
./gradlew :app:assembleDebug \
  -Dhttps.proxyHost=<host> -Dhttps.proxyPort=<port> \
  -Dhttp.proxyHost=<host>  -Dhttp.proxyPort=<port>
```

---

### `Unable to start the daemon process` / heap errors

**Cause:** `org.gradle.jvmargs=-Xmx2048m` on a machine without 2 GB free.

**Fix:**

```bash
./gradlew :app:assembleDebug -Dorg.gradle.jvmargs="-Xmx1024m -XX:MaxMetaspaceSize=512m"
```

Add `-Dkotlin.compiler.execution.strategy=in-process` on low-memory machines.

---

### Build hangs at `mergeDebugGlobalSynthetics`

**Cause seen in practice:** the task had zero inputs and was blocked on a worker child process
that never returned. Reproducible even with `--offline`, which rules out downloads.

**Fix:** skip it — it has nothing to do on this project.

```kotlin
tasks.matching { it.name == "mergeDebugGlobalSynthetics" }.configureEach { enabled = false }
```

Do not commit the workaround; on a normal machine the task finishes in milliseconds.

---

### Build stalls at `mergeExtDexDebug` on a slow filesystem

**Cause:** dexing hundreds of library jars over a network filesystem is I/O bound.

**Fix:** build on local disk with a local Gradle home. CI does this by default, so if it only
happens locally, moving the project off the network share is enough.

---

## CI

### `Permission to <owner>/<repo>.git denied` (403)

**Cause:** the GitHub App is **authorized but not installed**. Authorization identifies the
user; installation grants repository permissions.

**Diagnose:** `gh api /user/installations --jq '.total_count'` — `0` means not installed.

**Fix:** install the app on the repository with **Contents: Read and write**.

---

### Push rejected only for `.github/workflows/…`

**Cause:** GitHub blocks workflow changes without the **Workflows** permission.

**Fix:** add `Workflows: Read and write` to the installation.

---

### `could not download the full audio corpus`

**Cause:** the fetch step exhausted its four attempts — usually transient network trouble or
upstream rate limiting.

**Fix:** re-run the job. The step is resumable, so it only fetches what is missing.

---

## Data

### The app opens but every chapter is blank

**Cause:** `assets/data` missing from the APK.

**Fix:** confirm `app/src/main/assets/data/index.json` exists, then rebuild.

---

### Play button never appears

**Cause:** `assets/audio/manifest.json` missing, so `audioFor()` returns null everywhere.

**Fix:**

```bash
python3 tools/fetch_audio.py 600
python3 tools/build_audio_assets.py
```

---

### Audio plays the wrong verse

**Cause:** the numbering invariant broke — a source dataset whose extra record per chapter is
not a colophon.

**Fix:** `build_audio_assets.py` should already have failed. If it did not, the data was copied
by hand; regenerate with the script.

---

### Devanagari appears anywhere in the app

**Cause:** the data was not regenerated after a change.

**Fix:** `python3 tools/prepare_data.py`. It exits non-zero if any Devanagari letter survives.

---

### `prepare_data.py` wiped the translations

**Cause:** it was run twice. The script reads the **source** schema (a `versions` map); the
converted schema is flat (`tr` on the verse), so a second run finds no translations.

**Fix:** restore the source and run once.

```bash
git checkout -- app/src/main/assets/data/od app/src/main/assets/data/sa
python3 tools/prepare_data.py
```

---

## Playback

### Playback continues after leaving the verse

Fixed in 1.0.0. If you see it, you are on an older build.

### The shloka repeats and pause does nothing useful

Also fixed in 1.0.0 — the old ended-state handler rewound the player while `playWhenReady` was
still true.

---

## Environment

### `gradlew: Permission denied`

`chmod +x gradlew`. Git preserves the exec bit; it is lost only when a file passes through an
archive that drops it, which is why the workflow sets it explicitly.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

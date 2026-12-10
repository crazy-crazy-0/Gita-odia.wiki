# Recitation Audio

Every verse can be played as Sanskrit chanting. No explanation is spoken — the recording is
the shloka alone, and it repeats while the verse page stays open.

The chant is Sanskrit, so it is identical whichever script you read. Nothing here needed
converting.

## The corpus

| | |
|---|---|
| Source | [`gita/gita`](https://github.com/gita/gita), `data/verse_recitation/{chapter}/{verse}.mp3` |
| Files | 701, one per canonical verse |
| Format | MP3, 32 kbps, 22.05 kHz, mono |
| Total | ~116 MB, average 165 KB |
| Duration | ~30–40 s per verse |
| Licence | Unlicense — public-domain dedication |

Per-chapter counts: 47, 72, 43, 42, 29, 47, 30, 28, 34, 42, 55, 20, 35, 27, 20, 24, 28, 78.

> **Licence caution.** The repository's `LICENSE` is a clean public-domain dedication, but its
> README does not name the reciter, and these are performances by somebody. Confirm provenance
> before any commercial release.

## Why the audio is not committed

116 MB would enter git history permanently. The repository holds the scripts instead, and CI
runs them before assembling:

```
tools/fetch_audio.py          → build/audio-src/<c>/<v>.mp3
tools/build_audio_assets.py   → app/src/main/assets/audio/ + manifest.json
```

### `fetch_audio.py`

```
python3 tools/fetch_audio.py [budget_seconds]     # default 240
```

- Twelve parallel downloads, three attempts each.
- Skips files already present **at the right size**, so it resumes across runs.
- Compares every download to the size in the upstream git tree; a mismatch is a failure.
- Stops after its time budget so it cannot overrun a CI step.
- **Exits 0 only when all 701 are present.** Anything less exits 1, which is what lets the
  workflow retry instead of building a half-silent app.

### `build_audio_assets.py`

1. Reads `assets/data/od/chapter_N.json` for all 18 chapters.
2. Asserts each chapter holds exactly `canonical + 1` records.
3. Asserts the last record is a colophon — that is, it has an empty translation.
4. Copies the 701 files and writes `manifest.json`.

```
alignment ok: every chapter = canonical count + 1 colophon
copied 701 files, 115.6 MB
manifest entries: 701
```

Step 3 is the load-bearing one. The Odia bundle has one record per chapter beyond the canonical
count, and that record is the closing colophon, which has no recording. That is why audio
`c/v.mp3` maps to verse `c.v` with **no offset anywhere**.

## Manifest

```json
{ "count": 701,
  "files": { "1.1": "audio/1/1.mp3", "2.47": "audio/2/47.mp3", "18.78": "audio/18/78.mp3" } }
```

17 KB, loaded once at startup into `AppUiState.audioFiles`. The verse screen asks
`audioFor(chapter, verse)` and gets a path or null; it never touches the filesystem to find out.

## `PlaybackController`

One `ExoPlayer`, created lazily, held by `AppContainer` for the process lifetime. Assets are
addressed as `asset:///audio/<chapter>/<verse>.mp3`.

```kotlin
val created = ExoPlayer.Builder(appContext).build()
created.setAudioAttributes(
    AudioAttributes.Builder()
        .setUsage(C.USAGE_MEDIA)
        .setContentType(C.AUDIO_CONTENT_TYPE_SPEECH)
        .build(),
    /* handleAudioFocus = */ true,
)
created.setHandleAudioBecomingNoisy(true)
created.repeatMode = Player.REPEAT_MODE_ONE
created.addListener(listener)
```

### State

```kotlin
data class PlaybackState(
    val chapter: Int = 0,
    val verse: Int = 0,
    val isPlaying: Boolean = false,
    val positionMs: Long = 0L,
    val durationMs: Long = 0L,
    val buffering: Boolean = false
)
```

Helpers: `isActive`, `matches(c, v)`, `progress` (0..1, 0 when duration is unknown).

### Behaviour

| Situation | Behaviour | Mechanism |
|---|---|---|
| Tap ଶ୍ଳୋକ ଶୁଣନ୍ତୁ | starts, button becomes ବିରାମ | `toggle()` |
| Verse finishes | **repeats** | `REPEAT_MODE_ONE` |
| Leave the page | **stops** | `DisposableEffect` on the verse route |
| Return to a verse | silent until tapped | `stop()` resets state |
| App backgrounded | stops | `MainActivity.onStop()` |
| Headphones unplugged | pauses | `setHandleAudioBecomingNoisy(true)` |
| Call or another app takes focus | pauses or ducks | ExoPlayer audio focus |
| Rotate the device | stops | known limitation |

### Why `stop()` and not `pause()` on leave

`pause()` would leave the verse loaded at 00:12 with no obvious meaning when you come back.
`stop()` clears the media item and resets `PlaybackState`, so every visit starts silent and
clean.

### The ticker

While playing, a coroutine on `Dispatchers.Main.immediate` samples position and duration every
250 ms. `duration` is `C.TIME_UNSET` (negative) until the player prepares, so the ticker only
overwrites `durationMs` when the value is positive — otherwise the progress bar would reset to
zero mid-playback.

## Size

- MP3s are stored uncompressed: `androidResources { noCompress += "mp3" }`.
- APK: 136 MB, of which ~116 MB is audio.

| Option | Saving | Effort |
|---|---|---|
| Bundle chapters 1–2, download the rest | ~110 MB | medium |
| Per-chapter packs | up to ~110 MB | medium |
| Re-encode to Opus | ~30 % of the audio | low, limited gain at 32 kbps |
| Play Asset Delivery | base APK under the store cap | high, and release work |

## Not implemented

- **No foreground service** — audio stops when the app is backgrounded. A `MediaSessionService`
  would give lock-screen controls and needs `POST_NOTIFICATIONS` (33+) and
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (34+).
- **No seeking**, **no speed control**, **no chapter queue**.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

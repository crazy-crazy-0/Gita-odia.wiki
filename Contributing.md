# Contributing

## House rules

1. **Everything on screen stays Odia.** No English or Devanagari string may reach the UI. The
   build fails if Devanagari letters survive in the data.
2. **The corpus is data, not code.** Change content by running the scripts, never by editing
   files under `assets/data` by hand.
3. **Do not commit the audio.** It is 116 MB and regenerable in minutes.
4. **Keep the app offline.** No `INTERNET` permission, no runtime downloads.
5. **One source of truth for UI state.** Screens read `AppUiState` and call ViewModel
   functions; nothing else holds mutable screen state.

## Setting up

```bash
git clone https://github.com/crazy-crazy-0/Gita-Odia.git
cd Gita-Odia
python3 tools/fetch_audio.py 600
python3 tools/build_audio_assets.py
./gradlew :app:assembleDebug
```

JDK 17 and Android SDK 36 required. Skipping the Python steps gives a working but silent app.

## Improving the Odia translation

This is the most valuable contribution available. The translation is machine generated and
unreviewed.

1. Pick a chapter and read it against the Sanskrit.
2. Note the verse number and what reads badly — idiom, register, a term that should be rendered
   differently.
3. Either open an issue with those notes, or edit the `tr` field for that verse in
   `app/src/main/assets/data/od/chapter_N.json` and open a pull request.

Edits to individual verses are welcome and low-risk. Please keep the shloka itself untouched —
it is generated and regenerating would overwrite hand edits, so send shloka corrections as an
issue instead.

## Changing the script convention (ଵ → ବ)

If native readers prefer ବ over ଵ, the change is one line in `tools/prepare_data.py`, after the
conversion:

```python
text = text.replace("ଵ", "ବ")
```

Then re-run `python3 tools/prepare_data.py` and commit the regenerated data. This affects the
shloka, chapter names, speakers and commentary together, which is why it must be done in the
script rather than by hand.

## Regenerating everything

```bash
python3 tools/prepare_data.py        # Devanagari -> Odia, rebuild index
python3 tools/fetch_audio.py 600     # download the corpus
python3 tools/build_audio_assets.py  # verify numbering, copy, manifest
./gradlew :app:assembleDebug
```

`prepare_data.py` reads `assets/data/od` in its **source** form (Devanagari shloka, `versions`
map). If you have already converted, restore the original from git first:

```bash
git checkout -- app/src/main/assets/data/od app/src/main/assets/data/sa
```

## Code conventions

- Kotlin only.
- Immutable `data class` state, mutated through `copy()` on the flow.
- Suspend functions for IO; nothing blocking on the main thread.
- Every user-visible string from `LocalStrings.current`, never a literal.
- Screens take state plus lambdas; no ViewModel is passed into a screen.
- Comment the *why* for anything non-obvious.

## Testing

No unit test suite yet. What guards correctness today:

| Guard | Catches |
|---|---|
| `prepare_data.py` Devanagari check | a conversion regression |
| `build_audio_assets.py` alignment assertion | a shifted source dataset |
| `fetch_audio.py` size and magic-byte checks | truncated downloads |
| `./gradlew :app:assembleDebug` | compile, resource and manifest errors |
| CI | the whole pipeline on a clean machine |

The highest-value test to add first is a JVM unit test over `AppUiState` helpers and
`PlaybackController` transitions with a fake player — pure logic, no device needed.

## Pull request checklist

- [ ] `./gradlew :app:assembleDebug` succeeds with no new warnings
- [ ] If data changed: `python3 tools/build_audio_assets.py` still prints `alignment ok`
- [ ] No Devanagari letters anywhere in `assets/data`
- [ ] No `INTERNET` permission added
- [ ] New UI strings added to `Strings` and `OdiaStrings`
- [ ] Version bumped if this is a release-worthy change
- [ ] The PR says which chapter and verse you checked

## Reporting a problem

Include the chapter and verse, what you expected, what happened, and — for audio — whether the
app was in the foreground.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

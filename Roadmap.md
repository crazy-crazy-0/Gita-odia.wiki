# Roadmap

What is missing, why, and what should come next. Ordered by value per unit of effort.

## The honest state of the app

A working, offline, Odia-only Gita reader. The text is machine translated and unreviewed; the
app has never been run on a physical device by its builder. Both are fixable and both are
stated plainly elsewhere in these docs.

---

## 1. Highest value: review the Odia

Everything else is polish compared to this. 699 verse meanings were machine translated from
Hindi and have not been read by a native speaker.

What a review would involve:

- Reading each chapter against the Sanskrit
- Flagging flat idiom and inconsistent technical terms (ମାୟା, ପୁରୁଷ, ପ୍ରକୃତି, ଗୁଣ)
- Deciding ଵ versus ବ once, and applying it in the script

A reviewed translation turns this from a promising draft into something an Odia reader can
trust. No feature work competes with it.

## 2. Run it on a device

The app compiles and the pipeline builds it, but nobody has tapped through the screens. The
first session on a phone will surface layout issues that no amount of reading catches —
Odia glyph metrics in particular differ enough from Latin that line heights may need attention.

---

## 3. Features worth adding

### 3.1 A `MediaSessionService`

The biggest functional gap. Playback currently stops when the app leaves the foreground.

- `MediaSessionService` wrapping the existing `ExoPlayer`
- `POST_NOTIFICATIONS` (API 33+) and `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (API 34+)
- Lock-screen controls and headphone buttons

`PlaybackController` was written so this is a change of ownership, not a rewrite: the
`PlaybackState` contract and every screen reading it stay the same.

### 3.2 Search

700 verses with no way to find one. Design: an in-memory index over the loaded chapter,
matching the shloka, transliteration and translation. Watch the cost — loading all 18 chapters
is ~15 MB of JSON; either search the current chapter or build a compact index at build time.

### 3.3 Odia commentary

The app has ten Sanskrit commentaries and no Odia one. Translating Ramsukhdas or Chinmayananda
into Odia is a large content project, but the pipeline exists: batch, translate, validate,
assemble.

### 3.4 Share a verse

Emit the shloka plus its translation as text. Small change, large practical value.

### 3.5 Keep playing across rotation

A one-line lifetime change; the subtlety is distinguishing "left the page" from "rotated".

---

## 4. Not planned

| Not doing | Why |
|---|---|
| Cloud sync, accounts | Turns an offline reader into a service with a backend and a privacy policy |
| Analytics | There is no network permission, and that is the product's strongest guarantee |
| Ads, purchases | Same reason |
| Re-adding Hindi and English | That is what [Gita Reader](https://github.com/crazy-crazy-0/Gita-Reader) is for; two apps, two audiences |
| Migrating to AGP 9 / compileSdk 37 | No user-facing benefit today |

---

## 5. How to help

1. **Read the Odia** and report verses that read badly.
2. **Run it on a phone** and report layout problems, especially around Odia line heights.
3. **Write the first tests** — `AppUiState` helpers and `PlaybackController` transitions are
   pure logic.
4. **Build the media session** if you have done one before.

See [Contributing](Contributing).

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

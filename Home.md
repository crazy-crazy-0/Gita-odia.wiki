# Documentation

Everything about the Gita Odia app. The [README](https://github.com/crazy-crazy-0/Gita-odia) is the short version; this is the
manual.

| Page | What is in it |
|---|---|
| [Architecture](Architecture) | Layers, every class and its responsibility, data flow diagrams, why there is no Hilt or Room |
| [Script Conversion](Script-Conversion) | How Devanagari becomes Odia, the three exceptions, the ଵ question, the build-time guard |
| [User Interface](User-Interface) | Screen by screen, the navigation graph, state rules, theming, text scaling, why strings live in code |
| [Recitation Audio](Recitation-Audio) | Corpus and licensing, the fetch pipeline, `PlaybackController` internals, the behaviour table |
| [Build and Release](Build-and-Release) | Pinned toolchain with reasons, Gradle config explained, the CI workflow annotated, signing |
| [Data Quality](Data-Quality) | What is machine translated, what is unverified, source quirks, bugs already fixed |
| [Contributing](Contributing) | House rules, improving the translation, the ଵ→ବ change, conventions, PR checklist |
| [Troubleshooting](Troubleshooting) | Every build and runtime error encountered, with cause and fix |
| [Roadmap](Roadmap) | What is missing, ranked, and what is deliberately not planned |

## The app in one paragraph

A read-only reader over a fixed corpus. Nothing is fetched at runtime, so the interesting
engineering is in the data: the Gita is Sanskrit written in Devanagari, and this app presents it
in Odia script so that a reader who knows only Odia can read it aloud correctly. That conversion
is mechanical — Devanagari and Odia share block layout, offset by `+0x200` — and it is verified
at build time by a check that refuses to produce a dataset containing a single Devanagari letter.

## Facts at a glance

| | |
|---|---|
| Package | `com.hex.gitaodia` |
| Version | 1.0.0 |
| Minimum Android | 8.0 (API 24) |
| Chapters | 18 |
| Verse records | 719 (700 canonical + colophons) |
| Odia translations | 699 |
| Sanskrit commentaries | 10, in Odia script |
| Recitations | 701, ~116 MB, bundled |
| APK | 136 MB, debug-signed |
| Permissions | none |

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

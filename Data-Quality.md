# Data Quality

What is inherited from the source data, what is machine-generated, and what has not been
checked by a human. Read this before treating the app as authoritative.

## 1. The Odia translation is machine generated

Every Odia verse meaning was produced by machine translation from **Swami Ramsukhdas's Hindi**
verse meaning in the upstream dataset.

| Property | Value |
|---|---|
| Source language | Hindi |
| Coverage | 699 of 719 records |
| Missing | 20 records with no Hindi source text (mostly colophons) |
| Human review | **none** |
| Commentary in Odia | **none** — only the ten Sanskrit commentaries |

### Why not from English

The English fields in the upstream repository carry OCR damage — the letters "qu" are dropped,
so *quality* appears as *ality* and *conquer* as *coner*. Translating from that would have
propagated the corruption into a third language. The Hindi fields are clean.

### What a reviewer should look for

- Idiom and register: machine output is grammatical but can read flat.
- Technical terms: ମାୟା, ପୁରୁଷ, ପ୍ରକୃତି, ଗୁଣ are used consistently but a scholar may prefer
  different renderings.
- Sandhi-heavy compounds sometimes split awkwardly in Odia.

Treat it as a draft.

## 2. There is no Odia commentary

The ten classical commentaries are **Sanskrit**, written by Śaṅkara, Madhusūdana Sarasvatī,
Rāmānuja's lineage and others. They have been converted to Odia script so they are readable,
but they are still Sanskrit prose.

No Odia-language commentary exists in the app, and none exists in the source dataset. Adding
one means translating roughly 6,600 commentary entries — a project of its own.

## 3. The OCR damage still exists upstream

It is not visible in this app, because this app ships no English text. But it is worth knowing
if you ever regenerate from source: about 5–20 % of verses per English author are affected,
worst in Prabhupada's commentary at ~43 %.

## 4. 719 records against the canonical 700

The dataset has one extra record per chapter: the closing colophon
(୐ ତତ୍ସଦିତି ଶ୍ରୀମଦ୍ଭଗଵଦ୍ଗୀତାସୂପନିଷତ୍ସୁ…). Colophons have no translation and no recording, so
they render as Sanskrit only with a localised "no translation" note.

The relationship is exact — `canonical + 1`, last record is a colophon — and the audio build
depends on it. See [Recitation Audio](Recitation-Audio).

## 5. Script conversion is lossless, with two judgement calls

Converting Devanagari to Odia preserves the sound exactly. Two choices were made:

**ଵ versus ବ.** Sanskrit *va* becomes ଵ. This is the correct letter and what scholarly Odia
uses, but modern writing often prefers ବ. The build uses ଵ. Switching is one line in
`tools/prepare_data.py`; see [Script Conversion](Script-Conversion).

**Danda.** `U+0964` is shared by both scripts and is left untouched. Odia uses it too.

## 6. Quirks in the source

- **Merged verse ranges.** Ramsukhdas's Hindi merges some ranges, so 1.4, 1.5 and 1.6 carry
  identical text. Faithful to the source, not deduplicated.
- **Chapter 13 recension.** The bundle includes the extra 13.1 (*prakṛtiṃ puruṣaṃ caiva*), so
  chapter 13 has 35 canonical verses rather than 34.
- **Filler text.** The source uses sentences like "Swami Sivananda did not comment on this
  sloka". These were stripped so the app can show a localised note instead.

## 7. Verified and unverified

**Verified by running things:**

- Kotlin compilation, resource compilation, manifest merge — zero errors
- The full CI pipeline: cold 701-file audio fetch, alignment assertion, APK assembly, release
- Script conversion across all 719 verses and 6,597 commentary entries, with a build-time check
  that no Devanagari letter survives
- Every audio file byte-identical in size to the upstream git tree

**Not verified:**

- The app running on a physical device or emulator. Screens and playback rules were reasoned
  about and compiled, not tapped through.
- The Odia translation by a native speaker.
- Behaviour on API 24–25 devices.

## 8. Playback bugs already fixed

Both were user-visible and both came from plausible-looking code.

**The verse restarted forever.** The original ended-state handler rewound the player while
`playWhenReady` was still true, so it began again immediately. Looping is now explicit via
`REPEAT_MODE_ONE`, and the ended branch pauses before rewinding.

**Audio kept playing after leaving the page.** The player lives at application scope so it
survives navigation, but nothing stopped it. A `DisposableEffect` on the verse route now stops
playback on dispose, covering every exit route including the system back gesture.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

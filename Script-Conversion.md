# Script Conversion

The whole point of this app is that nothing on screen requires reading Devanagari. This page
explains how that is achieved, and every edge case found doing it.

## Why it works at all

Devanagari and Odia are both descendants of Brahmi and were laid out side by side in Unicode.
Their blocks are the same length and the same order, so for the letters they share:

```
Devanagari U+0900 – U+097F
Odia       U+0B00 – U+0B7F
offset     +0x200
```

क `U+0915` → କ `U+0B15`
ा `U+093E` → ା `U+0B3E`
ॐ `U+0950` → ୐ `U+0B50`

So conversion is a codepoint shift, not a mapping table. That matters: a table would have gaps
and typos; an offset is verifiable and total.

## What it is and is not

| | |
|---|---|
| **It is** a change of writing system | the sound of the verse is identical |
| **It is not** a translation | the Sanskrit is untouched |
| **It is not** an approximation | every syllable survives |

An Odia reader who has never seen Devanagari can read the shloka aloud correctly. That is the
test this passes.

## The three exceptions

### 1. Shared punctuation must not shift

`U+0964` (danda `।`) and `U+0965` (double danda `॥`) live in the Devanagari block but are used
by **many** Indic scripts, Odia included. Shifting them would produce `U+0B64` and `U+0B65`,
which are not punctuation at all.

```python
SHARED_PUNCT = {0x0964, 0x0965}   # left alone
```

This is also the bug that the first version of the verification check had — it flagged 68,134
"leftover" Devanagari characters that were in fact dandas, correctly preserved. The check now
excludes `U+0964–U+0965`.

### 2. The verse number embedded in the text

The source shlokas end with a reference glued on:

```
… ସଙ୍ଗୋଽସ୍ତ୍ଵକର୍ମଣି ||୨-୪୭||
```

The app already shows the verse number in the top bar, so this is redundant. It is stripped:

```python
VERSE_TAIL = re.compile(r"\s*[|।]{1,2}\s*[०-९0-9]+\s*[-–]\s*[०-९0-9]+\s*[|।]{1,2}\s*$")
```

### 3. Latin annotations inside Sanskrit

A handful of verses carry translator notes in Latin inside the text, such as `(or लोव्यनु)`.
There are about twenty characters across the whole corpus. They are removed:

```python
LATIN_ASIDE = re.compile(r"\s*\((?:or\b|[A-Za-z])[^)]*\)")
```

## Pipe to danda

The source uses the ASCII pipe as a verse separator — 3,638 occurrences. Odia uses the danda.
After conversion:

```python
text = text.replace("||", "॥").replace("|", "।")
```

## What gets converted

Not just the shloka. Four things:

| Field | Example before | After |
|---|---|---|
| `slok` | कर्मण्येवाधिकारस्ते | କର୍ମଣ୍ଯେଵାଧିକାରସ୍ତେ |
| `name` (chapter) | सांख्ययोग | ସାଂଖ୍ଯଯୋଗ |
| `speaker` | श्रीभगवान् | ଶ୍ରୀଭଗଵାନ୍ କହିଲେ |
| `sa/*.cm` (commentary) | एवं गीताशास्त्रस्य… | ଏଵଂ ଗୀତାଶାସ୍ତ୍ରସ୍ଯ… |

The speaker labels also gain **କହିଲେ** ("said"), because a bare name reads oddly as a label.

The ten Sanskrit commentator names are transliterated by hand rather than by offset, since
they are proper names in Latin in the source:

| Key | Odia |
|---|---|
| `madhav` | ଶ୍ରୀ ମାଧବାଚାର୍ଯ୍ୟ |
| `anand` | ଶ୍ରୀ ଆନନ୍ଦଗିରି |
| `jaya` | ଶ୍ରୀ ଜୟତୀର୍ଥ |
| `vallabh` | ଶ୍ରୀ ବଲ୍ଲଭାଚାର୍ଯ୍ୟ |
| `ms` | ଶ୍ରୀ ମଧୁସୂଦନ ସରସ୍ୱତୀ |
| `srid` | ଶ୍ରୀ ଶ୍ରୀଧର ସ୍ୱାମୀ |
| `dhan` | ଶ୍ରୀ ଧନପତି |
| `venkat` | ବେଦାନ୍ତଦେଶିକାଚାର୍ଯ୍ୟ ବେଙ୍କଟନାଥ |
| `puru` | ଶ୍ରୀ ପୁରୁଷୋତ୍ତମଜୀ |
| `neel` | ଶ୍ରୀ ନୀଳକଣ୍ଠ |

## The guard

The script ends by scanning every output file and refusing to finish if a Devanagari letter
survives:

```python
dev = re.compile(r"[\u0900-\u0963\u0966-\u097F]")   # letters only; danda excluded
...
if leaks:
    print(f"FAIL: {leaks} Devanagari letters remain")
    sys.exit(1)
```

This runs in CI on every push. It is the reason the promise on the README stays true over time
rather than being a claim made once.

## The ଵ question

Sanskrit **व** is `U+0935`, so it becomes **ଵ** `U+0B35`. That is the correct Odia letter for
*va*, and it is what scholarly Odia uses. Modern popular writing often uses **ବ** instead.

This build uses ଵ:

- ଭଗଵଦ୍ rather than ଭଗବଦ୍
- କର୍ମଣ୍ଯେଵ rather than କର୍ମଣ୍ଯେବ

It is faithful transliteration, and it is reversible. If you prefer the modern convention, add
one line after conversion:

```python
text = text.replace("ଵ", "ବ")
```

A native reader should make that call, not this codebase.

## What was verified

- All 719 verses converted; no Devanagari letters remain.
- 6,597 Sanskrit commentary entries converted.
- Spot-checked against the source for BG 2.47, chapter 2's name, and the four speaker labels.
- Every non-Devanagari character in the shlokas was catalogued: `|` (3,638), `-` (715),
  brackets and a few Latin letters (~20), all handled above.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

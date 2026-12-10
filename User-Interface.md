# User Interface

## Navigation

Five routes, one `NavHost`.

| Route | Arguments | Screen |
|---|---|---|
| `chapters` | — | `ChapterListScreen` (start) |
| `chapter/{n}` | `n`: Int | `ChapterScreen` |
| `verse/{c}/{v}` | `c`, `v`: Int | `VerseScreen` |
| `settings` | — | `SettingsScreen` |
| `bookmarks` | — | `BookmarksScreen` |

Stepping through verses does not stack destinations — the route replaces itself:

```kotlin
navController.navigate("verse/$chapter/$target") {
    popUpTo(navController.currentBackStackEntry?.destination?.id ?: 0) { inclusive = true }
    launchSingleTop = true
}
```

So the back stack stays `chapters → chapter → verse` whether you read one verse or fifty.

## Chapter list

- Top bar with the app title and two text buttons: ବୁକମାର୍କ and ସେଟିଂସ୍.
- A "ପଢ଼ିବା ଜାରି ରଖନ୍ତୁ" card showing the last verse read, opening it directly.
- 18 rows: a numbered circle, the chapter's Odia meaning, the Sanskrit name in Odia letters,
  and the verse count.
- A closing line stating that everything is stored on the device.

No spinner: the list renders from `index.json` (a few KB), which arrives in milliseconds.

## Chapter

Header with the Odia name, the summary paragraph and a verse count, then one row per verse.
Each row shows the verse number and the first ~110 characters of its Odia translation, falling
back to the shloka when no translation exists.

The row of the verse currently chanting carries a ♪ glyph, driven from `PlaybackState`, so the
list and the player can never disagree.

## Verse

Content order:

1. **Speaker** — ଶ୍ରୀଭଗଵାନ୍ କହିଲେ, in the primary colour.
2. **Shloka** — in Odia script, `titleMedium`.
3. **Roman transliteration** — italic, muted.
4. **Play row** — ଶ୍ଳୋକ ଶୁଣନ୍ତୁ / ବିରାମ, with a progress bar once active.
5. **Translation card** — the Odia verse meaning, or a localised "not available" note for the
   20 records that have none.
6. **Sanskrit commentaries** — a collapsed card listing the ten commentator names; tap to
   expand each commentary.
7. **Previous / next** — disabled at the chapter boundaries.

The play row only exists when an audio file is bundled for that verse. A missing recording
means no button, never a disabled one.

## Settings

- **Text size** — slider from 80 % to 180 % in ten steps.
- **Dark theme** — switch.
- **About** — the offline note, the machine-translation caveat, and the source credits.

There is no language picker and no commentator picker: this app has one of each.

## Strings

Interface text is a data class with a single Odia instance, provided through a
`CompositionLocal`:

```kotlin
data class Strings(
    val appTitle: String, val chapters: String, val settings: String, /* … 26 fields … */
)

val OdiaStrings = Strings(appTitle = "ଭଗବଦ୍ ଗୀତା", chapters = "ଅଧ୍ୟାୟ", /* … */)

val LocalStrings = staticCompositionLocalOf { OdiaStrings }
```

Why not `res/values-or/strings.xml`? Because resource selection depends on the device locale.
A phone set to English would fall back to `values/` and show English. Keeping the strings in
code makes the app Odia **regardless of the system language**, which is the entire point.

The cost is that Android's translation tooling does not see them. For a single-language app
chosen at build time, that is the right trade.

## Theme

Saffron and parchment, matching the artwork.

| Token | Light | Dark |
|---|---|---|
| primary | `#8C4A16` | `#E9B478` |
| background | `#FDF7EE` | `#14100C` |
| surface | `#FFFBF5` | `#1C1712` |
| onBackground | `#2A211A` | `#EDE3D7` |

### Text scaling

The size slider overrides the **font scale of `LocalDensity`** rather than multiplying
individual text sizes:

```kotlin
CompositionLocalProvider(
    LocalDensity provides Density(density.density, density.fontScale * textScale)
) { MaterialTheme(…) { content() } }
```

Every `sp` in the tree scales by the same factor, so text, line height and text-derived
spacing grow together. Scaling each `fontSize` instead desynchronises padding from text and
looks broken at the extremes.

## Accessibility

- Tap targets at least 48 dp; verse rows are full-width cards.
- Ink on parchment is far above the 4.5:1 contrast threshold.
- Devanagari is not used anywhere, which removes the biggest accessibility barrier for the
  target reader.
- Nothing is conveyed by colour alone — the playing verse also carries a glyph.

## Not in the UI

- **No search** — the most requested missing feature.
- **No font choice** — size only.
- **No share** — no intent filters.
- **No seeking** — the progress bar is read-only.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

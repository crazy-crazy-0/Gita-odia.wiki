# Architecture

## Shape

One Activity, one `NavHost`, one `ViewModel`. Because the app has a single language, there is
no language layer anywhere — that whole dimension of the original app is gone.

```mermaid
flowchart TD
    A[MainActivity] --> B[GitaTheme<br/>dark theme + text scale]
    B --> C[LocalStrings<br/>Odia only]
    C --> D[GitaNavHost]
    D --> E1[ChapterListScreen]
    D --> E2[ChapterScreen]
    D --> E3[VerseScreen]
    D --> E4[SettingsScreen]
    D --> E5[BookmarksScreen]
    E1 & E2 & E3 & E4 & E5 -- "StateFlow&lt;AppUiState&gt; ▼" --> F[AppViewModel]
    E1 & E2 & E3 & E4 & E5 -- "function calls ▲" --> F
    F --> G[AppContainer]
    G --> H1[GitaRepository<br/>assets + cache]
    G --> H2[SettingsStore<br/>DataStore]
    G --> H3[BookmarkStore<br/>JSON file]
    G --> H4[PlaybackController<br/>ExoPlayer]
```

## Package map

```
com.hex.gitaodia
├── GitaApplication.kt        creates AppContainer once, at process start
├── MainActivity.kt           setContent, theme, strings, NavHost, onStop -> stop audio
├── di/AppContainer.kt        the whole dependency graph, four objects
├── data/
│   ├── Models.kt             serialisable types
│   ├── GitaRepository.kt     asset JSON, parsed once, cached, Mutex-guarded
│   ├── SettingsStore.kt      DataStore preferences
│   └── BookmarkStore.kt      a JSON file in filesDir
├── player/PlaybackController.kt   one ExoPlayer, PlaybackState, audio focus
└── ui/
    ├── AppViewModel.kt       AppUiState + every intent
    ├── Strings.kt            the Odia interface text, one instance
    ├── theme/Theme.kt        colours, GitaTheme, font-scale override
    └── screens/
        ├── Chapters.kt       ChapterListScreen, ChapterScreen, VerseRow
        └── Verse.kt          VerseScreen, SettingsScreen, BookmarksScreen
```

## Data model

Flattened for a single commentator — no per-author map, the translation sits on the verse.

```kotlin
@Serializable
data class VerseDoc(
    val v: Int,
    val slok: String = "",      // Odia script
    val translit: String = "",  // roman
    val speaker: String = "",   // Odia script
    val tr: String = ""         // Odia translation
)

@Serializable
data class ChapterDoc(
    val chapter: Int,
    val name: String = "",            // Odia script
    val translation: String = "",     // roman title
    val transliteration: String = "",
    val meaning: String = "",         // Odia
    val summary: String = "",         // Odia
    val verses: List<VerseDoc> = emptyList()
)
```

Sanskrit commentaries stay separate because they are keyed by commentator:

```kotlin
@Serializable
data class Commentary(val a: String = "", val cm: String = "")
@Serializable
data class SaVerse(val v: Int, val commentaries: Map<String, Commentary> = emptyMap())
@Serializable
data class SaChapter(val chapter: Int, val verses: List<SaVerse> = emptyList())
```

## State

```kotlin
data class AppUiState(
    val settings: Settings = Settings(),
    val index: GitaIndex = GitaIndex(),
    val chapter: ChapterDoc? = null,
    val sanskritVerses: Map<Int, Map<String, Commentary>> = emptyMap(),
    val bookmarks: List<Bookmark> = emptyList(),
    val audioFiles: Map<String, String> = emptyMap(),
    val loadingChapter: Boolean = false,
    val ready: Boolean = false,
    val error: String? = null
)
```

Derived helpers live on the state, not in composables, so they cannot diverge between screens:

```kotlin
fun verse(number: Int): VerseDoc?
fun isBookmarked(chapter: Int, verse: Int): Boolean
fun audioFor(chapter: Int, verse: Int): String?
```

## Opening a chapter

```mermaid
sequenceDiagram
    participant UI as ChapterScreen
    participant VM as AppViewModel
    participant R as GitaRepository
    UI->>VM: openChapter(2)
    VM->>VM: loadingChapter = true
    VM->>R: chapter(2)
    R->>R: cache hit?
    alt miss
        R->>R: open data/od/chapter_2.json
        R->>R: decode + cache
    end
    R-->>VM: ChapterDoc
    VM->>R: sanskritCommentaries(2)
    R-->>VM: SaChapter
    VM->>VM: state = copy(chapter, sanskritVerses, loadingChapter = false)
    VM-->>UI: new state
```

`openChapter` is idempotent: if the chapter is already loaded it returns immediately unless
`force = true`.

## Why no Hilt, no Room, no Retrofit

| Library | Why absent | Instead |
|---|---|---|
| **Hilt** | Four objects, built once. It would add an annotation processor and a KSP version locked to Kotlin, for no less wiring. | `AppContainer`, passed to `AppViewModel.Factory` |
| **Room** | Nothing is queried. Content is read-only assets; the only mutable data is a bookmark list. | One small JSON file |
| **Retrofit / OkHttp** | There is no network and no `INTERNET` permission. | Nothing |
| **Paging 3** | A chapter is at most 79 verses. | A plain `LazyColumn` |

## Threading

| Work | Dispatcher |
|---|---|
| Asset reads and JSON decoding | `Dispatchers.IO` in the repository |
| DataStore and bookmark writes | their own suspend contexts |
| ExoPlayer creation, control, listeners | main thread |
| Position polling | `Dispatchers.Main.immediate`, 250 ms |

The repository guards its caches with a `Mutex` rather than assuming a single-threaded
dispatcher, so any future caller is safe.

## Error handling

- **Asset read or decode fails** — `runCatching` records `error` on the state; a corrupt bundle
  is a build error, caught by the data scripts, not a runtime one.
- **Audio missing** — `audioFor()` returns null and the play button is not rendered. No dead
  button.
- **Bookmark file corrupt** — falls back to an empty list rather than crashing.

## What is deliberately absent

The original multilingual app had a `Language` enum, per-language commentator selection, and a
`stringsFor()` switch. All of it is gone here: `LocalStrings` provides a single `OdiaStrings`
instance, and `SettingsStore` has four fields instead of eight. If a second language is ever
added back, this is the layer to reintroduce — and the reason to keep `Strings` as a data class
rather than scattering literals through the screens.

---

[Home](Home) · [Architecture](Architecture) · [Script](Script-Conversion) · [UI](User-Interface) · [Audio](Recitation-Audio) · [Build](Build-and-Release) · [Quality](Data-Quality) · [Contributing](Contributing) · [Troubleshooting](Troubleshooting) · [Roadmap](Roadmap)

# Koreader Fast Book Opening

Open large EPUB books in Koreader instantly by importing only the first chapters initially and progressively loading more content as you read.

> **Status:** Experimental. Tested on an Android phone and a Kobo.

## The problem

Koreader (through its engine, crengine) normally parses, styles and paginates an entire EPUB before displaying the first page. For very large books, this can take tens of seconds or even minutes, especially on e-ink devices.

## How it works

### 1. Placeholders instead of chapters (crengine, C++)

When a book is opened, the importer reads the EPUB spine and:

- Creates an **empty placeholder** (`DocFragment`) for every chapter, so the document structure and chapter order are known immediately.
- Imports **only the first few linear chapters** (2 by default) and the chapter that contains your saved reading position.
- Skips the disk cache for this partial document, so an incomplete DOM is never saved as if it were the whole book.

The book is displayed as soon as that small part is ready.

### 2. Loading a chapter later (crengine, C++)

New engine calls import a single placeholder on demand: load the next chapter, load the chapter that contains a given XPointer, or load everything at once.

After importing, the engine re-renders **only that chapter** and splices its pages into the existing page list (`partialRender` + `replacePages`), instead of re-paginating the whole book.

### 3. Prefetching while you read (KOReader, Lua)

A small loader in `readerrolling.lua` keeps roughly 10 screens of text loaded ahead of your current position:

- It runs shortly **after** each page turn (never before it), so the page turn itself is drawn first.
- It loads **one chapter per step**, yielding to input between steps.
- It does nothing while a menu or dialog is open.
- It stops when enough content is loaded ahead of the reader. It does **not** automatically load the entire remaining book.
- A synchronous fallback loads the next chapter if you reach the end of the loaded text before the prefetcher gets there. It decides by reading position, not by page count.

There is **no background process and no document reload**. An earlier design that rendered the whole book in a subprocess and then reloaded the document from the cache was dropped: for very large books, loading the resulting cache froze the UI for a long time.

### 4. Other pieces

- **Cache key for EPUBs:** The disk-cache key is derived from the ZIP central directory (entry names, sizes, CRCs) instead of reading and checksumming the whole file.
- **Navigation document:** The EPUB3 `nav` document is imported like any other spine item, so in-book contents pages keep their links.
- **"Styles have changed" popup:** While a book is still partial, `isBuiltDomStale()` reports `false`. The style hash is taken when most chapters are empty, so it would otherwise always differ once chapters load and trigger a false "reload the document?" dialog.
- **Heavy caches are not reused:** On closing a book, if its disk cache is larger than a threshold (24 MB by default), it is invalidated. Opening a huge book from its cache can be slower than progressive opening, so the next open goes through the fast path again. Normal books keep their cache.
- **Links and jumps:** Following a link, or jumping to a chapter that is not loaded yet, loads the required chapter first.

## Known limitations

- **Provisional page count:** Unloaded chapters are empty placeholders, which can add blank pages. The total page count and reading progress are only approximate until more of the book is loaded.
- **Some actions load the whole book at once:** Large jumps, going to a percentage, text search, and changing font or layout settings may trigger full-book loading. On very large books, especially on slower e-readers, this can block the UI for a while.
- **Memory:** Chapters that have been loaded are not unloaded. The prefetcher therefore stops once enough content is available ahead of the reader, rather than completing the book automatically.
- **Not a cache replacement:** Large books are not kept as complete disk caches, so each opening goes through the progressive path again.
- In very large books, page turns may become progressively slower after a certain number of pages have been loaded. This happens because the reader has to process an increasingly large amount of content, which can affect navigation performance (only in extreme cases, like kepup files with bolded letters at the start of each word (bionic reading))
## Installation
# MAKE A BACKUP OF EVERYTHING YOU MAY NEED FIRST

### Android
1. Delete your normal koreader app and your `koreader` folder if you have it installed.
2. Download the Android APK from the [Releases](../../releases) page.
3. Transfer the APK to your Android device and install it.

This package is intended for standard **ARM64** Android devices. It is not specifically built or tested for Android-based e-readers.

### Kobo (clean installation)

**Requirements:** A supported Kobo device and NickelMenu installed.

1. Download the Kobo ZIP package from the [Releases](../../releases) page.
2. Connect your Kobo to your computer using USB.
3. Open the Kobo storage and navigate to the `.adds` directory.
4. If you already have a KOReader installation in `.adds/koreader`, close Koreader and remove that folder before proceeding. This is only the program folder; do not delete `.adds/nm` or your other Kobo files.
5. Extract the contents of the downloaded ZIP into `.adds`. The resulting directory structure must be:

   ```text
   .adds/
   └── koreader/
       ├── koreader.sh
       ├── frontend/
       ├── data/
       └── ...
   ```

   Make sure that `koreader.sh` is directly inside `.adds/koreader/`, not inside an additional nested `koreader` directory.

6. Create a plain-text file named `koreader-fastopening` inside `.adds/nm/` with this content:

   ```text
   menu_item:main:KOReader Fast Opening:cmd_spawn:quiet:exec /mnt/onboard/.adds/koreader/koreader.sh
   ```

   If you already have an entry for this installation, edit that entry instead of creating a duplicate.

7. Safely eject the Kobo and disconnect the USB cable.
8. Open NickelMenu and select **KOReader Fast Opening**.


### Building from source

The changes are split into three patches, one per repository:

1. `01-crengine.patch` — crengine (EPUB importer, progressive loading, partial render).
2. `02-koreader-base.patch` — koreader-base (Lua bindings).
3. `03-koreader.patch` — Koreader frontend (prefetching, popup fix, cache policy).

Apply each patch to the matching repository at the commits listed above, then build Koreader as usual.

Delete existing book caches (`koreader/cache/cr3cache/`) the first time you try it.

## Tuning

In `readerrolling.lua`:

| Constant | Meaning |
|---|---|
| `PREFETCH_SCREENS` | Screens of text kept loaded ahead of the reader (default: 10). Higher values mean fewer stalls but more memory usage. |
| `PREFETCH_DELAY` | Seconds to wait after a page turn before loading. |
| `HEAVY_CACHE_MB` | Caches larger than this threshold are invalidated (default: 24 MB). |

## License

Koreader and crengine are licensed under **AGPL-3.0**. These patches are derivative works and are released under the same license.

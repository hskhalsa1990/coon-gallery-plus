# Changelog

## Unreleased

### Added
- GitHub Actions workflow that builds a debug APK on every push (`.github/workflows/build.yml`).
- Dependabot config to keep Gradle dependencies and GitHub Actions up to date.
- Viewer: **Open with…** and **Copy file path** options.
- Viewer: **slideshow** (start/stop) with a configurable speed of 2–10 seconds per item. It keeps the screen on and stops at the end of the album, at a video, or when the screen is left.
- Viewer: optional slideshow loop (restarts from the first item at the end).
- Viewer: optional slideshow shuffle (random order).
- Viewer: position counter in the title (`3/120 · name`).
- Album: **Select all**, **Invert selection** and **Select duplicates** (same size and SHA-256, one copy of each group is kept).
- Album: **Select images** and **Select videos**.
- Album: **Select large items** (by minimum size in MB).
- Album: **Select old items** (by age in days).
- Album: total size of the selected items is shown next to the selection count.
- Album: **Album info** (item count, images/videos, favourites, total size, oldest/newest date, largest item).
- Album: **Select recent items** (modified in the last N days), **Select favourites** and **Select items without metadata**.
- Album: **Select by name** (every item whose file name contains the typed text, ignoring case).
- Album: a message is shown when a selection tool finds no matching items.
- **Punjabi (ਪੰਜਾਬੀ)** translation of the whole app, added to the language list.
- English and Spanish strings for all the new options.

### Improved
- Select duplicates: shows a progress dialog with a count of checked files, and can be cancelled. The scan stops when the album is closed.
- Duplicate scan results are now computed by a cancellable routine that reports progress.
- Added `ZoomableLayout.resetZoom()` to animate back to the fitted size.
- Removed the unused `WRITE_EXTERNAL_STORAGE` permission (no effect on Android 12+).
- Added `PRIVACY.md`, a review of every requested permission, with the reason for all-files access.
- Home: new **Type** sort (by file extension, then name), ascending and descending.
- All-files access (`MANAGE_EXTERNAL_STORAGE`) is now an **optional** permission: the app starts and shows media without it. The permissions dialog labels it "(optional)" and has a **Skip** button. File operations on folders outside the media collections still need it.
- Viewer: **Reset zoom** option that animates the current item back to its fitted size.

- Unit tests for duplicate detection (`DuplicateFinderTest`), run by CI before the APK is built.

- Duplicate detection works on a small `Candidate` type, so it no longer depends on Android classes and can be tested on the JVM.

- Text recognition (OCR) groundwork: an `OcrEngine` interface with a no-op default, and an `Ocr.enabled` setting (off by default). No model is bundled yet, so search results are unchanged. The switch is in Settings > Album > Advanced.

### Fixed
- Album: `selectWhere` was nested inside the *Invert selection* option, which broke compilation.

### Changed
- Duplicate scan hashes only the first 64 KB first and fully hashes just the files whose heads match (much faster on big albums).

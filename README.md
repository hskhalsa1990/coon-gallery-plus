# Coon Gallery

Privacy-focused Android gallery with smart search support powered by metadata files.

<div align="center">
<img src="home.png" width="24%" />
<img src="search.png" width="24%" />
<img src="settings.png" width="24%" />
<img src="sync.png" width="24%" />
</div>

## Features

| **What it does**                                 | **How it helps**                                                                                                       |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| **Smart search** powered by **metadata files**.  | Is there a cat in a photo? Just search "cat" to find it!                                                               |
| **Wireless album backups** to **your computer**. | Use the [PC app](https://github.com/BOTPanzer/Coon-Gallery-PC) to make manual album backups while in the same network. |
| **Multiple album management actions**.           | Everything you can find in other galleries: edit, share, move, copy, delete...                                         |
| **Multi-item selection** support.                | Hold an item to select it, hold and drag to select multiple at once.                                                   |
| **Trash & favourites API** support.              | Trashed or favourited an item in another app? It will appear here too!                                                 |
| **Powerful video player**.                       | Internal video player with zoom, multi-tap to seek and PiP that supports changing speed, subtitles & audio tracks.     |
| **Modern Material You design**.                  | A gallery with special focus on looking pretty for you.                                                                |

## How to run

Choose a version from the [releases page](https://github.com/BOTPanzer/Coon-Gallery/releases) and download the APK or clone the repository and build it yourself using Android Studio.

## Build without a PC (GitHub Actions)

The full source is in `source.zip`. The workflow `.github/workflows/build.yml` unzips it and builds a debug APK. Open **Actions**, pick the latest run and download `CoonGallery-debug-apk`.

## Architecture

![3D architecture](architecture-3d.svg)

```mermaid
flowchart LR
  A[source.zip] --> B[GitHub Actions] --> C[Unzip] --> D[Unit tests] --> E[Debug APK]
```

```mermaid
flowchart TD
  U[User] --> H[Home] --> Al[Album] --> V[Viewer]
  H --> S[Settings] --> L[Links: album + metadata]
  L --> Q[Smart search]
  S --> Sy[Sync] --> PC[Coon Bridge on PC]
```

## Credits

Modified version (December 2026) of [Coon Gallery](https://github.com/BOTPanzer/Coon-Gallery) by BOTPanzer, under GPL-3.0.

## Viewer shortcuts

Besides the usual actions, the viewer menu now includes:

- **Open with…** to view the current item in another app.
- **Copy file path** to put the full path of the current item in the clipboard.
- **Slideshow shuffle**: optionally show the items in random order.
- **Position counter** in the viewer title (for example `3/120 · IMG_0001.jpg`).
- **Start slideshow** to auto-advance through the album every few seconds (2–10 s, change it with *Slideshow speed*; the screen stays on, and it stops at a video or when you leave the screen; at the end of the album it stops, or starts again if *Enable slideshow loop* is on).

## Album tools

- **Selection size**: the selection title also shows the total size of the selected items (for example `12 items selected · 48 MB`).
- **Select images / Select videos**: select only the photos or only the videos of an album, handy before moving or deleting them.
- **Select large items**: pick a size (1–100 MB) and select every item at least that big, useful to free up space.
- **Select old items**: pick an age (1–365 days) and select every item last modified before that.
- **Select recent / favourites / without metadata**: select items changed in the last N days, only favourites, or items that still lack metadata (once metadata has loaded).
- **Select by name**: type a word (for example `Screenshot`) and select every item whose file name contains it.
- **Select all / Invert selection**: quickly select every item of the album or flip the current selection from the options menu.
- **Select duplicates**: in an album, select any item, open the options menu and tap *Select duplicates*. Files with identical content (same size and SHA-256) are selected, keeping one copy of each group, so you can trash or delete the extras with the normal actions.

## How to use

Excluding the normal gallery features, there are some original features unique to *Coon Gallery*, these being **backing up your albums** to your PC and **enabling smart search** in the gallery. For these to work, you will need to set up *links* in the settings menu.

### Setting up links

*Links* are connections between an *album folder* and a *metadata file*.

- Adding an *album folder* will let you use the backup service to **backup your albums** from your phone to your computer.

- Adding an *album folder* and a *metadata file* will **improve the search** on those albums with the information inside the metadata file.

### Sync albums & metadata

To create **backups of your albums** and generate **metadata for their images**, you will need to connect to the [Coon Bridge](https://github.com/BOTPanzer/Coon-Bridge) PC app by following these steps:

1. **Find the connection code**

   To find the connection code, open the PC app and navigate to the sync screen.

2. **Connect using the code**

   Once you have the code, open the sync service in your gallery, type it into the "Code" input and press "Connect". From here, everything is managed by your computer.

3. **Sync your files**

   Once connected, you can manage what you want to sync from the [Coon Bridge](https://github.com/BOTPanzer/Coon-Bridge) PC app.

## License

Copyright © 2026 Alejandro Paniagua Moreno / @BOTPanzer on GitHub.  
Licensed under the GNU General Public License v3.0.

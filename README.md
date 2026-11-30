<div align="center">

# freedom_gallery

**Current version: v7.9.5**

**Your pictures. Your folders. Your freedom.**

A portable, private photo and video gallery that runs directly from one local HTML file.
Browse thousands of files, build albums and tags, and keep ownership of your original media.

[**Download application ZIP**](https://github.com/nibage/freedom_gallery/releases/download/v7.9.5/freedom-gallery-v7.9.5.zip) · [**Download demo ZIP**](https://github.com/nibage/freedom_gallery/releases/download/v7.9.5/freedom-gallery-demo-v7.9.5.zip) · [Latest release](https://github.com/nibage/freedom_gallery/releases/latest) · [Explore the demo](#try-the-demo) · [Technical documentation](#technical-documentation)

</div>

## Made for the library you already have

| 📁 No lock-in | 📴 Works offline | 🏷️ Organize at scale | 🌗 Yours to customize |
| :-- | :-- | :-- | :-- |
| Leave photos and videos in their existing directories. | No cloud account, remote server, media database, or upload. Optional local-only offline launcher. | Favorites, reusable tags, virtual albums, and fast filters. | Light/dark themes, Classic and Instagram layouts, keyboard shortcuts. |

### Screenshots — v7.9.5

These screenshots show the **actual current application**, captured automatically in Chromium at **2048 × 1080** using the included fictional demo library. No personal photos are used.

| Dark mode | Light mode | Instagram mode |
| :--: | :--: | :--: |
| ![Freedom Gallery v7.9.5 — dark mode, complete single-row header and gallery](docs/screenshots/classic-dark.png) | ![Freedom Gallery v7.9.5 — light mode, complete single-row header and gallery](docs/screenshots/classic-light.png) | ![Freedom Gallery v7.9.5 — Instagram mode with square photo grid](docs/screenshots/instagram-dark.png) |
| Charcoal interface and warm orange accents. | Light interface with burgundy accents. | Edge-to-edge, square photo tiles in the dark theme. |

All three screenshots show the current gallery's compact single-row header, with its results count, search, folder/type filters, library controls and Theme selector.

### Latest release highlights

**v7.9.5** adds an **optional offline local launcher** for a stable browser origin on `127.0.0.1`. In Chromium, a native directory handle stored in IndexedDB was restored after restarting the browser when launched this way. Direct `index.html` opening remains supported, but browser permissions for local `file://` pages may behave differently. The compact header uses the library dropdown to reconnect.

### See how it works

![Your media stays in place; metadata is stored as readable files](docs/media/storage.svg)

**1. Open a folder.** Point the gallery at your Pictures directory. Its index is saved locally, so subsequent visits reuse it.

**2. Find what matters.** Search by filename/path/tag, select folders, choose photos or videos, and combine album/tag filters with **OFF / OR / AND** and the **Fix folder** lock.

**3. Curate without copying.** Mark favorites, assign multiple tags, and collect files into albums. Undo one recent metadata action with **Ctrl+Z / Cmd+Z**.

**4. Take everything with you.** Move the library to a different computer or disk; your relative-path metadata stays beside your media.

### Try the demo

The [source repository](https://github.com/nibage/freedom_gallery) and the separately packaged **demo ZIP** include 16 original SVG sample pictures, preset tags, favorites, and albums. Open `__gallery/index.html` in **Chrome or Edge** and select the `demo-gallery` folder. You can test the UI without exposing your real collection.

---

# Technical documentation

## Install and download

For your actual photo library, download the **clean application ZIP** from a [GitHub Actions build](https://github.com/nibage/freedom_gallery/actions/workflows/build.yml) or a [tagged GitHub release](https://github.com/nibage/freedom_gallery/releases). Extract the `__gallery/` folder into the root of your photo collection:

```text
Pictures/
├── 2024/
│   └── landscape.jpg
├── Trips/
│   └── holiday.mp4
└── __gallery/
    ├── index.html
    ├── start-gallery.cmd        # optional Windows offline launcher
    ├── start-gallery.sh         # optional macOS / Linux launcher
    └── gallery-local-server.cjs # optional Node.js loopback server
```

Double-click `Pictures/__gallery/index.html` in **Google Chrome or Microsoft Edge**. Choose **Open library** and select `Pictures`, not `__gallery`; grant the browser read/write permission when requested. A first-time scan creates local metadata under `__gallery/data/`. Later openings reuse the saved index when the browser permits access.

### Recommended: offline launcher with a stable local address

If reopening saved libraries is unreliable when double-clicking a `file://` HTML page, try the optional local launcher. It uses **Node.js 20 or newer** (not included in the ZIP), works without internet, and serves **only `index.html`** on `127.0.0.1`. Photos, albums, tags and metadata are **never served over HTTP**; the browser still requests your explicit folder permission.

**Windows:** Double-click `Pictures/__gallery/start-gallery.cmd`. A terminal window stays open while the server is running, and your default browser opens the gallery automatically.

**macOS or Linux:** Run `sh Pictures/__gallery/start-gallery.sh` from your terminal (adjust the path as needed).

The launcher uses a **stable, folder-specific port** so different installed copies of Freedom Gallery don't share the same browser shortcut database. The first time, choose your photo library again with **Open library**, even if you used the `file://` version previously—these are different browser origins. On subsequent launches, use the **same launcher, browser and profile**. If Chrome/Edge has retained read/write permission, the gallery opens the last library automatically; otherwise, choose the library in the dropdown to request renewed access. The browser can still require confirmation and the app cannot bypass it.

To stop the launcher, close its terminal window or press **Ctrl+C**. Direct double-clicking `index.html` remains available; the Node.js launcher is not required for any other gallery feature.

**Reopening your library:** The gallery saves recent native folder handles in this browser's IndexedDB. On startup, it selects the last-used folder and loads its photos **when the browser already grants read/write access**. If renewed permission is required, the selector shows **Select library…** and the status says **Permission needed**. Choose the last-used folder (or another remembered folder) in the dropdown to request access. The selected folder name reflects the library that is actually open.

If browser storage cannot retain the native folder handle, the gallery shows **`Folder name (current session)`** after manual opening and a warning. On the next launch only valid saved directory handles are listed. A legacy name-only shortcut is discarded automatically; use **Open library** if no valid handle remains. If Chrome offers **Allow on every visit** when approving folder access, use that option to keep permission across sessions. The browser may require approval again, especially with locally opened `file://` pages; the gallery cannot override that security requirement. See [Chrome's file permission documentation](https://developer.chrome.com/blog/persistent-permissions-for-the-file-system-access-api).

**Browser support:** Chrome and Edge use the File System Access API. Firefox does not provide the persistent writable-folder access required by this application. It runs locally on supported versions of Windows, Linux, and macOS; browser permissions are specific to each machine.

**Updating:** Replace `__gallery/index.html`. If you want to use the optional offline launcher, also copy `start-gallery.cmd`, `start-gallery.sh`, and `gallery-local-server.cjs` into the same `__gallery/` folder. Keep `__gallery/data/`, which holds your favorites, tags, albums, and thumbnails. No reindex or thumbnail rebuild is required.

## Main controls

| Control | Behavior |
| :-- | :-- |
| **Search** | Find items by filename, path, or tag. The header shows only `82 results · showing 80 / 76 034 files` (example); hover for detailed filter matches. |
| **All folders / Fix folder** | Browse one folder and its descendants; lock the folder scope while selecting collections. |
| **Photos & videos** | Show all supported media, only photos, or only videos. |
| **Select library…** | The last library is selected on startup when it opens successfully; otherwise choose a remembered library to request access. |
| **← Back** | Return to the previous search, folder, media type, album/tag or combined filter results. History is session-only (up to 50 steps), resets when opening a different library, and never undoes file or metadata edits. |
| **Classic / Instagram mode** | Switch between labeled thumbnails and a compact, gapless square grid. |
| **Albums / Tags · OFF** | Select one album *or* one tag. |
| **Albums / Tags · OR** | Show media matching **any** selected album, tag, Favorites, or Trash category. |
| **Albums / Tags · AND** | Show media matching **all** selected categories. |
| **Favorites / Trash** | Organize favorites; in-gallery Trash is reversible until you explicitly delete permanently. |
| **Rebuild index** | Rescan your actual directory tree after files are added, moved, or renamed. |
| **Remove thumbs** | Recreate cached previews if they are stale or broken. |
| **Clear cache** | Confirm a reset of this app URL's browser database and preferences (including retired name-only shortcuts), then reload. Does not remove on-disk files, metadata, index or thumbnails. Browser-managed folder permissions may remain. Close other gallery tabs first. |
| **Theme** | System, Light, or Dark. |

The visible results count remains useful when filters are active. The status beside the library controls says **loaded from index** when existing saved metadata was used. It shows scanning or other activity when appropriate; it does **not** repeat the total number of files.

## Selection, viewer and keyboard controls

Creating a new album or tag in the sidebar automatically assigns all currently selected photos/videos. With no selection, it is created empty. Creating one in the viewer assigns only the open item. Original files are not copied; Ctrl+Z can undo creation and membership together.


- **Classic:** click a thumbnail to view; click its filename to select. **Instagram:** Ctrl/Cmd-click or drag-select; Shift-click selects a range.
- Right-click a selected group to reveal sidebar **+ / −** actions. Click **+** to add to Favorites/album/tag or **−** to remove existing membership.
- In the large photo viewer, **only the green + / − button** changes an album/tag assignment; clicking its name only selects the collection for management.
- **F** adds selected files to Favorites, or toggles the open photo's Favorite state.
- **Delete** moves the open/selected files into the reversible in-gallery Trash; it does not physically delete originals.
- **Ctrl+Z / Cmd+Z** undoes the most recent reversible metadata edit (one step per open page).
- **Esc** closes the viewer or clears selection; **/** focuses search; **← / →** browse the viewer.

## Files and metadata

The app itself is a single `__gallery/index.html`. There is **no server or media database**. The data directory contains ordinary text formats:

```text
__gallery/
├── index.html
└── data/
    ├── files.txt          # relative path inventory
    ├── favorites.txt      # relative paths, one per line
    ├── tags.tsv           # path, tab, tag list
    ├── tag-catalog.txt    # reusable tag names
    ├── trash.txt          # reversible in-gallery Trash entries
    ├── albums/            # one <album-name>.txt file per album
    ├── media-info.tsv     # file signatures used for move suggestions
    ├── thumbs.tsv         # thumbnail manifest
    ├── thumbs/            # derived image previews
    └── path-config.json   # optional absolute-path information
```

Album membership and tag assignments are not removed merely because a photo moves into the in-gallery Trash. Counts exclude those hidden photos and recover when restored.

**Copy full path:** when launched as a local `file://` page from inside the selected library, the gallery can infer the root path from the HTML file's location. Otherwise you can set the absolute library path manually. Folder-picker APIs do not reveal arbitrary absolute paths.

### Deletion safety

**Move to Trash** just marks media as hidden in `trash.txt`. **Delete permanently**, **Delete selected** and **Delete all** actually remove original files from disk after confirmation; these operations bypass the operating-system Recycle Bin/Trash and cannot be undone. There is no automatic backup. Test permanent deletion with disposable photos first.

**Rebuild index** may clean stale references and cached thumbnails after a successful scan. Make sure the correct library and all expected disks are available before running it.

## GitHub builds and release ZIPs

[**GitHub Actions → Build downloadable ZIPs**](https://github.com/nibage/freedom_gallery/actions/workflows/build.yml)

The workflow creates two ZIP files:

- **freedom-gallery-*.zip** — clean application distribution: `__gallery/index.html`, optional runtime launcher scripts, this README, license, and marketing screenshots/illustrations.
- **freedom-gallery-demo-*.zip** — the same application **plus** the self-contained `demo-gallery/` sample library.

Neither archive includes `.github/`, `tests/`, `scripts/`, `.gitignore`, Node dependencies, temporary caches, or other development helpers. Each `main` build provides a downloadable GitHub Actions artifact; a `v*` tag additionally publishes direct ZIP assets to GitHub Releases.

The workflow checks remembered-folder recovery in Chromium both with the existing UI test and via a stable localhost launcher using a **real native directory handle across browser restarts**, then captures **three README screenshots** (Dark, Light and Instagram mode) from the current gallery and its bundled demo. It removes obsolete screenshots so only these three current images are published in `docs/screenshots/`. The build can still produce ZIPs if optional screenshot capture is unavailable.

**Branch housekeeping:** A separate GitHub Actions workflow automatically deletes same-repository `feature/`, `fix/` and `docs/` branches after their pull requests have been merged, but only if they are unchanged and unused by open pull requests. Active work and `main` are preserved.

For the exhaustive feature history and older version notes, see [the archived technical reference](docs/REFERENCE.md).

## Privacy and license

Your indexed files and original media remain on your computer; the app does not upload them. Browser read/write permission is needed because the gallery intentionally writes its **human-readable metadata** beside your media. See [LICENSE](LICENSE) for the repository's license.


### Remembered view and search scope

Each remembered library restores its own last folder, search, format, album/collection/tag/Favorites/Trash combination, OFF/OR/AND mode and folder lock. The sidebar mode and search are also remembered. Clear cache removes saved views; removing a remembered library forgets its view. An unlocked folder still scopes ordinary browsing, but a non-empty search or selected collection criterion searches the whole library (other filters remain active). Lock folder limits all results to that folder and its descendants. Space in an open video preview toggles play/pause.

# Changelog

All notable changes to this project will be documented in this file.

---

## [2.1.0] — 2026-06-21

### ✨ New Features

- **Pause / Resume buttons (Cell 6):** Each torrent gets a `⏸ Pause` / `▶ Resume` toggle button
  rendered alongside its progress bar. Uses `handle.pause()` / `handle.resume()` from libtorrent.
  The button hides automatically when the torrent completes.

- **Sequential download mode (Cell 2 + 4a/4b):** New `SEQUENTIAL_DOWNLOAD` global flag in Cell 2.
  When `True`, calls `handle.set_sequential_download(True)` on every added torrent so pieces are
  fetched in order from the beginning — ideal for video files you want to preview mid-download.

- **ETA display (Cell 6):** Estimated time remaining is calculated every second as
  `(total_wanted - total_wanted_done) / download_rate` and displayed as `Xh Xm Xs` in the
  progress bar label. Shows `∞` when the rate is too low to estimate.

- **Re-run safety check (Cell 4a/4b):** Before adding a torrent, checks whether an output folder
  (for `.torrent` files) or a `.fastresume` file (for magnet links) already exists on Drive.
  If found, prompts the user: `Continue anyway? (y/n)` — prevents accidental overwrites.

- **Piece progress bar (Cell 6):** A 40-character `█░` block bar is printed per torrent during
  download, built from `handle.status().pieces` (a per-piece download bitset from libtorrent).
  Shows exactly which parts of the torrent have been downloaded.

- **Resume across sessions (Cell 3b + Cell 7):**
  - **Cell 7 (Save):** Calls `handle.save_resume_data()` for all active torrents, collects the
    resulting `save_resume_data_alert` events, serializes the params with `lt.write_resume_data_buf()`,
    and writes `.fastresume` files to `My Drive/Torrent/.fastresume/`.
  - **Cell 3b (Load):** On next startup, reads those files, calls `lt.read_resume_data()` to parse
    back into `add_torrent_params`, and re-adds the torrents to the session. Colab picks up where
    the previous session left off.

### 🏗️ Architecture Changes

- Added `RESUME_DIR = SAVE_PATH + '/.fastresume'` as a new persistent state directory on Drive
- Added 2 new cells: **Cell 3b** (load resume) and **Cell 7** (save resume)
- Cell 6 now renders a `widgets.VBox` of `HBox(progress_bar, pause_button)` rows instead of a flat list
- Speed formatting now auto-scales between B/s / kB/s / MB/s

### ♻️ Rollback

To revert to v2.0.0: `git checkout v2.0.0` or on GitHub use the **Tags** dropdown → `v2.0.0`

---

---

## [2.0.0] — 2026-06-21

### 🐛 Bug Fixes (Breaking — original was completely non-functional)

- **Fix:** Replace `!apt install python3-libtorrent` with `!pip install libtorrent`
  — apt package is incompatible with Python 3.10+ on current Colab runtime
- **Fix:** Replace `ses.listen_on(6881, 6891)` with `ses.apply_settings({'listen_interfaces': ...})`
  — `listen_on()` was removed in libtorrent 2.0
- **Fix:** Replace `lt.torrent_info(filename_string)` with temp-file write + path load
  — `torrent_info()` requires a file path in libtorrent 2.x, not raw bytes or a string key
- **Fix:** Replace `lt.add_magnet_uri(ses, link, params)` with `lt.parse_magnet_uri(link)` + `ses.add_torrent(params)`
  — `add_magnet_uri()` was removed in libtorrent 2.0
- **Fix:** Replace `widgets.FloatSlider(disabled=True)` with `widgets.FloatProgress`
  — FloatSlider is not a progress bar; FloatProgress is the correct widget type

### ✨ New Features

- **Added:** Cell 5 — File Manager with per-file priority controls (🚫 Skip · 🔵 Normal · 🟠 High · 🔴 Maximum)
- **Added:** Bulk "Quick set all" control to apply same priority to all files at once
- **Added:** Live row color feedback in file manager based on selected priority
- **Added:** Automatic metadata wait for magnet links (polls up to 60s before showing file list)
- **Added:** Skipped file count shown in progress bar labels during download
- **Added:** Peer count and download percentage in progress bar labels
- **Added:** Input validation for magnet links (checks `magnet:` prefix)
- **Added:** `os.makedirs(SAVE_PATH, exist_ok=True)` to auto-create save directory
- **Added:** Guard check in Cell 6: warns if no torrents are queued

### 📚 Documentation

- **Added:** Full README with architecture diagram, execution flow, cell reference, bug fix details,
  feature docs, priority system table, usage guide, limitations, future enhancements, and tech stack
- **Added:** CHANGELOG.md (this file)
- **Added:** MIT LICENSE

---

## [1.0.0] — Original (FKLC)

- Original notebook by [FKLC](https://github.com/FKLC/Torrent-To-Google-Drive-Downloader)
- Used libtorrent 1.x API
- Functional until approximately 2022–2023 when Colab updated to Python 3.10+ and libtorrent 2.x became standard

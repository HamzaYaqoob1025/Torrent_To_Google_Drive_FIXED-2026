# Changelog

All notable changes to this project will be documented in this file.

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

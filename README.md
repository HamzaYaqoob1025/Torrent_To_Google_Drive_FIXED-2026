<div align="center">

# 🧲 Torrent → Google Drive Downloader
### Fixed & Enhanced Edition — 2026

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![libtorrent](https://img.shields.io/badge/libtorrent-2.x-009688?style=for-the-badge)](https://libtorrent.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()
[![Original](https://img.shields.io/badge/Based%20On-FKLC%2FTorrent--To--Google--Drive-blue?style=for-the-badge&logo=github)](https://github.com/FKLC/Torrent-To-Google-Drive-Downloader)

> **Download torrents directly to Google Drive using Google Colab — fully updated for 2026.**
> The original project by [FKLC](https://github.com/FKLC/Torrent-To-Google-Drive-Downloader) broke due to
> libtorrent 2.x API changes. This fork fixes all 5 breaking bugs and adds a new File Manager feature.

</div>

---

## 🚀 One-Click Launch

<div align="center">

### Click below — the notebook opens instantly in **your own** Google Colab account

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HamzaYaqoob1025/Torrent_To_Google_Drive_FIXED-2026/blob/main/Torrent_To_Google_Drive_FIXED.ipynb)

**👆 Click that button → notebook opens in Colab → run cells top to bottom → done**

> 💡 **How it works:** The button links to Google's official Colab GitHub integration.
> It loads the notebook directly from this repo into **your personal Colab session**.
> No download needed. No account linking needed. Just click and run.
>
> You must be signed in to your Google account for the notebook to open correctly.

</div>

---

## 📋 Table of Contents

- [What's New](#-whats-new-vs-the-original)
- [Architecture](#-architecture)
- [Execution Flow](#-execution-flow)
- [Cell Reference](#-cell-reference)
- [Bug Fixes](#-bug-fixes-applied)
- [New Features](#-new-features)
- [Priority System](#-file-priority-system)
- [Usage Guide](#-usage-guide)
- [Limitations](#-limitations--notes)
- [Future Enhancements](#-future-enhancements)
- [Tech Stack](#-tech-stack)
- [License](#-license)

---

## ✨ What's New vs the Original

| Area | Original (FKLC) | This Fork (2026) |
|------|----------------|-----------------|
| **Installation** | `apt install python3-libtorrent` ❌ broken | `pip install libtorrent` ✅ |
| **Session setup** | `ses.listen_on()` ❌ removed in 2.x | `ses.apply_settings()` ✅ |
| **Torrent file loading** | Passed raw filename string ❌ | Writes to `/tmp/` then loads path ✅ |
| **Magnet links** | `lt.add_magnet_uri()` ❌ removed in 2.x | `lt.parse_magnet_uri()` ✅ |
| **Progress UI** | `FloatSlider(disabled=True)` ❌ wrong widget | `FloatProgress` ✅ turns green on finish |
| **File manager** | ❌ not available | ✅ per-file priority & skip controls |
| **Batch priority** | ❌ not available | ✅ "Quick set all" bulk control |
| **Magnet metadata wait** | ❌ immediate crash | ✅ waits up to 60s for metadata |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Google Colab Runtime                      │
│                                                             │
│  ┌─────────────┐    ┌──────────────────────────────────┐   │
│  │  libtorrent │    │         Python Layer              │   │
│  │   2.x (pip) │◄───│  Session  │  Handles  │  Alerts  │   │
│  └──────┬──────┘    └────┬─────────────┬────────────────┘   │
│         │               │             │                     │
│         │ BitTorrent     │             │                     │
│         │ Protocol       ▼             ▼                     │
│         │          ┌──────────┐  ┌──────────┐              │
│         │          │ .torrent │  │  Magnet  │              │
│         │          │  files   │  │  links   │              │
│         │          └────┬─────┘  └────┬─────┘              │
│         │               └──────┬───────┘                    │
│  ┌──────▼──────────────────────▼────────────────────────┐   │
│  │               Torrent Session                         │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │   │
│  │  │ Handle 1 │  │ Handle 2 │  │   Handle N...    │   │   │
│  │  │ (active) │  │ (queued) │  │  (downloading)   │   │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────────────┘   │   │
│  └───────┼──────────────┼─────────────┼─────────────────┘   │
│          │ File Manager │             │                     │
│          ▼ (Cell 5)     ▼             ▼                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           ipywidgets UI Layer                        │   │
│  │  ┌───────────────┐   ┌──────────────────────────┐   │   │
│  │  │ File Priority │   │   FloatProgress Bars     │   │   │
│  │  │  Dropdowns    │   │   (live, 1s updates)     │   │   │
│  │  │  + Skip btn   │   │   green on complete ✅   │   │   │
│  │  └───────┬───────┘   └──────────────────────────┘   │   │
│  └──────────┼───────────────────────────────────────────┘   │
│             │ prioritize_files()                            │
│             ▼                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Google Drive (FUSE mount)                  │   │
│  │         /content/drive/My Drive/Torrent/             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
         ▲
         │  BitTorrent P2P Network
         │  (peers, trackers, DHT)
```

---

## 🔄 Execution Flow

```mermaid
flowchart TD
    A([🚀 Open Notebook in Colab]) --> B

    subgraph SETUP ["⚙️ Setup Phase"]
        B[Cell 1: pip install libtorrent] --> B1{Runtime\nrestart needed?}
        B1 -->|Yes| B2[Restart → re-run from Cell 2]
        B1 -->|No| C
        B2 --> C
        C[Cell 2: Create libtorrent session\napply_settings with listen_interfaces]
        C --> D[Cell 3: Mount Google Drive\nCreate SAVE_PATH directory]
    end

    subgraph INPUT ["📥 Add Torrents"]
        D --> E{How to add?}
        E -->|.torrent file| F[Cell 4a: Upload via files.upload\nWrite to /tmp/ → load torrent_info]
        E -->|Magnet link| G[Cell 4b: parse_magnet_uri\n→ ses.add_torrent]
        E -->|Both| F
        F --> H[Handle added to downloads list]
        G --> H
    end

    subgraph MANAGER ["🗂️ File Manager"]
        H --> I[Cell 5: For each handle...]
        I --> I1{Has metadata?}
        I1 -->|No — magnet| I2[Wait up to 60s for\nmetadata via DHT/peers]
        I2 --> I3[Show file list UI]
        I1 -->|Yes — .torrent| I3
        I3 --> I4[Per-file priority dropdowns\n🚫 Skip · 🔵 Normal · 🟠 High · 🔴 Max]
        I4 --> I5[Apply All Priorities button\n→ handle.prioritize_files]
    end

    subgraph DOWNLOAD ["⬇️ Download Phase"]
        I5 --> J[Cell 6: Create FloatProgress bars]
        J --> K{All complete?}
        K -->|No| L[Poll every 1s\nUpdate bars: speed · state · peers · %]
        L --> M{is_seeding?}
        M -->|Yes| N[Bar turns green ✅\nses.remove_torrent\nprint complete]
        M -->|No| L
        N --> K
        K -->|Yes| O([🎉 All downloads finished!])
    end

    style SETUP fill:#1a2a3a,color:#fff
    style INPUT fill:#1a3a2a,color:#fff
    style MANAGER fill:#3a2a1a,color:#fff
    style DOWNLOAD fill:#2a1a3a,color:#fff
```

---

## 📓 Cell Reference

| Cell | ID | Purpose | Key API |
|------|----|---------|---------|
| **Cell 1** | `install_libtorrent` | Install libtorrent via pip | `pip install libtorrent` |
| **Cell 2** | `create_session` | Init session, set listen port | `lt.session()`, `ses.apply_settings()` |
| **Cell 3** | `mount_drive` | Mount Google Drive, create save dir | `drive.mount()`, `os.makedirs()` |
| **Cell 4a** | `add_from_file` | Upload `.torrent` files | `files.upload()`, `lt.torrent_info(path)` |
| **Cell 4b** | `add_from_magnet` | Add magnet links | `lt.parse_magnet_uri()`, `ses.add_torrent()` |
| **Cell 5** | `file_manager` | Per-file priority + skip UI | `handle.prioritize_files()`, `ipywidgets` |
| **Cell 6** | `start_download` | Live progress bars + download loop | `FloatProgress`, `handle.status()` |

---

## 🐛 Bug Fixes Applied

### Fix 1 — Installation (`apt` → `pip`)
```diff
- !apt install python3-libtorrent
+ !apt-get remove python3-libtorrent -y -q 2>/dev/null || true
+ !pip install -q libtorrent
```
> **Why:** The `apt` package ships a version incompatible with Python 3.10+ (current Colab runtime), causing `SystemError` or `ModuleNotFoundError` on import.

---

### Fix 2 — Session Listen Port
```diff
- ses.listen_on(6881, 6891)
+ ses.apply_settings({
+     'listen_interfaces': '0.0.0.0:6881,[::]:6881',
+     'alert_mask': lt.alert.category_t.all_categories,
+ })
```
> **Why:** `listen_on()` was deprecated in libtorrent 1.x and **fully removed** in 2.0. Raises `AttributeError`.

---

### Fix 3 — Loading Torrent File
```diff
- "ti": lt.torrent_info(list(source.keys())[0])
+ tmp_path = f'/tmp/{filename}'
+ with open(tmp_path, 'wb') as f:
+     f.write(torrent_bytes)
+ params.ti = lt.torrent_info(tmp_path)
```
> **Why:** `torrent_info()` in libtorrent 2.x requires a **file path**, not raw bytes or a filename string. Without writing to disk first, it raises `TypeError`.

---

### Fix 4 — Magnet Links
```diff
- lt.add_magnet_uri(ses, magnet_link, params)
+ params = lt.parse_magnet_uri(magnet_link)
+ params.save_path = SAVE_PATH
+ handle = ses.add_torrent(params)
```
> **Why:** `lt.add_magnet_uri()` was **removed** in libtorrent 2.0. The replacement is `parse_magnet_uri()` which returns an `add_torrent_params` object you configure before calling `add_torrent()`.

---

### Fix 5 — Progress Widget
```diff
- widgets.FloatSlider(step=0.01, disabled=True, ...)
+ widgets.FloatProgress(
+     value=0, min=0, max=100,
+     bar_style='info',    # turns 'success' (green) on completion
+     ...
+ )
```
> **Why:** A `FloatSlider` is a draggable UI element, not a progress bar. `FloatProgress` is the semantically correct widget and provides proper visual feedback.

---

## ✨ New Features

### 🗂️ File Manager (Cell 5) — *Not in original*

The biggest new addition. After queueing torrents, Cell 5 renders an interactive panel for every torrent showing all its files with controls:

- **Per-file priority dropdown** — `🚫 Skip` · `🔵 Normal` · `🟠 High` · `🔴 Maximum`
- **Live row color feedback** — row background changes color when you change priority
- **Bulk "Quick set all"** — apply the same priority to every file in one click, then override individuals
- **Skipped files** — files set to `Skip` are completely excluded (priority=0, never downloaded)
- **Scrollable file list** — max 400px height with scroll for large torrents
- **Magnet link metadata wait** — polls `handle.status().has_metadata` every second (up to 60s) before showing the list; no crash if metadata hasn't arrived yet
- **✅ Apply All Priorities button** — sends `prioritize_files()` to all torrents at once

---

## 📊 File Priority System

libtorrent uses integer priority values per file:

| UI Label | libtorrent Value | Meaning |
|----------|-----------------|---------|
| 🚫 Skip (Don't Download) | `0` | File excluded entirely |
| 🔵 Normal | `1` | Standard priority (default) |
| 🟠 High | `4` | Downloaded before normal-priority files |
| 🔴 Maximum | `7` | Highest possible — downloaded first |

Priority values are passed as a list to `handle.prioritize_files(prios)` where index matches file index in the torrent.

---

## 🚀 Usage Guide

### Step 1 — Open in Colab (3 ways)

| Method | How |
|--------|-----|
| ✅ **Easiest** | Click the **"Open in Colab"** button at the top of this README |
| 📎 **Direct link** | [https://colab.research.google.com/github/HamzaYaqoob1025/Torrent_To_Google_Drive_FIXED-2026/blob/main/Torrent_To_Google_Drive_FIXED.ipynb](https://colab.research.google.com/github/HamzaYaqoob1025/Torrent_To_Google_Drive_FIXED-2026/blob/main/Torrent_To_Google_Drive_FIXED.ipynb) |
| 💾 **Manual** | Download `Torrent_To_Google_Drive_FIXED.ipynb` → go to [colab.research.google.com](https://colab.research.google.com) → **File → Upload notebook** |

### Step 2 — Run Cells in Order

```
Cell 1 → Cell 2 → Cell 3 → Cell 4a and/or 4b → Cell 5 → Cell 6
```

> ⚠️ If Colab asks you to **Restart runtime** after Cell 1, do it, then start from Cell 2.

### Step 3 — Change Save Path (optional)

In Cell 3, edit `SAVE_PATH`:
```python
SAVE_PATH = '/content/drive/My Drive/Torrent'   # ← change this
```

### Step 4 — Get More Free Space (optional)

Go to **Runtime → Change runtime type → Hardware accelerator → GPU**
This gives ~384 GB of temporary Colab disk space. Files still save to your Drive.

---

## ⚠️ Limitations & Notes

| Topic | Note |
|-------|------|
| **ToS** | Google Colab's Terms of Service prohibit using Colab for P2P file sharing. Use responsibly and only for content you have rights to download. |
| **Session timeout** | Colab disconnects after ~90 min idle or 12h total. Incomplete downloads will be lost from Colab disk, but already-written Drive files remain. |
| **Speed** | Download speed depends on Colab's network bandwidth and the number of seeders. Speeds of 5–50 MB/s are typical. |
| **Drive space** | Google Drive free tier is 15 GB. Large torrents may fill it. Consider using a paid plan or cleaning up beforehand. |
| **Magnet metadata** | Magnet links require DHT/tracker communication to fetch metadata before files are known. This can take 10–60 seconds. Cell 5 handles this automatically. |
| **Re-running** | You can re-run Cell 4a or 4b multiple times to queue additional torrents before running Cell 6. |

---

## 🔮 Future Enhancements

These are planned improvements that could be added in future versions:

### 🟡 Near-term (straightforward to implement)

| # | Enhancement | Description |
|---|------------|-------------|
| 1 | **Pause / Resume buttons** | Add `handle.pause()` / `handle.resume()` buttons per torrent in Cell 6 |
| 2 | **ETA display** | Calculate and show estimated time remaining based on download rate and remaining bytes |
| 3 | **Speed limit setting** | Let user set max download/upload rate via `ses.apply_settings({'download_rate_limit': N})` |
| 4 | **Custom save path per torrent** | Allow different Drive folders for different torrents in the file manager |
| 5 | **Auto-remove completed** | Optionally auto-remove seeding torrents after completion to free Colab memory |
| 6 | **Re-run safety check** | Detect if a torrent already exists on Drive and skip or resume instead of re-downloading |

### 🟠 Medium-term (more work required)

| # | Enhancement | Description |
|---|------------|-------------|
| 7 | **Multiple Drive accounts** | Support mounting multiple Google accounts for larger combined storage |
| 8 | **Download queue with order** | Priority order between torrents (not just within them) — start next when current finishes |
| 9 | **Notifications** | Send a Colab/email notification when a download completes (via `smtplib` or ntfy.sh) |
| 10 | **Sequential download mode** | Enable `sequential_download` flag for streaming-friendly file order |
| 11 | **Tracker list editor** | UI to add custom trackers to boost peer discovery for slow/unpopular torrents |
| 12 | **Piece progress bar** | Show individual piece map (bitmask visualization) for more granular progress |

### 🔴 Long-term (significant effort)

| # | Enhancement | Description |
|---|------------|-------------|
| 13 | **Web UI via ngrok** | Run a Flask/FastAPI server inside Colab exposed via ngrok for a full web interface |
| 14 | **Scheduled downloads** | Set a time to start downloading (e.g., off-peak hours) using Python `sched` module |
| 15 | **OneDrive / Dropbox support** | Extend beyond Google Drive using `rclone` mounted inside Colab |
| 16 | **Torrent from URL** | Fetch `.torrent` files directly from a URL instead of requiring manual upload |
| 17 | **Resume across sessions** | Save `fastresume` data to Drive and reload on next Colab session |
| 18 | **Torrent search integration** | Search public torrent indexes directly from the notebook UI |

---

## 🛠️ Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Runtime | Google Colaboratory | Current |
| Language | Python | 3.10+ |
| Torrent engine | [libtorrent](https://libtorrent.org/) | 2.x (PyPI) |
| UI widgets | [ipywidgets](https://ipywidgets.readthedocs.io/) | 7.x / 8.x |
| Cloud storage | Google Drive (FUSE) | via `google.colab.drive` |
| File picker | `google.colab.files` | Built-in |
| Notebook format | Jupyter `.ipynb` | nbformat 4 |

---

## 📁 Repository Structure

```
Torrent_To_Google_Drive_FIXED-2026/
│
├── Torrent_To_Google_Drive_FIXED.ipynb   # Main notebook — upload to Colab
├── README.md                              # This file
├── CHANGELOG.md                           # Version history
└── LICENSE                                # MIT License
```

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## 🙏 Credits

- **Original project**: [FKLC/Torrent-To-Google-Drive-Downloader](https://github.com/FKLC/Torrent-To-Google-Drive-Downloader)
- **libtorrent**: [libtorrent.org](https://libtorrent.org/) — the BitTorrent engine powering this
- **This fork**: Updated and enhanced for libtorrent 2.x and modern Colab (2026)

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">

**⭐ If this saved you time, please star the repo!**

Made with ❤️ for the open-source community

</div>

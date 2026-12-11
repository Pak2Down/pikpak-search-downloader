# ⚡ PikPak SD v1.0 — Smart Search & 8–16x Batch Downloader

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-2D3748?style=flat-square)](#quick-start)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](LICENSE)
[![PikPak Invite](https://img.shields.io/badge/PikPak-Invite%20Code%2033284309-F59E0B?style=flat-square)](https://mypikpak.com/drive/activity/invited?invitation-code=33284309)

A fast, lightweight **companion desktop utility for Windows** that pairs seamlessly with your PikPak account—combining multi-source public share & magnet discovery with high-speed batch downloading (**8 to 16 simultaneous files**) powered by PikPak's cloud caching engine.

---

## ⚡ Built to Supercharge Your PikPak Workflow

Designed specifically for desktop power users who manage large download queues on PC:

- **🔍 Multi-Source Public File & Link Discovery:** Searches verified share vaults and public web indexes (`Vault → Google → Bing → DuckDuckGo` + Cloud Magnets) so you can find public `mypikpak.com/s/` links and magnets right inside the app.
- **🚀 8 to 16 Simultaneous File Downloads:** Automatically scales with your PikPak tier—Free accounts download cleanly at 1 file at a time, while **PikPak VIP** accounts auto-boost to **8 simultaneous files** (adjustable up to **16** in Settings).
- **⚡ Segmented HTTP Range Acceleration:** Splits large files across up to **30 concurrent HTTP connections** with block-level resume to saturate your PC's download bandwidth.
- **🧹 Automatic Cloud Space Housekeeping:** Cleans up temporary restored/cached files on your PikPak Drive right after downloading to your PC, plus a **1-Click Empty Trash** tool in Settings.

---

## 🎁 Step 1: Create a Free PikPak Account & Support the Project

Every free PikPak account starts with **6 GB** of high-speed cloud storage and instant magnet caching, while upgrading to **PikPak VIP** unlocks **10 TB** of cloud storage plus the **8–16 simultaneous file** acceleration in this app:

| Resource | Link |
| :--- | :--- |
| 🎁 **Free PikPak Account (6 GB Cloud)** | **[Create Free PikPak Account](https://mypikpak.com/drive/activity/invited?invitation-code=33284309)** (`Code: 33284309`) |
| 📝 **+Register (gold sidebar button)** | **[Register with Developer Invite Link](https://mypikpak.com?invitation-code=33284309)** |
| 👑 **PikPak VIP (10 TB + 8–16x Parallel Boost)** | **[Upgrade to PikPak Premium](https://mypikpak.com/drive/payment?invitation-code=33284309)** |
| ⚡ **Cloud Torrent / Magnet Boost** | **[How PikPak Torrent Cloud Caching Works](https://mypikpak.com/bt-intro?invitation-code=33284309)** |
| 🌐 **Official PikPak Web Drive** | **[Open PikPak Official Website](https://mypikpak.com/en-US?invitation-code=33284309)** |
| 💼 **Creators & Affiliates (+10% Bonus)** | **[Join PikPak Referral Program Pro](https://mypikpak.com/referral/intro?invite_code=tB582s9e)** |

> **💖 Support the Project:** I built this companion app to be completely free, with no paywalls or locked features. If it saves you time finding files and speeding up your downloads, creating your account or upgrading through the invitation links above costs you nothing extra — and it truly helps keep this project alive with regular updates and new features!

---

## ✨ Key Features

- **Priority Share-Link Search (`Vault → Google → Bing → DuckDuckGo`):**
  - Prioritizes verified PikPak Share links from your **Priority Share Vault** (local JSON vault or live cloud index) first, followed sequentially by **Google Custom Search**, **Bing Search**, and **DuckDuckGo**.
  - **Cloud Magnet On by Default:** the **Cloud Magnet** checkbox (`Knaben`, `Torrents-CSV`, `APIBay`) is ticked at start, but results are always ranked **Priority Vault shares → other share links → magnets**, so your own vault links stay on top. Untick it for share links only.
- **Direct Link & Magnet Paste:** Paste any `https://mypikpak.com/s/...`, `magnet:?xt=urn:btih:...`, or 40-char `InfoHash` straight into the search bar to resolve and download immediately.
- **Account buttons (sidebar):** one smart gold button — `+Register` (invite link above) while signed out, `👑 Upgrade VIP` on a Free account, `💼 Referral Pro` on a Premium account — then one smart `🔑 Sign In` button that turns into `🚪 Sign Out` once you are signed in → `⚙ Settings`. Sidebar order: Search → Cloud Drive → Downloads → History. In the Sign-In dialog the main button is **one smart button**: `Sign In Now` while you are signed out, `Sign Out` while you are signed in. The button below it is **Sign Up** when signed out, becomes `👑 Upgrade VIP` on a Free account and `💼 Referral Pro` on a Premium account. The account pill shows `used / limit` for **Free and Premium** accounts (Premium: `• VIP 120 GB/10 TB`).
- **Download Queue in the Downloads tab:** the same full panel as in Search (speed, Pause / Resume / Stop / Open Folder / Clear, folder + file progress, Retry) so you can watch running and finished files there too.
- **Windows-style multi-select in Search *and* Cloud Drive:** drag-marquee, click, `Ctrl`+click, `Shift`+click (range), `Ctrl`+`A`, `Esc`, tick boxes, **Select All / Clear / Download Selected (n)**. Works on files and folders. Only the cards whose state changes are repainted and the list auto-scrolls when you drag past its top/bottom edge, so selecting long lists stays smooth.
- **Cloud Drive 🏠 Home:** a centred **Home** button jumps from any sub-folder straight back to the PikPak root in one click (`Back` still goes back one level). **Double-click a folder** to open it (the `Open` button still works).
- **Cloud Drive search:** the root is called **All Files**. The box next to *Download Selected* searches your own saved files across the whole Cloud Drive (type, press `Enter` or `🔍`; every word must appear in the name). Hits show the folder they live in and can be selected/downloaded like any other item; `Esc`, an empty box + `Enter`, `Back` or `Home` return to the folder view. Folders with more than 100 items are listed completely (paged).
- **Clear layout:** every tab groups its buttons by job. *Cloud Drive*: row 1 selection (`Select All`, `Download Selected`) and navigation (`⬅ Back`, `🏠 Home`, `🔄 Refresh`), row 2 view (`Sort:` and the search box), with the current path at the bottom. *Search*: title and result count, then `Select All`, `Clear`, `Download Selected` with the sort buttons at the right end. The narrow Download Queue panels (Search and Cloud Drive) show `Pause`, `Resume`, `Stop` and `Clear`; `Open Folder` stays on every folder card (`📂`), in the right-click menu and in the full-width Downloads tab.
- **Right-click menus (Search, Cloud Drive, Downloads; History has none):** right-click a result / file for its actions (Download, Open in Browser, Copy link, Open Folder, Save to Cloud for magnets; Open and Download for Cloud Drive items) plus Select All, Clear Selection, **Download Selected (n)**, **Download All (n)** (asks first above 20 items), Back / Home / Refresh and `Search my files` in Cloud Drive, a `Sort by` submenu with the active order ticked and `Change Folder` in Search. Right-click inside a Download Queue panel for Show/Hide files, Open Folder, Retry, Pause, Resume, Stop and Clear. As in Explorer, right-clicking an unselected card selects it first, while a selected card keeps the whole selection.
- **Sort by Name / Size / Type:** a `Sort:` bar sits above the Cloud Drive list (`Name`, `Size`, `Type`) and above the Search results (`Name`, `Size`). Click a key to sort low → high (`▲`), click it again for high → low (`▼`); in Search a third click returns to the relevance order. In Cloud Drive folders always stay on top. **Name** is a raw string sort like JavaScript's default `sort()`: no locale rules, no natural-number sorting, plain character-code order, with the classes ordered special characters (`( [ _ - . @ ...`) → digits `0-9` → `A-Z` → `a-z` → non-ASCII. **Type** is the file extension (`mp4`, `txt`, ...).
- **File type next to the size:** Cloud Drive file cards and the file rows of an expanded Download Queue folder show the type right after the size (`1.2 GB  •  🏷 mp4`, a file without extension shows `file`). Folders have no type.
- **Download Queue in Cloud Drive too:** the Cloud Drive tab shows the same Download Queue panel as Search on its right side, so you can start downloads from your drive and watch them without switching tabs.
- **Downloads tab = full Download Queue:** the same panel as the Search tab (speed, Pause / Resume / Stop / Open Folder / Clear, `x/y Folders • x/y Files`, bytes, per-folder and per-file progress, Retry) but full width.
- **Multi-connection downloads (speed):** big files (8 MB+) are fetched with several HTTP Range connections at once, like a download manager, so a single slow connection no longer caps your speed. Free accounts use up to 8 connections for their one file; Premium shares a total of 30 connections between the parallel files (5 parallel files = 6 connections each). A big file always gets at least 4 connections (up to 8) while multi-connection mode is on, and the progress display is refreshed only ~2.5 times per second so repainting the window never slows the download threads. Each finished file logs its average MB/s to `logs/app.log`. Tune with `download_connections` in `config.json` (default `30`, which is also the maximum; `1` = off). Interrupted segmented downloads resume block by block. If the server answers `503`/`429`/`502`/`504` (too many connections at once), only that block is retried with a growing pause (honouring `Retry-After`) and the file automatically drops to fewer connections instead of failing. If you still see `503` errors, lower `download_connections` (for example to `20`).
- **Compact download queue:** every folder card starts collapsed (title, status, `done/total`, size, live MB/s and, in the Downloads tab, the time left); click `▸` to open the file list.
- **Real-Time Download HUD (`MB/s` Speed & Progress):**
  - **Download PC:** Caches the share or magnet on PikPak Cloud, resolves direct HTTPS links, streams with real-time **`MB/s` transfer speed**, progress bar + cancel support, and atomic `.part` file saving.
  - **Save Cloud:** Sends magnets straight to your PikPak Drive (`My Pack`) without using local bandwidth.
- **🚀 Auto-Boost Parallel Downloads (8 to 16 Simultaneous Files):**
  - The app checks your account tier automatically: **Free accounts download 1 file at a time**, while **PikPak VIP accounts auto-boost to 8 simultaneous files** (adjustable in **Settings from 1 to 16** via `parallel_downloads` in `config.json`).
  - **Multi-folder queue:** several folders in the Download Queue are processed in parallel, always finishing the files of the **same folder first**.
  - **Look-ahead:** when only the last few files of folder A remain, free slots are immediately filled with files from folder B (e.g. 2 files left in A → 6 files of B start, keeping 8–16 active).
  - **One Speed Limit for all streams:** the footer Speed Limit slider is a *total* MB/s shared across all parallel downloads.
- **Daily Free-Limit Guard (20 GB/day):** Free accounts get a live `Today: X / 20 GB` counter in the footer (turns gold at 80%, red at 100%). When the allowance is used up, the app stops *before* restoring more shares and invites you to **[upgrade to Premium](https://mypikpak.com/drive/payment?invitation-code=33284309)**; files already downloading are allowed to finish. Change the cap with `daily_limit_gb` in `config.json` (`0` disables it).
- **Resume & Fault Tolerance:**
  - **Resume interrupted downloads (HTTP Range):** a dropped connection keeps the `.part` file; the next attempt continues from the last byte (`If-Range` protects against the remote file having changed) instead of starting over. Each file is retried automatically up to 4 times.
  - **One bad file never kills the folder:** failing files are marked with their error and the rest of the folder keeps downloading. The folder finishes as **⚠ Partial** and shows a **↻ Retry** button that re-runs only the missing files (files already complete on disk are skipped — switch off with `skip_existing_files: false`). Fatal problems (storage full, expired session, disk full, daily limit) still stop the folder immediately.
  - **Queue survives closing the app:** unfinished folders are saved to `queue_state.json` and offered for resuming at the next start.
- **Smooth window:** download progress repaints the queue at most ~4 times per second, adding or clearing a folder only creates or removes that one card, Cloud Drive and History show 60 / 40 items at a time (scroll down or press **Show more**; Ctrl+A still selects everything), search results appear a few cards at a time, and the window is re-wrapped only after you stop resizing it. If the GUI still stutters, `logs/app.log` lists the culprit as `Slow UI: <function> took N ms` or `UI stalled for about N ms`.
- **Diagnostics:** everything important is written to `logs/app.log` (rotating, 4 x 1 MB). Tokens, passwords, pass codes and signed-URL queries are masked automatically, so the file can be attached to a bug report. **Settings → 📄 Open Log Folder** opens it.
- **Auto Cloud Cleanup & Quota Saver:** Automatically deletes temporary restored/cached files after downloading to preserve your 6 GB Free quota, plus a **1-Click Empty Trash** tool inside Settings.
- **Live Quota & VIP Status Bar:** Displays your live storage usage (`Used / Limit`) for Free **and** Premium accounts and automatically refreshes expired access tokens.
- **Multilingual UI (`English` default / `中文`):** Switch languages anytime with 1 click in the top bar (`🌐 EN / 中文`).

---

## 🚀 Quick Start (Windows 64-bit)

1. Go to the **[Releases](../../releases)** page and download **`PikPak-SD-v1.0-win64.zip`**.
2. Extract the `.zip` archive to any folder on your PC (no Python installation required).
3. Double-click **`PikPak-SD.exe`**, sign in with your PikPak account, and start searching!

---

## 🔑 Signing In (Password or Access Token)

You can sign in directly inside the app using your **Email / Phone + Password**.

If PikPak triggers a web image CAPTCHA on your IP address:
1. Log in on [PikPak Official Website](https://mypikpak.com/en-US?invitation-code=33284309) in your browser.
2. Press `F12` → **Application** (Chrome/Edge) → **Local Storage** → `https://mypikpak.com`.
3. Copy your `access_token` (starts with `eyJ...`) and paste it into the Email/Token field inside the app's Sign-In dialog.

---

## ⚙️ Optional: Enable Google Custom Search for More `mypikpak.com/s/` Links

1. Click **⚙ Settings** in the top bar.
2. Enter your **Google API Key** and **Search Engine ID (CX)** (or rename `config.example.json` to `config.json` and fill in the keys).
3. Save — the Share Links mode will now include Google index results alongside Bing, DuckDuckGo and GitHub.

> **Note:** Google's Custom Search JSON API is closed to new customers and is scheduled to end on 2027-01-01, so only existing API keys keep working. The Google step needs *both* the API key and the Search Engine ID (CX); if either is empty, the step is skipped and Bing / DuckDuckGo / GitHub are used.

---

## ⚠️ Disclaimer

This project is an unofficial companion utility for PikPak users. It only queries publicly indexed sources and interacts with your own PikPak account via standard APIs. Users are responsible for complying with PikPak's Terms of Service and applicable local laws.

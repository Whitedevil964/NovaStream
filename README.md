<div align="center">

<img src="static/img/logo.png" alt="NovaStream Logo" width="110" />

# NovaStream PC (`v2.6.5`)

**Standalone Windows 10/11 anime streaming client with MPV + Anime4K 4K upscaling, Live Watch Party Rooms, Verified 100K XP Ranks, Local Subtitles & 1-Tap Handoff.**  
*Built by Zaid (`Whitedevil964`) — ad-free, fast, and synced seamlessly with NovaStream Mobile.*

[![Version](https://img.shields.io/badge/Version-v2.6.5-E11D48?style=for-the-badge)](https://github.com/Whitedevil964/NovaStream/releases/tag/v2.6.5)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-06B6D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Whitedevil964/NovaStream/releases/latest)
[![Website](https://img.shields.io/badge/Website-nova--stream.app-6D28D9?style=for-the-badge)](https://www.nova-stream.app)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jQ2xYVj77r)

</div>

---

## Screenshots (`v2.5.0`)

| Cinema Onboarding Collage | Spotlight Discover |
| :---: | :---: |
| <img src="./screenshots/01_onboarding.png" alt="NovaStream PC Onboarding Collage"/> | <img src="./screenshots/02_discover.png" alt="NovaStream PC Discover Spotlight"/> |

| Weekly Airing Schedule | Seasons & Genres Explorer |
| :---: | :---: |
| <img src="./screenshots/03_schedule.png" alt="NovaStream PC Airing Schedule"/> | <img src="./screenshots/04_search.png" alt="NovaStream PC Search & Genres"/> |

| Watchlist & Offline Vault | Stats, XP Rank & 2026 Wrapped |
| :---: | :---: |
| <img src="./screenshots/05_library.png" alt="NovaStream PC Library"/> | <img src="./screenshots/06_stats_wrapped.png" alt="NovaStream PC Stats & Wrapped"/> |

<p align="center">
  <img src="./screenshots/07_settings_cloud_sync.png" width="820" alt="NovaStream PC Settings & Cloud Sync"/>
</p>

---

## Highlights & Features (`v2.6.5`)

### 🏴‍☠️ New in `v2.6.5` — Arc Timeline, Canon/Filler Badges & Live Countdowns
- **Arc Timeline & Skip Fillers (`#136` / `#138`):** Interactive story arc filter pills (*East Blue*, *Alabasta*, *Marineford*, *Wano*, *Pain*, *Soul Society*, etc.), inline **`CANON` / `MIXED` / `FILLER`** episode badges, and a one-tap **`Skip Fillers`** toggle.
- **Live Next-Episode Countdowns (`#114`):** Real-time **`⏱ Ep N · Xd Xh`** airing badges across Discover cards, Weekly Schedule, and Anime Detail headers.
- **Distinct New-User vs. What's New Tour:** Returning users get a clean, versioned **What's New** highlights screen instead of repeating the 4-step new-user setup wizard.

### 🇮🇳 `v2.6.4` — Unified Discover + Hindi Dub, 18+ Filter & 1000+ Episode Fix
- **Hindi Dub Merged Into Discover:** Browse **`🇮🇳 Hindi Dub`** right inside **Discover**, featuring the **`🇮🇳 Newly Dubbed in Hindi`** shelf and **`Also Available in Hindi Dub →`** cross-links on Anime Detail modals, plus **`Download Unwatched`** batch queuing.
- **18+ / Mature Filter & Settings Toggle:** Added **All / Series / Movies / `🔞 18+ / Mature`** filters in Hindi Dub gated by **Settings → `Show 18+ / Mature Hindi Content`** (default OFF, filtering mature titles out of catalog & search when disabled while keeping family titles like *Shin-chan* visible).
- **Fixed Long-Running Episode Lists (`1180+`):** Fixed ongoing anime episode numbering (e.g., *One Piece*) using AniList `nextAiringEpisode`, parsed explicit episode numbers cleanly, and added `1–100` episode range chunks.

### 🛡️ `v2.6.3` — Season 2 Leaderboard Reset & Stricter Anti-Cheat
- **Fresh Season 2 Leaderboard (`leaderboard_v2`):** Clears legacy inflated scores so only verified `v2.6.3+` players compete.
- **5-Minute Playback Floor & 24 Eps/Day Cap:** Requires `>= 300s` real playback, tightens bulk-burst filtering, and clamps leaderboard uploads to mathematical upper bounds.

### 🎨 `v2.6.2` — 4 Anime Themes & Custom Theme Studio
- **4 New Presets (10 Total):** **Shadow Monarch**, **Sakura Blossom**, **Cyberpunk Neon**, and **Nichirin Gold**.
- **Custom Theme Studio:** Pick your own live `Primary`, `Secondary`, `Background`, `Surface`, and `Dark/Light Text` palette in **Settings → Theme & Appearance** (synced with Mobile).

### 🏆 `v2.6.1` — Verified Anti-Cheat XP, 100K Ranks & Rare Drops
- **Verified Playback Anti-Cheat:** Manual "Mark Watched" no longer farms XP or watch hours; requires real playback (`>= 120s`), filters bulk bursts, and awards `✓` **100% Verified** badges on the Leaderboard.
- **12-Tier Mid-Hard Ladder (up to 100,000 XP):** Climb from *Academy Student* (`0 XP`) to *Eternal Otaku God* (`100,000 XP`) with glowing rank frames.
- **5% Rare Drops, Streak Freezes & Heatmap Palettes:** Surprise cosmetic drops on verified episodes, automatic Streak Freezes, **Weekend 2x XP**, **Near-Miss Discover Bar**, and 5 Heatmap palettes.

### 🎉 `v2.6.0` — Watch Party, Local Subtitles & 1-Tap Handoff
- **Live Watch Party Rooms:** Create or join 6-character rooms right inside the player with synced Play/Pause/Seek, live member count, and `@username` chat across PC & Mobile.
- **Local Video + External Subtitles:** Open any `.mp4` / `.mkv` / `.webm` file from Library with optional `.srt` / `.ass` subtitles in MPV + Anime4K.
- **Active 1-Tap PC ↔ Mobile Handoff:** Send your active episode & timestamp straight to your phone, or resume from your phone with one click.

### 🚀 `v2.5.1` — In-App Auto-Updater & Telemetry
- **One-Click In-App Auto-Updater:** Checks GitHub Releases automatically (or via **Settings → Check for Updates**), renders clean formatted release notes, downloads `NovaStream_Setup.exe` with live progress, and launches the installer directly.
- **Zero-Elevation User Data Storage:** Packaged Windows installs store SQLite data, downloads, and MPV shader cache safely inside `%LOCALAPPDATA%\NovaStream`.
- **Live Telemetry:** Anonymous install & active presence sync alongside NovaStream Mobile.

### 🎬 Video Engine & Anime4K Real-Time Upscaling
- **MPV Hardware Playback + Built-In Player:** Watch in-app or launch hardware-accelerated **MPV** with **Anime4K** (`Mode A HQ`, `Mode A Fast`, `Restore VL`).
- **Auto Audio Preference:** Automatically prefers your chosen audio language (**Sub**, **English Dub**, or **Hindi Dub**) even when resuming from Continue Watching.
- **Offline Downloads:** Save episodes locally via bundled `ffmpeg`, `deno`, and `yt-dlp`.

### ☁️ Real-Time Sync, Google Profiles & QR LAN Handoff
- **Netflix-Style Sync:** Pause on your Android phone and resume at the exact timestamp on PC (shared with [nova-stream.app](https://www.nova-stream.app) & **NovaStream Mobile**).
- **Privacy Profiles:** Customize your `@username` handle and Torii/anime avatar while keeping your Google email, name, and photo masked on the community leaderboard.
- **PC ↔ Mobile QR Sync:** Pair directly over local Wi-Fi via Bearer-authenticated `NOVA2:` transfer codes.

### 🎨 Stitch UI, Themes & Cinema Onboarding
- **Full-Screen Poster Collage Onboarding:** First-launch and update tour with live Color Theme & Audio preference setup + Google Sign-In or Guest mode.
- **6 Live Palettes + OLED Mode:** `Vivid Prism Dark`, `Vivid Prism Light`, `Midnight Cyan`, `Sunset Ember`, `Crimson & Sky`, `Forest & Amber`, plus Pure Black OLED.
- **Stats & 2026 Wrapped:** XP rank ladder, 364-day watch activity heatmap, Genre Mastery Radar, Discord Rich Presence, and right-click quick actions.

---

## Installation

1. Download **`NovaStream_Setup.exe`** (`v2.6.3`) from the **[Releases page](https://github.com/Whitedevil964/NovaStream/releases/tag/v2.6.3)** or **[nova-stream.app](https://www.nova-stream.app)**.
2. Run `NovaStream_Setup.exe` (bundles everything: runtime, MPV + Anime4K shaders, `ffmpeg`, `deno`, and `node` — no external setup required).


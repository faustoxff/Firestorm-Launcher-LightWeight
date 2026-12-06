# Ember Launcher

A small, native **Linux** launcher for the **Firestorm** World of Warcraft private server
(*Midnight* 12.0.7). Sign in, install/update/verify the client, manage addons and play
through Proton — no Windows VM needed.

Version 2 is a rewrite in **Rust**: an **11.6 MB** download (the Python version was 168 MB).

## Download

Grab the latest **`.tar.gz`** (or the `.AppImage`) from the
[**Releases**](https://github.com/faustoxff/Firestorm-Launcher-LightWeight/releases) page,
extract it, and double-click the `.AppImage`.

Existing users of the Python version update themselves automatically.

## Requirements

- A modern 64-bit Linux distro (glibc 2.35 or newer: Fedora 36+, Ubuntu 22.04+, Arch, Nobara, Mint…).
- **Wine** and a **Proton GE** build in `~/.steam/root/compatibilitytools.d/`.
  GE-Proton **10.x** is recommended: GE-Proton 11.x crashes Midnight on startup in testing.
- **WebKitGTK 4.1** for the sign-in window (`webkit2gtk4.1` on Fedora, `libwebkit2gtk-4.1-0` on Ubuntu).
- About **130 GB** free disk space for a fresh Midnight install, or about **30 GB** to update
  an existing The War Within client in place.

## Features

- Native **Cloudflare Turnstile** sign-in
- Install / update / verify the Midnight client — parallel, resumable, md5-checked downloads;
  updates an existing The War Within install in place; downloads only what is missing
- **"Already installed?"** — point it at an existing install, no re-download
- Live news, realm status and online players
- Addon browser (WoWInterface + Tukui) filtered by your game version, with updates
- Picks a Proton build that works, pins the right GPU, uses GameMode if installed
- Closes itself 2 minutes after the game starts to free memory
- Auto-updates itself

## First run

1. Open the launcher and **Sign in** with your Firestorm account.
2. **Settings** → choose your install folder (or use **Already installed?**).
3. **Play** — the game opens at the WoW login screen; type your password.

## Disclaimer

Unofficial, community-made. Not affiliated with or endorsed by Firestorm or
Blizzard Entertainment. Use at your own risk.

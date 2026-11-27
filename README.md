# Firestorm Launcher — LightWeight

A fast, native **Linux** launcher for the **Firestorm** World of Warcraft
private server (*Midnight* 12.0.7). Sign in, install/update/verify the client,
manage addons and play through Proton — no Windows VM needed.

## Download

Grab the latest **`.tar.gz`** from the
[**Releases**](https://github.com/faustoxff/Firestorm-Launcher-LightWeight/releases)
page, extract it, and double-click the `.AppImage` inside.

> The `.tar.gz` keeps the file executable, so you don't need to touch the
> terminal or mark anything as executable.

## Requirements

- A modern 64-bit Linux distro (CachyOS, Nobara, Arch, Fedora, Ubuntu, Mint…).
- About **130 GB** free disk space for a fresh Midnight install, or about
  **30 GB** to update an existing The War Within client in place.
- Wine (system `wine`) and a **Proton GE** build in
  `~/.steam/root/compatibilitytools.d/`. GE-Proton **10.x** is
  recommended: GE-Proton 11.x crashes Midnight on startup in testing.

## Features

- Native **Cloudflare Turnstile** sign-in
- Install / update / verify the Midnight client — parallel, resumable, md5-checked
  downloads; updates an existing The War Within install in place
- **"Already installed?"** — point it at an existing install, no re-download
- Live news, realm status and online players
- Load addons from `.zip` files in one click
- Launches via Proton GE (a build that works is auto-selected) with GPU tuning,
  GameMode and faster-startup defaults
- Compares your game data with the server and downloads only what is missing
- Verify and Deep check for the game data
- Minimises to the system tray while you play
- Auto-updates itself

## First run

1. Open the launcher and **Sign in** with your Firestorm account.
2. **Settings** → choose your install folder (or use **Already installed?**).
3. **Play** — the game opens at the WoW login screen; type your password.

## Disclaimer

Unofficial, community-made. Not affiliated with or endorsed by Firestorm or
Blizzard Entertainment. Use at your own risk.

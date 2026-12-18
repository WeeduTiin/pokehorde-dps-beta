# PokéHorde Helper (Public Beta)

Official Beta Releases repository for **PokéHorde Helper** — a strictly read-only, open-JS Chromium (MV3) companion extension for `https://pokehorde.com`.

- **Download & Showcase:** https://pokehorde-dps-relay.pokehordehelper.workers.dev/beta
- **Privacy Policy:** https://pokehorde-dps-relay.pokehordehelper.workers.dev/privacy
- **Latest Beta:** `v1.4.0-beta` (`pokehorde-dps-v1.4.0-beta.zip`, `128654` bytes)
- **SHA-256:** `7ded11d1a3713c373ddd0481815c691597675a137f4cd0a4da6234f1c80ae647`

## Features
- **Expedition Boss DPS Meter**:
  - Real-time personal damage, DPS, and share on Expedition bosses.
  - Per-skill damage breakdown (`LMB / RMB / Q / E / Space`) across Pokémon swaps, calibrated from live game formulas.
  - Live **multiplayer party sync** (public boss rooms or private party/guild codes) plus offline **Solo** mode.
  - Boss type weakness pills, Pokémon sprites, **Mini HUD** mode, scalable overlay (`90% / 100% / 115%`), click-through Lock (`Alt+L`), Preview (`Alt+M`), and **Last Boss** report (`Alt+H`).
  - Exportable 2x **PNG report cards** and 1-line chat summaries.
  - Collapsible **Type Passives (Expedition)** reference for all 18 types (auto-synced with game patch detection).
- **Floating Expedition Radar** (click **Open Radar** in the extension popup):
  - Real `pokehorde.com` Expedition map with high-contrast coral biome contour highlights.
  - Live **5-hour generation rotation (`Gen 1–9`)** tracker & countdown timer.
  - Pokémon search (isolated from game hotkeys) showing whether it's in rotation now or when it returns.
  - Click map to expand / collapse full-window inside the Radar overlay.
  - Hover any biome to preview active-generation Pokémon sprites & alpha/elite indicator.
  - **Favorites (★)** wishlist with green/amber rotation status dots.
- **Elite Spawn Alerts**:
  - Independent **On / Off** toggles for **Zone Boss** (purple crown, alerts 2 min before & on spawn) and **Rare Elite** (gold crown).
  - Clean SVG crown sprites, optional Web Audio alert sound, and `Zone · Biome` display (no raw coordinates).
  - Once-per-session notification when a favorited Pokémon is in the active rotation.
- **5 Languages**: `EN`, `RU`, `ES`, `PT`, `DE`.

## What's New in `v1.4.0-beta`
- **Renamed to PokéHorde Helper** — expanding beyond DPS tracking into a full Expedition companion.
- Added the **Floating Expedition Radar** (5h rotation, search, coral biome highlights, expand-on-click, hover sprite tooltips, Favorites).
- Added **Elite Spawn Alerts** (`Zone Boss` & `Rare Elite` independent toggles, SVG crowns, sound, favorite-in-rotation alerts).
- Added full 5-language localization for all new Radar & Elite UI labels.
- **Bug fixes**: Fixed `Unchecked runtime.lastError` in `popup.html` when sending messages to non-game tabs or closing popups quickly.

## How to Install (30 seconds)
1. Download **`pokehorde-dps-v1.4.0-beta.zip`** from the [Releases](https://github.com/WeeduTiin/pokehorde-helper-beta/releases) page and unzip it into any folder.
2. Open `chrome://extensions` and enable **Developer mode** (top right).
3. Click **Load unpacked** and select the unzipped folder, then open `https://pokehorde.com`.

## Security & Transparency
- **100% unminified, readable JavaScript** inside `src/` (no obfuscation, no `eval`).
- **Strictly read-only** (`pokehorde.com/*` only — never injects packets, never reads passwords, cookies, or Firebase tokens).
- In the **Beta build**, anonymous *Skill Calibration Logs* start **ON** to calibrate DPS formulas faster; you can turn it **OFF in 1 click** inside the popup at any time.
- **100% unminified, readable JavaScript** inside `src/` (no obfuscation, no `eval`).
- **Strictly read-only** (`pokehorde.com/*` only — never injects packets, never reads passwords, cookies, or Firebase tokens).
- In the **Beta build**, anonymous *Skill Calibration Logs* start **ON** to calibrate DPS formulas faster; you can turn it **OFF in 1 click** inside the popup at any time.


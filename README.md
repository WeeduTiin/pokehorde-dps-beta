# PokéHorde Boss DPS Meter (Beta Releases)

> **Official Beta Showcase & Install Guide:** https://pokehorde-dps-relay.pokehordehelper.workers.dev/beta

A lightweight, strictly **read-only** Chromium (MV3) overlay for **PokéHorde (`https://pokehorde.com`)** that tracks live Expedition boss damage, DPS, skill breakdowns (`LMB / RMB / Q / E / Space`), boss type weaknesses, Mini HUD, and synced party damage.

## Download & Install (30 seconds)
1. Download **`pokehorde-dps-v1.3.0-beta.zip`** from the latest [Releases](../../releases) entry and unzip it into a folder.
2. Open `chrome://extensions` and enable **Developer mode** (top right).
3. Click **Load unpacked** and choose the unzipped folder, then open `pokehorde.com`.

## Security & Read-Only Verification
- **100% readable JavaScript:** No obfuscation or eval is used inside the `.zip` — feel free to inspect `manifest.json` and `src/page-hook.js` before loading.
- **Zero credentials touched:** Never reads or sends PokéHorde passwords, Firebase tokens, cookies, or private chat.
- **Beta Skill Telemetry:** Enabled by default in Beta builds (`Skill Calibration Logs`) to calibrate skill multipliers across more Pokémon/bosses — sends anonymous fight numbers only (no trainer names, no account/party IDs) and can be turned **Off** in 1 click inside the extension popup. See [PRIVACY.md](PRIVACY.md).

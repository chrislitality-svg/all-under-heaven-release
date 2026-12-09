<p align="center">
  <img src="img/hero.jpg" alt="All Under Heaven (天下大同) — East Asia campaign map in Total War: ATTILA" width="100%">
</p>

<h1 align="center">All Under Heaven (天下大同)</h1>

<p align="center">
  <b>Eurasia in 395 AD, from Britain to Japan — a free large-scale overhaul mod for <i>Total War: ATTILA</i>.</b><br>
  24 new playable factions · 500+ regions · historical events &amp; AI rise-and-fall through 450 AD
</p>

<p align="center">
  <b>English</b> ·
  <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/chrislitality-svg/all-under-heaven-release/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/chrislitality-svg/all-under-heaven-release?label=download&color=2ea44f"></a>
  <a href="https://github.com/chrislitality-svg/all-under-heaven-release/releases"><img alt="Total Downloads" src="https://img.shields.io/github/downloads/chrislitality-svg/all-under-heaven-release/total?label=downloads&color=blue"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20Apple%20Silicon%20(M1%2B)-333333">
  <img alt="License" src="https://img.shields.io/badge/mod-Free%20%2F%20Non--Commercial-8a2b1d">
  <a href="https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit"><img alt="Toolkit" src="https://img.shields.io/badge/toolkit-open--source%20pipeline-2c5282"></a>
</p>

---

## Overview

Rome, the Sasanids, and the Huns share one campaign map with Jin, Wei, Yan, the Rouran, and Goguryeo: **All Under Heaven (天下大同)** extends the vanilla *Total War: ATTILA* map eastwards from Central Asia across the Western Regions, the steppe, China proper, and Liaodong all the way to Korea and Japan — and south to India and Sri Lanka. Events and the AI's historical rise-and-fall script run from 395 to 450 AD.

- **Completely free**, with no paid content of any kind.
- **macOS (Apple Silicon) Beta**: currently supports the Steam Feral Interactive macOS port on Apple Silicon (M1+); a Windows build is in preparation.
- **Chinese text & voice-over**: all new mod text and narration are currently in Chinese (English translations are welcome).
- **Open-source map pipeline & engineering toolkit**: the map compilers, terrain pipeline, `twkit` CLI, and 11-chapter handbook are published at [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit).

> This is a non-commercial fan work, not affiliated with The Creative Assembly, SEGA, or Feral Interactive. It requires a legitimate copy of *Total War: ATTILA*.

## Quick Download & Install

1. **Download** the latest release package (`AllUnderHeaven-0.1.0.zip`, `1.54 GiB` / `~2.3 GB` unzipped) from [GitHub Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases/latest).
2. *(Optional)* Verify integrity with the `.sha256` file:
   ```bash
   shasum -a 256 -c AllUnderHeaven-0.1.0.zip.sha256
   # Expected: e4b17dd4e673115144de22af6f6eeb1e4d66db9e6934c843306c35985fb0f74c
   ```
3. **Subscribe to Chinese localisation mods on Steam Workshop** before installing (required so Chinese characters do not render as boxes):
   - [`patch_cn` (1694572373)](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) — Chinese translation
   - [`mods_cn_jlfont` (1463330229)](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229) — Chinese font
4. **Unzip & install**: unzip the archive into its own folder and double-click `install.command` (it installs into `~/Library/Application Support/AllUnderHeaven` without touching your Steam game folder or vanilla saves).
5. **Launch & configure**: always launch the game via **`启动天下大同 All Under Heaven`** on your Desktop (or `launch.command`), not directly from Steam. In game options, set **Portrait quality** to **2D**.

Full guides: [INSTALL_en.md](INSTALL_en.md) · [FAQ_en.md](FAQ_en.md) · [RELEASE_NOTES_en.md](RELEASE_NOTES_en.md)

## Features

Everything listed below is implemented and verified in Beta `0.1.0`.

### The world

- **Map extended to Japan & India**: the campaign map is roughly twice as wide as vanilla (`2040` columns vs. `1016`), linking Britain to Japan in one map with East Asia drawn at true scale, and extending south to India and Sri Lanka.
- **500+ regions**: the engine's 255-region limit is broken (up to its hard ceiling of `511`); the eastern seas are split into `10` navigable sea regions so fleets can sail from the Yangtze mouth to Japan.
- **Geography is strategy**: `24` rivers including the Yellow River and the Yangtze cross the map with `172` fords; ridgelines are impassable except at passes and plank roads (Tong, Hangu, Jianmen, Hulao, Juyong…); the Taihang, Qinling, Daba, Wuyi, Nanling, Changbai, and Yan ranges are rendered with ~`1,300` mountain-peak decals.
- **Waters and city sites**: the Yangtze, Yellow River, and Huai are restored as narrow river channels visible even when zoomed far out; Dongting, Pengli, Taihu, and Sheyang appear with their 395 AD shorelines; East Asian city sites are corrected to their true latitude and longitude.
- **New mechanic "Xingsheng" (形胜)**: `15` geographic units — Guanzhong, Ba-Shu, Hanzhong, the Hexi Corridor, and more — each carry a bonus when you hold every region in the unit (units held in full at start must be defended for `10` turns; units completed later need `3` turns); regions containing the `13` key passes have stronger defences.
- **Regional terrain**: `16` ground types distinguish North China loess, Jiangnan paddies, the Sichuan basin, Lingnan rainforest, Liaodong conifer forest, and Japanese woodland, with ~`150,000` biome-placed tree clusters.
- **Vanilla-Europe density**: `79` East Asian provinces, ~`1,300` tiles per region, and a median city spacing of ~`25` tiles; the `21` most crowded territories were merged so the map never feels cramped.
- **Battle mapping**: land battles resolve to terrain matching their map location, fixing the crash where eastern siege battles dropped onto a Mediterranean battlefield.
- **Strategic map, minimap & camera**: the Tab strategic map is to true scale; the corner minimap zooms ~`3×` and follows the camera; the campaign camera zooms out further and in closer, with deepened sea colour.

### Factions

- **30+ new factions (24 new playable factions)**: `8` Central Asian kingdoms, East Asian factions across `5` new sub-cultures (Han administration, Hu–Han, Steppe, Northeast Asian, Western Regions), and `3` playable Indian factions (Gupta, Vakataka, Pallava). The faction-select screen adds **"Central Plains" (中原)** and **"Four Frontiers" (四夷)** tabs.
- **Unique rosters**: `180+` new units for the new factions, with `599` recruitment lines and `64` garrison sets.
- **Signature mechanics** (verified in automated test campaigns): Jin's Beifu; Wei's war spoils; the Canhebei rivalry between Yan and Wei; the Rouran's military code and nomad start (no settlements, three tribes, camp buildings); Qin's protector-governor reform; Liang's guest armies and severed trade routes; Longyou Qin's flex-and-strike; Goguryeo's royal banners and mountain fortresses; Kucha's trade roads; Wusun's two courts; Yan's princely fiefs; Tuyuhun's highland horse markets; Chouchi's dual allegiance and mountain strongholds.
- **New playable faction "Beifu"**: starts in 395 around Jingkou with Wang Gong as leader and Liu Laozhi as his general; Liu Yu arrives later through events.
- **Emergent factions**: Northern Liang, Southern Yan, Western Liang, Western Shu, Xia, Northern Yan, and the Sun En rising appear in their historical years.
- **20 wonders**: `13` existing monuments can be cheaply restored, the White Horse Temple starts in ruins awaiting repair, and `6` (Pingcheng Palace, Maijishan, Xiaoyao Garden, the Gwanggaeto Stele, Bingling Temple, and the Yamato Tomb) unlock in their historical years.

### Content

- **Over a thousand year-dated events** (six review passes, zero validation errors) covering 395–450 AD, including founding moments, deaths of rulers, and existential battles; mission chains and victory conditions rewritten per faction.
- **History-driven AI**: wars, territorial shifts, and destructions fire by year (through 439), with army targets running to 450; opening finances for Qin, Liang, and others are regression-balanced.
- **Full Chinese localisation**: ~`35,000` text lines scanned and fixed (no missing glyphs, no anachronistic wording); the Grand Campaign is renamed **"天下大同"**; sovereign titles, party names, and edicts vary by culture.
- **200+ lines of Chinese voice-over and narration**: opening narrations, opening guidance, and key-event narration, with pronunciation corrections for rare and polyphonic characters.
- **Battle voice responses**: unit responses follow your faction — Central Plains factions answer in Chinese, Dongyi factions (Goguryeo, Baekje, Silla, Gaya) in Korean, Indian factions in Sanskrit (voiced with the Hindi voice set), and other factions keep vanilla voices.
- **Music**: first `3` CC-licensed tracks for eastern factions — the guqin piece *Zuiyu Changwan* on the East Asian campaign map, an East Asian battle track, and a short victory cue; per-track credits in [CREDITS.md](CREDITS.md).
- **Art**: hundreds of images (event illustrations, building icons, unit cards, loading-screen art); major factions' unit cards use a Dunhuang Northern-Dynasties mural style; first round of the warm lacquer, silk, and gold UI re-skin.

## Download, Community & Open-Source Toolkit

| Channel | Contents | Link |
|---|---|---|
| **GitHub Releases** | Mod installer package (`v0.1.0` macOS Beta) | <https://github.com/chrislitality-svg/all-under-heaven-release/releases> |
| **Open-Source Toolkit** | Map pipeline, `twkit` CLI, 11-chapter handbook & templates | <https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit> |
| **Website & Dev Log** | Development log, roadmap, and announcements | <https://www.huyicun.cloud/theword/> |
| **Baidu Tieba** | Chinese community discussion & feedback | <https://tieba.baidu.com/p/11151924358> |

If GitHub downloads are slow, a mirror hosted in China may be added later and announced on the website.

## System requirements

| Item | Requirement |
|---|---|
| **Game** | *Total War: ATTILA* (Feral macOS port) on Steam; adapted to version `1.6.1` (build `480285.103778`) |
| **OS** | macOS on Apple Silicon only (`M1` or later; the map patch targets the `arm64` build — Intel Macs are unsupported) |
| **Display** | `1280×720` or higher |
| **Disk space** | `1.54 GiB` download (`~2.3 GB` unpacked); reserve **`~5 GB` free space** for installation and generated local movie copies |
| **Localisation** | Two third-party Steam Workshop mods: [`patch_cn` (1694572373)](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) and [`mods_cn_jlfont` (1463330229)](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229) |

> After a major base-game update, the mod may require an adapted release before re-enabling.

## Known issues

**Fixed in 0.1.0:**
- The earlier issue where the game quit after ~15–20 minutes (or shrank the viewport / swallowed clicks) is fixed in `0.1.0` and saves remain compatible.

**Active notes & limitations:**
- **macOS Apple Silicon only** for now; no Intel Mac or Windows build yet.
- **Always launch via `启动天下大同 All Under Heaven`** (`launch.command`); launching from Steam loads vanilla instead.
- **Mos & third-party mouse utilities**: tools like Mos (scroll smoothing) can stall mouse input or eat clicks; quit Mos while playing or add the game to its ignore list.
- **Workshop Chinese patches required**: subscribe to `patch_cn` (`1694572373`) and `mods_cn_jlfont` (`1463330229`) before installing, otherwise Chinese renders as boxes.
- **Portrait quality**: set Graphics → **Portrait quality** to **2D**, or generals show vanilla 3D heads.
- **Loading & AI turn times**: first load takes several minutes and late-game AI turns can take 1–2 minutes (optimisation ongoing).
- **Save often**: stability passed 40-turn automated runs across 12 factions, but rare crashes are not fully ruled out; old saves may not carry over across mod updates.
- **Battle voice & naval maps**: unit battle responses are newly added and still being audited; East Asian naval battles currently share a single naval battle map.
- **Mod compatibility**: do not run alongside other campaign-map or large overhaul mods (see [INSTALL_en.md](INSTALL_en.md)).

## Still in development

Under way or queued, with no fixed timetable: deeper Indian faction events and southern content polish, remaining music tracks, more East Asian 3D equipment models, remaining event illustrations, a Windows port, and a Steam Workshop showcase page. Follow progress on the [dev log](https://www.huyicun.cloud/theword/).

## Reporting a problem

Double-click `collect-logs.command` in the mod folder (or inside the installer package). It creates `天下大同-日志-<time>.zip` on your Desktop (containing mod logs, game logs, crash reports, and system info — **no saves, nothing uploaded, and it does not modify your game**).

1. Fill in `05-feedback.txt` inside the zip (minutes played, symptoms, other mods/localisations installed).
2. Attach the zip to a [GitHub Issue](https://github.com/chrislitality-svg/all-under-heaven-release/issues/new/choose) or the [Tieba thread](https://tieba.baidu.com/p/11151924358).
3. For exit / viewport-shrink / unclickable-UI reports, `01-mod/dylib-check.txt` inside the zip is the key diagnostic file.

## Licence & Credits

- **Mod content (text, art, voice-over)**: [CC BY-NC-SA 4.0](LICENSE_CONTENT.md) (<https://creativecommons.org/licenses/by-nc-sa/4.0/>).
- **Mod scripts & tools**: [PolyForm Noncommercial License 1.0.0](LICENSE_POLYFORM_NC.md) (source-available, non-commercial; see [`LICENSE.md`](LICENSE.md)).
- **Open-source map pipeline & `twkit`**: published separately at [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit) with zero CA/Feral files.
- **Third-party music**: retains each track's licence — full attributions in [CREDITS.md](CREDITS.md) must be preserved.
- This mod is completely free. Selling it in any form, paid downloads, and paid bundles are forbidden; non-commercial sharing and modification with attribution are welcome.

Thanks to The Creative Assembly and SEGA for *Total War: ATTILA*, Feral Interactive for the macOS port, all musicians and open-licensing communities, and every player who reports bugs and feedback.

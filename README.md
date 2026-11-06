# All Under Heaven (天下大同)

A large unofficial mod for *Total War: ATTILA* — Eurasia in 395 AD, from Britain to Japan. English name: **All Under Heaven**; Chinese name: 天下大同.

Rome, the Sasanids and the Huns share one campaign map with Jin, Wei, Yan, the Rouran and Goguryeo: the mod extends the vanilla map eastwards from Central Asia across the Western Regions, the steppe, China proper and Liaodong, all the way to Korea and Japan. Events and the AI's rise-and-fall script run through to 450 AD.

- Completely free, with no paid content of any kind.
- Currently supports macOS (the Feral port on Steam); a Windows build is planned but not yet available.
- The mod's text is in Chinese; this release ships the installer only, and source code and build tools will be published (source-available, non-commercial) later — see "Licence" below.

> This is a non-commercial fan work, not affiliated with The Creative Assembly, SEGA or Feral Interactive. It requires a copy of the base game *Total War: ATTILA*.

## Features

Everything listed below is implemented and verified.

### The world

- **Map extended to Japan**: the campaign map is roughly twice as wide as vanilla (2040 columns vs. 1016), linking Britain to Japan in one map, with East Asia drawn at true scale.
- **500+ regions**: the engine's 255-region limit is broken (up to its hard ceiling of 511); the eastern seas are split into 10 navigable sea regions, so a fleet can sail from the Yangtze mouth to Japan.
- **Geography is strategy**: 24 rivers including the Yellow River and the Yangtze cross the map, with 172 fords along them; ridgelines are impassable except at dozens of passes and plank roads (Tong, Hangu, Jianmen, Hulao, Juyong...); the Taihang, Qinling, Daba, Wuyi, Nanling, Changbai and Yan ranges are rendered with roughly 1300 mountain-peak decals.
- **Waters and city sites**: the Yangtze, Yellow River and Huai are restored as narrow river channels, clearly visible even when zoomed far out; Dongting, Pengli, Taihu and Sheyang appear with their 395 AD shorelines; East Asian city sites are corrected to their true latitude and longitude.
- **New mechanic "Xingsheng" (形胜)**: 15 geographic units — Guanzhong, Ba-Shu, Hanzhong, the Hexi Corridor and more — each carry a bonus: hold every region of a unit to claim it (a unit you already hold in full at the start must first be defended for 10 turns; units completed later need 3 turns); the regions containing the 13 passes have stronger defences.
- **Regional terrain**: 16 ground types distinguish the North China loess, Jiangnan paddies, the Sichuan basin, Lingnan rainforest, Liaodong conifer forest and Japanese woodland; roughly 150,000 tree clusters are placed by biome.
- **Vanilla-Europe density**: 79 East Asian provinces, about 1300 tiles per region and a median city spacing of ~25 tiles; the 21 most crowded territories have been merged — no more crowding at a glance.
- **Battle mapping**: land battles resolve to terrain matching their map location, fixing the crash where eastern siege battles dropped onto a Mediterranean battlefield.
- **Strategic map and minimap**: the Tab strategic map is true to scale; the corner minimap can zoom roughly three times and follows the camera.
- **Camera and water**: the campaign camera zooms out further and in closer, and the sea colour has been deepened.

### Factions

- **30+ new factions**: 8 Central Asian kingdoms and 20+ East Asian factions across five new sub-cultures (Han administration, Hu–Han, Steppe, Northeast Asian, Western Regions); the faction-select screen gains "Central Plains" (中原) and "Four Frontiers" (四夷) tabs.
- **Unique rosters**: 180+ new units for the new factions, with 599 recruitment lines and 64 garrison sets.
- **Signature mechanics** (all wired in and verified in automated test campaigns): Jin's Beifu; Wei's war spoils; the Canhebei rivalry between Yan and Wei; the Rouran's military code and nomad start (no settlements, three tribes, camp buildings); Qin's protector-governor reform; Liang's guest armies and severed trade routes; Longyou Qin's flex-and-strike; Goguryeo's royal banners and mountain fortresses; Kucha's trade roads; Wusun's two courts; Yan's princely fiefs; Tuyuhun's highland horse markets; Chouchi's dual allegiance and mountain strongholds.
- **New playable faction "Beifu"**: starts in 395 around Jingkou with Wang Gong as leader and Liu Laozhi as his general; Liu Yu arrives later through events.
- **Emergent factions**: Northern Liang, Southern Yan, Western Liang, Western Shu, Xia, Northern Yan and the Sun En rising appear in their historical years.
- **20 wonders**: 13 existing monuments can be cheaply restored, the White Horse Temple starts in ruins awaiting repair, and 6 (the Pingcheng palace, Maijishan, Xiaoyao Garden, the Gwanggaeto stele, Bingling Temple, the Yamato tomb) unlock for construction in their historical years.

### Content

- **Over a thousand year-dated events** (six review passes, zero validation errors) covering 395–450 AD, including founding moments, deaths of rulers and existential battles; mission chains and victory conditions are rewritten per faction.
- **History-driven AI**: wars, territorial shifts and destructions fire by year (through 439), with army targets running to 450; opening finances for Qin, Liang and others have been regression-balanced.
- **Fully Chinese localisation**: ~35,000 text lines scanned and fixed (no missing glyphs, no anachronistic wording); the vanilla Grand Campaign is renamed "天下大同"; sovereign titles, party names and signature edicts vary by culture.
- **200+ lines of Chinese voice-over and narration**: opening narrations, opening guidance and key-event narration, with pronunciation corrections for rare and polyphonic characters.
- **Battle voice responses**: unit responses in battle follow the faction you play — Central Plains factions answer in Chinese, Dongyi factions (Goguryeo, Baekje, Silla, Gaya) in Korean, Indian factions in Sanskrit (voiced with the Hindi voice set), and all other factions keep the vanilla voices.
- **Music**: the first 3 CC-licensed tracks for the eastern factions — the guqin piece *Zuiyu Changwan* on the East Asian campaign map, an East Asian battle track and a short victory cue; the other chosen tracks arrive in later versions; per-track credits in [CREDITS.md](CREDITS.md).
- **Art**: several hundred images (event illustrations, building icons, unit cards, loading-screen art); the major factions' unit cards use a Dunhuang Northern-Dynasties mural style; the first round of the interface re-skin is in place — a warm lacquer, silk and gold palette, with newly painted panels, bars and main-menu background.

## Download and release channels

| Channel | Contents |
|---|---|
| GitHub Release | Installer download: https://github.com/chrislitality-svg/all-under-heaven-release/releases (source code and build tools will be published (source-available, non-commercial) later) |
| Website | Dev log and news: <https://www.huyicun.cloud/theword/> |
| Baidu Tieba | Discussion and feedback (Chinese): <https://tieba.baidu.com/p/11151924358> |

If downloads from GitHub are slow, a mirror hosted in China may be added later; whether and where will be announced on the website.

## System requirements

| Item | Requirement |
|---|---|
| Game | *Total War: ATTILA* (Feral macOS port) on Steam; adapted to version 1.6.1 (build 480285.103778) |
| OS | macOS on Apple silicon only (the map patch targets the game's arm64 build; Intel Macs cannot run the mod) |
| Display | 1280×720 or higher |
| Disk | See the release package for its actual size |
| Localisation | Two third-party Workshop mods for Chinese display: patch_cn (1694572373, translation) and mods_cn_jlfont (1463330229, font); the installer finds them automatically |

<!-- 发布前由用户决定是否保留：版本检查属于公开版方案，11-04 起暂停 -->
After a game update, the mod's version check disables its extension component rather than risk damage; wait for an adapted mod update before re-enabling.

## Install & uninstall

Step-by-step guide: [INSTALL_en.md](INSTALL_en.md). In short:

1. Download the release package from GitHub Release and unzip it;
2. Double-click the installer script;
3. Always launch the game with the "Launch 天下大同" script (not directly from Steam);
4. Set "Portrait quality" to 2D in the game's graphics options;
5. To display Chinese, first subscribe to the two Workshop localisation mods listed in the table above (see the bundled quick-start note); without them, Chinese in the game shows as boxes.

The mod does not modify any base-game file; the uninstaller removes it completely, leaving the base game and your saves untouched. See [FAQ_en.md](FAQ_en.md) for common questions.

## Known issues

- The older issue where the game quit after about 15–20 minutes of play is fixed in 0.1.0: the startup check now reads the original code bytes, so the follow-on reaction (shrinking view, swallowed clicks, timed exit) no longer triggers. Saves are compatible.
- If buttons still stop responding, check for tools like Mos that rewrite wheel or click events; the cause inside the mod itself is fixed.
- You need to subscribe to the Chinese localisation mods on the Steam Workshop first (patch_cn 1694572373 and mods_cn_jlfont 1463330229); the installer picks them up automatically.
- Unit voice responses in battle are newly added and not yet fully audited; if you hear a mismatch, please report it.
- macOS only for now; no Windows build yet.
- The game must be launched through the "Launch 天下大同" script; launching from Steam does not load the mod.
- Long first load (several minutes to the main menu); late-game AI turns can take one to two minutes — still being optimised.
- Set "Portrait quality" to 2D, otherwise generals and agents show the vanilla 3D head models.
- Stability has passed automated runs of 40 turns for each of 12 factions, but rare crashes are not fully ruled out — save often.
- East Asian naval battles currently use a single naval battle map.
- Old saves may not carry over across mod updates.
- Do not use together with other campaign-map or large overhaul mods (see the install guide).
- If the mouse stops responding for a dozen seconds, check for conflicts between third-party mouse utilities and the system.

## Still in development

Under way or queued, with no timetable: Indian factions and the southern map extension (with the south at true scale) — **the first public beta will ship once that part is done**; the rest of the music; more East Asian equipment models; remaining event illustrations; the Windows port; a Workshop introduction page.

Dev log: <https://www.huyicun.cloud/theword/>

## Licence

- **Scripts and build tools (source code)**: PolyForm Noncommercial License 1.0.0 (source-available, no commercial use; not OSI open source) — full text in [LICENSE_POLYFORM_NC.md](LICENSE_POLYFORM_NC.md).
- This mod is completely free. Selling it in any form, paid downloads and paid bundles are forbidden; you may share and modify it freely (with attribution, non-commercial use only).
- **The mod's own text, art and voice-over**: Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) — see [LICENSE_CONTENT.md](LICENSE_CONTENT.md); licence terms: <https://creativecommons.org/licenses/by-nc-sa/4.0/>.
- **Third-party music**: each track keeps its own licence, with per-track credits in [CREDITS.md](CREDITS.md); those credits must be kept as-is.
- Once open-sourced, the repository will contain no original CA/Feral files and no copied vanilla content; derived files are rebuilt by scripts from each player's own copy of the game.

## Acknowledgements

Thanks to The Creative Assembly and SEGA for the original game, to Feral Interactive for the macOS port, to all the musicians and open-licensing communities, and to every player who offered feedback. Full credits: [CREDITS.md](CREDITS.md).

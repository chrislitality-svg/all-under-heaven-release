# 1.0.5E B12

Released publicly on Steam Workshop on 16 December.

[Home](README.md) · [Install guide](INSTALL_en.md) · [FAQ](FAQ_en.md) · [简体中文](RELEASE_NOTES_zh.md)

## How to play

1. Subscribe to [天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806) on Steam Workshop. Wait for Steam to finish downloading about 14 GB.
2. Start *Total War: ATTILA* from Steam.
3. In the official launcher’s mod list, tick **天下大同** (All Under Heaven) and press **Play**. Untick it to play vanilla ATTILA.

For your first run, enable only 天下大同. You don’t need to download a launcher patch, run a batch file or copy anything into the game folder.

**Used the old .bat launcher patch?** Quit after your first game with B12 enabled. Click **是 (Yes)** in the 天下大同 cleanup dialog. It runs your saved uninstaller. If unavailable, it removes only this mod’s old `winmm.dll` and its old packs in `data\`.

Alternatively, run the old patch’s `卸载还原.bat` before your first B12 launch. GitHub’s old launcher releases are historical. The old patch and desktop shortcut are retired.

Quit ATTILA completely and restart before starting another campaign or loading a save from a different campaign. Starting again from the main menu can cause a crash or black screen. We’re working on this engine issue.

## What's new

- Unit models: new models for Northern Wei, Eastern Jin and Later Liang, with armour and colours redone per state.
- Settlements: new city models across the Central Plains and Jiangnan.
- Wall rings: fixed the campaign-map wall rings of 84 eastern cities (armies used to walk inside them).
- Tibet map: on the Tab strategic map, the Tibetan plateau borders now match the campaign map. The two updated place names are Yangtong and Maoniu Frontier.
- Port sieges: coastal port cities (e.g. Donglai) now use port siege maps, so fleets can join the battle.
- Faction select: emblems no longer jump from one row to two.
- Custom battle: land and naval battles list only factions with a general. The list no longer jumps. Chapter text points to the I–IV tabs for bonus objectives.
- Interface: 15 kinds of buttons and tabs are back to the vanilla look, so disabled buttons are easier to tell apart.
- AI: eastern states research tier-3 units and build tier-3 buildings earlier, and spend money to recruit tier-3 elite troops.
- Faster end turn: smarter AI for nomad factions looking for land. AI turns are clearly shorter (Eastern Jin test: about 54 s down to 40 s).

## Eight settlement-change mechanics restored

When a settlement is captured, razed, gifted or lost to rebels, these now update: refugee public order, Song northern-expedition targets, imperium and army cap, Northern Wei's Chang'an and capital-region bonus, Eastern Jin taking Chang'an (the Guanzhong event), the Battle of Canhebei, lost capital and temporary court, and the Rouran revival.
Old saves keep working. Timers start from the first settlement change after loading.

## Credits

With reference to several mods by Earl. Some unit model parts are used with permission from Han Expedition to the West (by 今夜的熊猫, unit models by 北极牧羊). Building models by YK. Chinese glyphs from the Jianjia font.

---

> B12 supersedes the older launcher-patch installation steps. Follow the [B12 installation guide](INSTALL_en.md).

# All Under Heaven (天下大同) 0.1.0 (Mac) — First Public Beta Release Notes

> [中文发布说明](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/RELEASE_NOTES_zh.md) · [Install Guide](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/INSTALL_en.md) · [FAQ](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/FAQ_en.md) · [Open-Source Toolkit](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit)

## Download & Verification

- **Package**: `AllUnderHeaven-0.1.0.zip` (`1.54 GiB`, `~2.3 GB` unpacked)
- **SHA-256**: `e4b17dd4e673115144de22af6f6eeb1e4d66db9e6934c843306c35985fb0f74c`
- **Verify in Terminal**:
  ```bash
  shasum -a 256 -c AllUnderHeaven-0.1.0.zip.sha256
  ```

## What this is

All Under Heaven (天下大同, Tiānxià Dàtóng) is a free overhaul mod for *Total War: ATTILA*: the entire Eurasian landmass in 395 AD. Alongside Rome, Persia, and the Huns, Jin, Wei, Yan, Qin, Liang, the Rouran, Goguryeo, Tuyuhun, Chouchi, and the states of Central Asia and India now share one map, in a campaign running from 395 to 450 AD. Mountains are real barriers; passes and fords are the real ways through.

This is the first public beta (`0.1.0`): the core content is playable, balance and details are still being tuned, and feedback is welcome. All new text and voice-over are in Chinese.

## Highlights

- **One map for the Old World**: from Britain to Japan, extended south to India and Sri Lanka; over 500 regions in total (up to the engine's 511 ceiling), with East Asia redrawn to true scale.
- **24 playable new factions** (from 30+ added factions overall): Jin, Wei, Yan, Qin, Liang, Rouran, Goguryeo, the Beifu (Northern Army), Kucha, Wusun, Tuyuhun, Chouchi, eight Central Asian states, and three Indian kingdoms (Gupta, Vakataka, Pallava), each with its own roster, building names, edicts, and difficulty.
- **Geography decides strategy**: the Taihang and Qinling ranges and the Hexi Corridor are true barriers, and armies cross only at passes (Tong, Hangu, Jianmen, Hulao, Juyong…); the great rivers such as the Yangtze and the Yellow River follow their historical courses, with fords along them.
- **Every faction plays differently**: the Rouran start as a nomadic horde, the Beifu has a full two-branch story arc (loyalty vs. rebellion), Goguryeo holds its royal banner and mountain fortresses, Kucha lives off the trade routes — more than ten faction-specific systems.
- **History as the foundation**: 395-AD ownership, contemporary state names, emergent factions, and AI behavior follow the record year by year; all text is written in a restrained classical register, with Chinese narration.
- **Completely free**: this release ships the macOS installer package; the map pipeline and engineering toolkit are open-sourced at [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit); no base-game files are modified, and uninstalling removes the mod cleanly.

## Content

### World and map

- The landmass from Britain to Japan, joined by India and Sri Lanka; eastern seas split into 10 navigable sea regions — a fleet can sail from the Yangtze mouth to Japan.
- East Asia rebuilt to true scale and organized by Jin-dynasty commanderies; Guanzhong, Jiangnan, the Hexi Corridor, Liaodong, Korea, and Japan each have their own terrain and settlement pattern.
- 24 rivers including the Yellow River and the Yangtze (with 172 fords), and the major mountain ranges, rendered with the original game's decals; ridgelines cannot be crossed at will — armies move through passes (Tong, Hangu, Jianmen, Hulao, Juyong…) and fords.
- 16 terrain types — North China wheatfields, Jiangnan paddies and hills, the Sichuan basin, Lingnan rainforest, Liaodong conifer forest, Japanese woodland — with ~150,000 tree clusters and ~1,300 mountain-peak decals.
- Central Asia blends into the original map with no holes, cliffs, or straight seams.
- Land battles in East Asia are fought on terrain matching the campaign-map location.
- The camera zooms out further and in closer, the water is a deeper teal, and distant models switch to simplified versions earlier.
- The minimap is enlarged ~3× and labeled with province names; the Tab strategy map is to true scale.

### Factions and gameplay

- 24 playable new factions each with a dedicated roster (180+ units in total, 599 recruitment lines, 64 garrison sets) and their own building names and descriptions; five cultural styles with 3 exclusive edicts each, 15 in all.
- The Rouran start as a nomadic horde: three tribal hosts camped on the steppe, recruiting from camp buildings and living off raiding and extortion.
- The Beifu story arc has two full branches — loyalty up to the abdication, or rebellion up to the court's concession — with all 32 events verified in full campaigns.
- More than ten faction-specific systems: Canhe Slope (Yan–Wei), war-booty sharing (Wei), military law (Rouran), grain supply lines, garrison-to-commandery reform (Qin), flex and endure (Longyou Qin), trade routes (Kucha), two courts (Wusun), princely fiefs (Yan), royal banner and mountain strongholds (Goguryeo), market trust (Tuyuhun), dual vassalage (Chouchi)…
- 20 historical wonders: 13 standing monuments can be cheaply restored at the start, the White Horse Temple awaits repair, and 6 unlock by year.
- Emergent factions appear in their historical years: Northern Liang, Southern Yan, Western Liang, Western Shu, Xia, Northern Yan, Sun En.
- The AI declares war, transfers territory, and conquers by the historical year, up to 450 AD; over a thousand year-dated events and dilemmas.
- Four East Asian faiths — Buddhism, Confucian ritual, the Way of the Celestial Masters, and shamanic worship; the steppe's Tengri shows as "worship of Heaven".

### Units, models and art

- Unit cards in the style of Northern Dynasties Dunhuang murals (first batch: 48 cards for the six principal factions — Jin, Wei, Yan, Qin, Rouran, Goguryeo); 174 new unit cards in total.
- East Asian town look: grey tile roofs and rammed-earth walls.
- East Asian art for the loading screens, main menu, and faction-select pages, with terrain-based faction-select maps.
- The first batch of custom equipment models (an East Asian helmet with neck guard and plume, and full barding) is on Northern Wei units and has passed battle testing; the spearhead (*shuo*), ring-hilted *dao*, and *liangdang* armor are in progress.

### Voice and music

- Over 200 lines of Chinese narration and voice-over: opening narrations in period prose (interruptible at any time), 6 opening tips per faction, and 60 narration lines for key events.
- Chinese pronunciation corrected against the sources (*kèhán*, *chányú*, *Cānhé*, *Tūfà*…).
- Battle unit responses follow your faction (Chinese for Central Plains, Korean for Dongyi, Sanskrit via the Hindi set for Indian factions, vanilla voices for others).
- New music for the eastern factions (first 3 CC-licensed tracks): the guqin piece *Zuiyu Changwan* on the East Asian campaign map, an East Asian battle track, and a short victory cue; per-track credits in [CREDITS.md](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/CREDITS.md).

### Text and history

- All in-game text rewritten in a consistent semi-classical register: faction descriptions, building explanations, diplomacy lines, and event pop-ups, with ~35,000 text lines scanned and verified.
- States are called by their own contemporary names — Jin, Wei — while same-named smaller states go by their bases: Longyou Qin, Huangzhong Liang, Zhangye Liang, Dunhuang Liang, Guanggu Yan, Longcheng Yan.
- Farmland renamed by region: Jiangnan seedling beds, northern millet fields, steppe millet, sesame fields, chestnut-and-date groves, vineyards.
- Over 170 anachronistic place names removed (Yili → Yilie River, "Seoul" → Wira Castle, Jinshan → Jinwei Mountain…).

### Stability

- Twelve factions each passed a 40-turn automated long campaign; the Later Liang family-data crash, the faction-select freeze, and the Central Asia seam holes are fixed.
- Saving and loading work normally.

## System requirements

- A Mac with **Apple silicon (`M1` or later)**. Intel Macs are not supported.
- The Steam version of *Total War: ATTILA* (Feral Interactive's macOS port), adapted to `1.6.1` (build `480285.103778`).
- Reserve about **5 GB** of free disk space (`1.54 GiB` download, `~2.3 GB` unpacked, plus a local movie copy generated during installation from your own game files).
- **Subscribe to the Chinese localisation mods on Steam Workshop first**: [`patch_cn` (1694572373)](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) and [`mods_cn_jlfont` (1463330229)](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229); the installer picks them up automatically. Without them, Chinese text renders as boxes.
- A Windows build is in preparation and will be announced separately.

## Install, launch and uninstall

- **Install**: unzip and double-click `install.command`, then follow the prompts — the mod installs into its own folder (`~/Library/Application Support/AllUnderHeaven`), never writes into your Steam game directory, and leaves your existing settings and saves untouched.
- **Launch**: start the game with **`启动天下大同 All Under Heaven`** on your Desktop (or `launch.command`) each time; it checks Steam and loads the mod automatically. Do not launch directly from Steam.
- **Uninstall**: double-click `uninstall.command` and confirm; the mod and its data are removed, and the base game and vanilla saves are unaffected.

## Tips

- Set **Options → Graphics → "Portrait quality"** to **2D** to see the mod's leader portraits (3D mode shows the original head models).
- The game autosaves every turn by default; keep it on.

## Known issues

- **Fixed in 0.1.0**: the earlier issue where the game quit after ~15–20 minutes of play (or shrank the viewport / swallowed clicks) is fixed in `0.1.0`. Saves are compatible.
- **Mos & mouse utilities**: with Mos (a macOS scroll-smoothing tool) running, the mouse may stop responding for a dozen seconds or swallow clicks. Quit Mos while playing, or add the game to its ignore list. If UI buttons briefly stop responding, waiting or pressing `Esc` usually restores them.
- **Battle voice responses**: newly added and not yet fully audited; if you hear a mismatch, please report it.
- **Load & turn times**: first load into a campaign takes several minutes and late-campaign AI turns take 1–2 minutes; performance work continues.
- **Naval maps & save compatibility**: East Asian naval battles currently use a single naval battle map; old saves may not carry over across mod updates; do not combine with other campaign-map or overhaul mods.

## Feedback & Log Collection

For crashes or bugs, double-click `collect-logs.command` in the mod folder (or installer root), fill in `05-feedback.txt` inside the generated `天下大同-日志-<time>.zip`, and attach it at:
- [GitHub Issues](https://github.com/chrislitality-svg/all-under-heaven-release/issues/new/choose)
- [Baidu Tieba thread](https://tieba.baidu.com/p/11151924358)
- Development log: <https://www.huyicun.cloud/theword/>

## Credits and license

- **Credits**: thanks to Creative Assembly and Feral Interactive for the original game and its Mac port, to the Total War modding community for public format documentation, to all musicians, and to every player who reports issues. Full credits: [CREDITS.md](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/CREDITS.md).
- **License**: this mod is completely free; selling, paid downloads, and paid bundles are forbidden; non-commercial sharing and modification with attribution are welcome. Our text, art, and voice-over are licensed under [CC BY-NC-SA 4.0](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/LICENSE_CONTENT.md); mod scripts and tools follow [PolyForm Noncommercial License 1.0.0](https://github.com/chrislitality-svg/all-under-heaven-release/blob/main/LICENSE_POLYFORM_NC.md); the open-source map pipeline and `twkit` toolkit live at [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit); third-party music retains its own licences.

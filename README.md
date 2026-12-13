# All Under Heaven · 天下大同

**1.0.5E · Steam Workshop edition** · English / [简体中文](README_zh.md)

All Under Heaven extends the *Total War: ATTILA* campaign map from Rome to Japan, bringing Eastern Jin and the Rouran into the struggle for power in AD 395.

![Windows](https://img.shields.io/badge/platform-Windows-0969da)
[![Free, non-commercial](https://img.shields.io/badge/mod-Free%20%2F%20Non--Commercial-276749)](CREDITS.md)
[![Open-source patch](https://img.shields.io/badge/patch-open--source-6046a8)](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy)

![East Asia on the All Under Heaven campaign map](img/hero.jpg)

> [!TIP]
> **Bug reports & suggestions:** please use our [feedback form (Feishu)](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof). Attach the log ZIP from `收集日志.bat` (Collect Logs) and a screenshot. You can also open a GitHub Issue.

## How to play (3 steps)

> [!IMPORTANT]
> **The Workshop item is still hidden.** Both downloads will be available when the Workshop edition launches. The mod adds Chinese text. There is no full English translation yet.
>
> 1. **Subscribe** to [天下大同｜世界地图扩展 on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806). Wait for Steam to finish downloading the mod.
> 2. **Get the launcher.** Open [GitHub Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases). Under **Assets**, download `AUH_1.0.5E_launcher_patch_v3.1.zip`. Right-click it and choose **Extract All**. Pick any folder you can keep.
> 3. **Double-click `开始游戏.bat` (Start Game) once** in the extracted folder. It finds the packs in `<Steam library>\steamapps\workshop\content\325610\3854234806\`, checks their SHA-256 hashes, installs `winmm.dll` in the game folder, enables the mod and launches ATTILA. **Use the desktop shortcut next time.**

[Installation and removal](INSTALL_en.md) · [FAQ and crash reports](FAQ_en.md) · [Project website](https://www.huyicun.cloud/theword/)

**Requirements** · You need the 32-bit Steam version of *Total War: ATTILA* on Windows. It also runs on 64-bit Windows. Mac is a development platform only. Disable other mods for your first run. If you use Mat’s `xinput1_3.dll` or already have a `winmm.dll`, [check for conflicts](INSTALL_en.md#before-you-install) before installing.

## What to try in 1.0.5E

Start a new campaign and keep your old saves. Compatibility with earlier campaigns is unconfirmed.

- **Lead the Rouran.** You start with three armies and no settlements. Put your leader’s army in encampment stance to recruit. Save often, as with any beta.
- **Watch the northern frontier.** In a single-player campaign as another faction, look for the report `漠北风起` from turn 29. The Rouran begin declaring war on their neighbours.
- **Choose where to fight.** In historical battles such as Canhe Slope, reinforcements gather near their own side’s towns. You can advance, hold your ground or withdraw.
- **Expand your cities.** Try opening a fourth building slot in Chengdu or a fifth in Jiankang. Both cost five growth points in a fresh campaign.
- **Check upkeep before recruiting.** Eastern land units now have seven cost tiers. Cataphracts have their own tier.

The new westward and eastward campaigns for the Huns are **paused** while we work on stability. You can still play the original Huns.

## Why does the map need a patch?

The wider map exceeds the engine’s limits for route planning and battle terrain. Steam Workshop distributes the game content but cannot host the required `.dll` and `.bat` files. That is why you need both downloads.

The launcher installs files. The DLL changes the running engine **in memory only**. It leaves the game executable untouched, does not interfere with DRM and has no network, keyboard or mouse hooks. You can [read the source and build it yourself](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy).

[Verify the extracted DLL](INSTALL_en.md#verify-the-dll) against this reproducible SHA-256 for **`winmm.dll`** in 1.0.5E. The ZIP has a different hash.

```text
249bc0d999cf35c2cce1b85406c9a34cddd586760906f55b0ffbd4c2bf70f64d
```

## Quick fixes

| What you see | What to do |
| --- | --- |
| ATTILA closes as a campaign loads | Check for `winmm.dll` next to `Attila.exe`. A missing or inactive patch can cause this. Check the latest entry in `%LOCALAPPDATA%\xiyu\patch.log`. |
| Chinese characters appear as squares | Disable other font mods. Wait for Steam to finish and run `开始游戏.bat` again to check the font files. |
| You want to start or load a campaign after a custom battle | Quit ATTILA completely and use the desktop shortcut to restart first. Returning to the main menu can cause a crash. |
| The game hangs or crashes | Before restarting, run `收集日志.bat` (Collect Logs). It saves a ZIP on the desktop. [How to report a problem](FAQ_en.md#how-do-i-collect-logs) |

## Return to the base game

Quit ATTILA and its launcher. Run `卸载还原.bat` (Uninstall and Restore), then unsubscribe on Steam. Removing this mod’s `winmm.dll` from the game folder restores the original engine on the next launch. [Remove the installed packs too](INSTALL_en.md#uninstall) before starting a vanilla campaign.

## Credits

Thanks to **今夜的熊猫** for permission to use models and for helping identify their creators, and to **蒹葭汉化** for Chinese glyphs. Font credits include Jianjia (蒹葭), LXGW WenKai (霞鹜文楷) and Source Han Serif (思源宋体). Thanks also to the authors of `patch_cn` and `mods_cn_jlfont` for their work on earlier versions.

See [CREDITS.md](CREDITS.md) for individual licences, source links and contributors. This free, non-commercial fan project is independent of Creative Assembly, SEGA and Feral Interactive.

<details>
<summary>Music credits and licences</summary>

The project credits include the following tracks. The victory cue from “Imperial China Cinematic” by Shane Ivers is an edited excerpt (157–185 seconds), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

```text
"Silk Road" by Geoff Harvey - Purple Planet Music (purple-planet.com), licensed under CC BY 4.0
Desert City Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Ibn Al-Noor Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Tabuk Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
"duduk-improvisation2" by SERGO.TEL, CC BY 3.0, via Wikimedia Commons (originally Jamendo)
Liu Shui (guqin) performed by Charlie Huang, via Wikimedia Commons, CC BY 2.5 https://creativecommons.org/licenses/by/2.5/
Pingsha Luoyan (guqin) performed by Charlie Huang, via Wikimedia Commons, CC BY 2.5 https://creativecommons.org/licenses/by/2.5/
Shenren Chang (guqin) performed by Charlie Huang, via Wikimedia Commons, CC BY-SA 2.5 https://creativecommons.org/licenses/by-sa/2.5/
Zuiyu Changwan (guqin) performed by Charlie Huang, via Wikimedia Commons, CC BY-SA 3.0 https://creativecommons.org/licenses/by-sa/3.0/
Yangguan Sandie (guqin) performed by Charlie Huang, via Wikimedia Commons, CC BY-SA 3.0 https://creativecommons.org/licenses/by-sa/3.0/
"국악연주곡_구아리랑" by 한국저작권위원회 (Korea Copyright Commission), 공유마당 gongu.copyright.or.kr, CC BY 4.0
Ishikari Lore Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Mountain Emperor Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Asian Drums Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Five Armies Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Curse of the Scarab Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
'Legionnaire (Original)' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au
Music: Imperial China Cinematic by Shane Ivers - https://www.silvermansound.com
Death of Kings Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Lost Time Kevin MacLeod (incompetech.com) / Licensed under Creative Commons: By Attribution 4.0 / https://creativecommons.org/licenses/by/4.0/
Music: All The Tea In China by Shane Ivers - https://www.silvermansound.com
'Path Through The Mountains' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au
```

</details>

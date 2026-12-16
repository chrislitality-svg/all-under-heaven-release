# All Under Heaven · 天下大同

**1.0.5E B12 · Steam Workshop edition** · English / [简体中文](README_zh.md)

All Under Heaven extends the *Total War: ATTILA* campaign map from Rome to Japan, bringing Eastern Jin and the Rouran into the struggle for power in AD 395.

![Windows](https://img.shields.io/badge/platform-Windows-0969da)
[![Free, non-commercial](https://img.shields.io/badge/mod-Free%20%2F%20Non--Commercial-276749)](CREDITS.md)
[![Open-source patch](https://img.shields.io/badge/patch-open--source-6046a8)](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick)

![East Asia on the All Under Heaven campaign map](img/hero.jpg)

> [!TIP]
> Use the [Feishu feedback form](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof). Attach a screenshot and `%LOCALAPPDATA%\xiyu\patch.log`. Press **Win + R**, paste `%LOCALAPPDATA%\xiyu` and press **Enter**.

## How to play (3 steps)

1. Subscribe to [天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806) on Steam Workshop. Wait for Steam to finish downloading about 14 GB.
2. Start *Total War: ATTILA* from Steam.
3. In the official launcher’s mod list, tick **天下大同** (All Under Heaven) and press **Play**. Untick it to play vanilla ATTILA.

For your first run, enable only 天下大同. You don’t need to download a launcher patch, run a batch file or copy anything into the game folder.

Look for **AUH 1.0.5E B12** on the main menu. Hover over it to see the game build.

[Installation and removal](INSTALL_en.md) · [FAQ](FAQ_en.md) · [Release notes](RELEASE_NOTES_en.md) · [Project website](https://www.huyicun.cloud/theword/)

Use the 32-bit Steam version of *Total War: ATTILA* on Windows. It also runs on 64-bit Windows. Mac is for development only. The new text is in Chinese. A full English translation is still unavailable.

**Used the old .bat launcher patch?** Quit after your first game with B12 enabled. Click **是 (Yes)** in the 天下大同 cleanup dialog. It runs your saved uninstaller. If unavailable, it removes only this mod’s old `winmm.dll` and its old packs in `data\`.

Alternatively, run the old patch’s `卸载还原.bat` before your first B12 launch. GitHub’s old launcher releases are historical. The old patch and desktop shortcut are retired.

## What to try in 1.0.5E B12

- Bring a fleet to a port siege at Donglai.
- Compare the new armour and colours of Northern Wei, Eastern Jin and Later Liang. Visit the new cities in the Central Plains and Jiangnan. Wall rings were corrected for 84 eastern cities.
- Press Tab to check the Tibetan plateau borders and find Yangtong and Maoniu Frontier.
- Play Eastern Jin and watch when eastern rivals recruit tier-3 elites. In an Eastern Jin test, AI turns fell from about 54 seconds to 40 seconds.

Old saves still work. Timers for the eight restored mechanics start with the first settlement change after loading.

## Why does the map need a DLL?

Steam downloads the packs and `auh_tick.dll` together. The DLL sits at the root of the Workshop item. When you tick 天下大同, the mod’s own main-menu Lua script loads it from this location. Untick the mod and the DLL never loads.

`<Steam library>\steamapps\workshop\content\325610\3854234806\auh_tick.dll`

The same patch as before adjusts engine limits for route planning, battle maps and region counts in memory only. It changes no game files, leaves DRM alone and has no network, keyboard or mouse hooks. [Read the source](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick) · [Verify the DLL](INSTALL_en.md#verify-the-dll)

Reproducible SHA-256 for B12’s `auh_tick.dll`

```text
9c9f303fcbe8bc974505623305909e1c9b7e8a165bca064ac3d8b3930ad4407f
```

## Quick fixes

| What you see | What to do |
| --- | --- |
| 天下大同 is missing from the launcher | Wait for the download to finish. Press **Refresh** or reopen the launcher from your Steam library. |
| Crash or black screen when switching campaigns | Quit ATTILA completely and restart before starting another campaign or loading a save from a different campaign. Starting again from the main menu can cause a crash or black screen. We’re working on this engine issue. |
| Eastern portraits are missing | Set **Options → Graphics → Advanced → Porthole Quality** to **2D**. |
| Chinese characters appear as squares | Disable other font and translation mods. Let Steam finish downloading and restart. |
| The intro looks familiar | The intro and cutscenes use the original films. |

## Return to the base game

Quit the game. Untick 天下大同 in the official launcher and press **Play**. To remove the download, unsubscribe on Steam Workshop.

## Credits

Thanks to **今夜的熊猫** for permission to use models and for helping identify their creators, and to **蒹葭汉化** for Chinese glyphs. Font credits include Jianjia (蒹葭), LXGW WenKai (霞鹜文楷) and Source Han Serif (思源宋体). Thanks also to the authors of `patch_cn` and `mods_cn_jlfont` for their work on earlier versions. With reference to several mods by Earl.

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

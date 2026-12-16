# All Under Heaven 1.0.5E B12 FAQ

[Home](README.md) · [Install guide](INSTALL_en.md) · [Release notes](RELEASE_NOTES_en.md) · [简体中文](FAQ_zh.md)

## Which version do I need?

Use the 32-bit Steam version of *Total War: ATTILA* on Windows. It also runs on 64-bit Windows. Mac is for development only. The new text is in Chinese. A full English translation is still unavailable.

## How do I play?

1. Subscribe to [天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806) on Steam Workshop. Wait for Steam to finish downloading about 14 GB.
2. Start *Total War: ATTILA* from Steam.
3. In the official launcher’s mod list, tick **天下大同** (All Under Heaven) and press **Play**. Untick it to play vanilla ATTILA.

For your first run, enable only 天下大同. You don’t need to download a launcher patch, run a batch file or copy anything into the game folder.

Look for **AUH 1.0.5E B12** on the main menu. Hover over it to see the game build.

### What if I used the old launcher?

**Used the old .bat launcher patch?** Quit after your first game with B12 enabled. Click **是 (Yes)** in the 天下大同 cleanup dialog. It runs your saved uninstaller. If unavailable, it removes only this mod’s old `winmm.dll` and its old packs in `data\`.

Alternatively, run the old patch’s `卸载还原.bat` before your first B12 launch. GitHub’s old launcher releases are historical. The old patch and desktop shortcut are retired.

### Why is there a DLL?

Steam downloads the packs and `auh_tick.dll` together. The DLL sits at the root of the Workshop item. When you tick 天下大同, the mod’s own main-menu Lua script loads it from this location. Untick the mod and the DLL never loads.

`<Steam library>\steamapps\workshop\content\325610\3854234806\auh_tick.dll`

The same patch as before adjusts engine limits for route planning, battle maps and region counts in memory only. It changes no game files, leaves DRM alone and has no network, keyboard or mouse hooks. [Read the source](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick) · [Verify the DLL](INSTALL_en.md#verify-the-dll)

## What if something looks wrong?

| What you see | What to do |
| --- | --- |
| 天下大同 is missing from the launcher | Wait for the download to finish. Press **Refresh** or reopen the launcher from your Steam library. |
| Crash or black screen when switching campaigns | Quit ATTILA completely and restart before starting another campaign or loading a save from a different campaign. Starting again from the main menu can cause a crash or black screen. We’re working on this engine issue. |
| Eastern portraits are missing | Set **Options → Graphics → Advanced → Porthole Quality** to **2D**. |
| Chinese characters appear as squares | Disable other font and translation mods. Let Steam finish downloading and restart. |
| The intro looks familiar | The intro and cutscenes use the original films. |

### Can I keep my saves?

Old saves still work. Timers for the eight restored mechanics start with the first settlement change after loading.

## How do I get the original game back?

Quit the game. Untick 天下大同 in the official launcher and press **Play**. To remove the download, unsubscribe on Steam Workshop.

## How do I collect logs?

Use the [Feishu feedback form](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof). Attach a screenshot and `%LOCALAPPDATA%\xiyu\patch.log`. Press **Win + R**, paste `%LOCALAPPDATA%\xiyu` and press **Enter**.

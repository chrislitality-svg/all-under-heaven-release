# All Under Heaven 1.0.5E FAQ

[How to play](README.md) · [Windows installation](INSTALL_en.md) · [简体中文安装与排错](INSTALL_zh.md) · [Collect logs](#how-do-i-collect-logs)

## Why can’t I open the Workshop page?

[天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806) is still hidden. It will be available when the Workshop edition launches. If the page is private or [Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases) has no `AUH_1.0.5E_launcher_patch_v3.1.zip` yet, wait for launch. An older download will not work with these instructions.

## Which version do I need?

The mod is free for non-commercial use. You need your own Steam copy of *Total War: ATTILA* on Windows. The game runs as a 32-bit application, including on 64-bit Windows. Mac is used for development only. The mod adds Chinese text. A full English translation is unavailable.

## Why are there two downloads?

Steam handles the map and other mod content. The map is wider than the game engine supports. It needs a Windows patch for pathfinding and battle terrain. Workshop cannot distribute the `.dll` and `.bat` files, so they come in a separate launcher ZIP.

| File in the extracted ZIP | What it does |
| --- | --- |
| `开始游戏.bat` (Start Game) | Checks the Workshop files, installs the patch, enables the mod and launches the game. Use the desktop shortcut after this first run. |
| `收集日志.bat` (Collect Logs) | Creates a ZIP on the desktop for troubleshooting. |
| `卸载还原.bat` (Uninstall and Restore) | Restores the base game. Run it before unsubscribing. |

## Does the patch rewrite the game?

The launcher installs files in the game folder. The DLL checks the engine version and changes the running game in memory only. If those checks fail, it skips the patch and writes a log. The DLL leaves DRM alone and has no network or input hooks. You can [inspect the source](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy) and [verify the 1.0.5E DLL](INSTALL_en.md#verify-the-dll).

## Why can’t the launcher find my packs?

1. Open **Downloads** in Steam. Wait for the Workshop download to finish.
2. Check the library that contains the download for `<Steam library>\steamapps\workshop\content\325610\3854234806\`. If you use several drives, check each Steam library.
3. Leave the packs in place. Run `开始游戏.bat` from the extracted launcher folder. If the file check fails again, confirm both versions match and save the exact message.

## Why does the game close when I start a campaign?

A missing or inactive map patch can cause a crash during loading. [Collect the logs](#how-do-i-collect-logs) before restarting.

1. In Steam, right-click ATTILA and choose **Manage → Browse local files**. Look for `winmm.dll` next to `Attila.exe`.
2. Press **Win + R**, paste `%LOCALAPPDATA%\xiyu\patch.log` and press **Enter**. Check the entry for the session that crashed.
3. Use the matching row below.

| Latest run | Next step |
| --- | --- |
| No new log or no DLL | Check for conflicting DLLs, then run `开始游戏.bat` from the extracted folder again. |
| `nothing written` or `do not match` | The patch refused to apply. Check the game version, [verify the DLL](INSTALL_en.md#verify-the-dll) and check for other DLL mods. |
| `all sites matched, patched` | The patch loaded. Quit completely, disable other mods and try a fresh campaign. If it still crashes, include the log in your report. |

## I use Mat’s mod or already have a DLL. Can I keep it?

Mat’s `xinput1_3.dll` or an existing `winmm.dll` may conflict. Identify which mod installed it and follow that mod’s removal instructions. Avoid overwriting an unknown DLL. Leave Windows system files alone.

## Why do Chinese characters look like squares?

The game may be missing the right font or loading another mod’s font first. Disable other font and translation mods, let Steam finish downloading, then rerun `开始游戏.bat` to check the files. If only a few characters are missing, take a screenshot of the whole panel.

## Can I continue a save or switch from a custom battle?

Keep your old saves and start a fresh 1.0.5E campaign. Compatibility with earlier versions is unconfirmed. After a custom battle, exit ATTILA completely and restart with the desktop shortcut before starting or loading a campaign. Going straight back through the main menu can cause a crash.

## How do I collect logs?

If the game freezes, leave it open. If it crashes, leave it closed. Double-click **`收集日志.bat` (Collect Logs)** in the extracted folder before the next launch.

Find the new ZIP on your desktop. Review the contents and share it privately with the testing team. Add a screenshot, your version, faction, turn, local time and the last action you took. If the collector fails, keep `%LOCALAPPDATA%\xiyu\patch.log` if it exists and a screenshot of the error.

## How do I get the original game back?

Exit the game and launcher. Run `卸载还原.bat` (Uninstall and Restore), then unsubscribe. Deleting the mod’s `winmm.dll` restores the original engine at the next launch, but installed packs can remain. Follow the [full removal steps](INSTALL_en.md#uninstall) before starting a vanilla campaign.

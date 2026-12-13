# Install All Under Heaven 1.0.5E on Windows

[Player guide](README.md) · [简体中文](INSTALL_zh.md) · [FAQ](FAQ_en.md) · [Uninstall](#uninstall)

**The Steam Workshop item is hidden until launch.** You need both the Workshop download and the matching launcher ZIP. If either is missing, wait for the Workshop edition to launch.

## Before you install

- Use the **32-bit Steam version of Total War: ATTILA on Windows**. A 64-bit Windows PC can run the 32-bit game. Mac is for development only.
- Start the base game once through Steam. When the main menu opens, quit the game and its launcher. Leave Steam running.
- Keep your saves. If you have an older All Under Heaven installation, restore the base game with that version’s uninstaller first. Disable other mods for the first run.
- In Steam, right-click **Total War: ATTILA → Manage → Browse local files**. The folder containing `Attila.exe` is the game folder. Check for Mat’s `xinput1_3.dll` and any existing `winmm.dll`. They may conflict with the patch. Use the other mod’s removal instructions first. Never overwrite an unidentified DLL or delete files from Windows system folders.

## 1. Subscribe on Steam

Open [天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806) and click **Subscribe**. Wait until the ATTILA download finishes in **Steam → Downloads**.

The launcher looks for the packs here, under the Steam library that holds the download.

```text
<Steam library>\steamapps\workshop\content\325610\3854234806\
```

For example, if the library is `D:\SteamLibrary`, open `D:\SteamLibrary\steamapps\workshop\content\325610\3854234806\`. Leave the files there so Steam can update them.

## 2. Extract the launcher

Open [Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases). Find **1.0.5E**, expand **Assets** and download **`AUH_1.0.5E_launcher_patch_v3.1.zip`**. Skip the automatic **Source code** archives.

Right-click the ZIP and choose **Extract All**. Any folder works. Keep it in place for the shortcut, log collector and uninstaller. Open the extracted folder and find `开始游戏.bat`. If you only see `开始游戏`, turn on **File name extensions** under **View** in File Explorer.

### Verify the DLL

To check the patch before running it, open PowerShell in the folder containing the extracted `winmm.dll` and run this command.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\winmm.dll).Hash
```

Compare all 64 characters with the [reproducible build](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy). Uppercase and lowercase are equivalent. This value applies only to **`winmm.dll`**.

```text
249bc0d999cf35c2cce1b85406c9a34cddd586760906f55b0ffbd4c2bf70f64d
```

If it differs, stop. Check the version and download the matching ZIP again from Releases.

## 3. Run Start Game once

Double-click **`开始游戏.bat` (Start Game)** in the extracted folder. The launcher finds the subscribed packs, checks their SHA-256 hashes, installs `winmm.dll` beside `Attila.exe`, enables the mod and starts ATTILA.

- **First run** — Look for the desktop shortcut `天下大同·开始游戏`. Start a new campaign. Choose the Rouran to check that you start with three armies and no towns.
- **Later runs** — Wait for any Workshop downloads to finish. Use the desktop shortcut.
- **If the game closes while loading** — Check [the latest patch log](FAQ_en.md#why-does-the-game-close-when-i-start-a-campaign). If the launcher reports a failed file check, wait for Steam to finish, confirm both downloads are for the same version and try again. Keep the error message if it repeats.

## If the game hangs or crashes

Leave a frozen game open. After a crash, collect logs before restarting. Double-click `收集日志.bat` (Collect Logs) in the extracted folder. It puts a ZIP on the desktop. The patch also writes its own log at `%LOCALAPPDATA%\xiyu\patch.log`. [See how to read it and report a problem](FAQ_en.md#how-do-i-collect-logs).

## Uninstall

1. Close ATTILA and its launcher. Run **`卸载还原.bat` (Uninstall and Restore)** from the extracted folder. If you already unsubscribed, try **天下大同·卸载还原** in the Windows Start menu.
2. Wait for the restore to finish. Check for warnings, then **unsubscribe** from [the Workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806).
3. Start ATTILA from Steam. Check that the original menu appears and that you can start a new base-game campaign.

**Manual fallback.** With the game closed, delete only this mod’s `winmm.dll` next to `Attila.exe` and unsubscribe. The next launch uses the original engine. Installed packs or settings may remain. If the mod is still active, use the matching 1.0.5E uninstaller to restore them before playing. Keep your backups and [collect logs](FAQ_en.md#how-do-i-collect-logs) if the restore reports errors.

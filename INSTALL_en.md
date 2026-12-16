# Install All Under Heaven 1.0.5E B12 on Windows

[Player guide](README.md) · [简体中文](INSTALL_zh.md) · [FAQ](FAQ_en.md) · [Uninstall](#uninstall)

## Before you install

Use the 32-bit Steam version of *Total War: ATTILA* on Windows. It also runs on 64-bit Windows. Mac is for development only. The new text is in Chinese. A full English translation is still unavailable.

For your first run, enable only 天下大同. You don’t need to download a launcher patch, run a batch file or copy anything into the game folder.

## 1. Subscribe on Steam

Subscribe to [天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806) on Steam Workshop. Wait for Steam to finish downloading about 14 GB.

### Verify the DLL

This check is optional. Replace `<Steam library>` with your Steam library folder.

`<Steam library>\steamapps\workshop\content\325610\3854234806\auh_tick.dll`

Open PowerShell in the folder containing that file and run the following command.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\auh_tick.dll).Hash
```

Compare all 64 characters with the [reproducible B12 build](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick), ignoring case. If the SHA-256 differs, check the version and download status before playing.

```text
9c9f303fcbe8bc974505623305909e1c9b7e8a165bca064ac3d8b3930ad4407f
```

## 2. Start from Steam

Start *Total War: ATTILA* from Steam.

## 3. Tick the mod

In the official launcher’s mod list, tick **天下大同** (All Under Heaven) and press **Play**. Untick it to play vanilla ATTILA.

Look for **AUH 1.0.5E B12** on the main menu. Hover over it to see the game build.

## Upgrading from the old launcher

**Used the old .bat launcher patch?** Quit after your first game with B12 enabled. Click **是 (Yes)** in the 天下大同 cleanup dialog. It runs your saved uninstaller. If unavailable, it removes only this mod’s old `winmm.dll` and its old packs in `data\`.

Alternatively, run the old patch’s `卸载还原.bat` before your first B12 launch. GitHub’s old launcher releases are historical. The old patch and desktop shortcut are retired.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| 天下大同 is missing from the launcher | Wait for the download to finish. Press **Refresh** or reopen the launcher from your Steam library. |
| Crash or black screen when switching campaigns | Quit ATTILA completely and restart before starting another campaign or loading a save from a different campaign. Starting again from the main menu can cause a crash or black screen. We’re working on this engine issue. |
| Eastern portraits are missing | Set **Options → Graphics → Advanced → Porthole Quality** to **2D**. |
| Chinese characters appear as squares | Disable other font and translation mods. Let Steam finish downloading and restart. |
| The intro looks familiar | The intro and cutscenes use the original films. |

### If the game hangs or crashes

Use the [Feishu feedback form](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof). Attach a screenshot and `%LOCALAPPDATA%\xiyu\patch.log`. Press **Win + R**, paste `%LOCALAPPDATA%\xiyu` and press **Enter**.

## Uninstall

Quit the game. Untick 天下大同 in the official launcher and press **Play**. To remove the download, unsubscribe on Steam Workshop.

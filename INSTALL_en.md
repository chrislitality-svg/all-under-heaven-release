# Install guide (English)

All Under Heaven (天下大同) currently supports the Steam version of *Total War: ATTILA* (Feral port) on macOS.

## 1. Prerequisites

1. A macOS computer (Apple silicon only: the map patch targets the game's `arm64` build, so Intel Macs cannot run the mod).
2. *Total War: ATTILA* (macOS version) installed on Steam, run at least once to the main menu (so the user directories exist). Adapted game version: `1.6.1` (build `480285.103778`).
3. **Subscribe to the Chinese localisation mods on Steam Workshop**: [`patch_cn` (1694572373)](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) and [`mods_cn_jlfont` (1463330229)](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229), and let Steam finish downloading them.
4. Download the mod release package (`AllUnderHeaven-0.1.0.zip`, `1.54 GiB`) from [GitHub Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases). The website (<https://www.huyicun.cloud/theword/>) and the Tieba thread (<https://tieba.baidu.com/p/11151924358>) mirror the links. Optionally verify integrity with `shasum -a 256 -c AllUnderHeaven-0.1.0.zip.sha256`.

## 2. Install

1. Unzip the package into its own folder (e.g. a new folder in Downloads). Do **not** place mod files inside the game installation folder.
2. Double-click **`install.command`** in the package. The script installs the mod files into `~/Library/Application Support/AllUnderHeaven` and copies both Workshop Chinese patches automatically; it never modifies any base-game file.
   - If macOS says the developer cannot be verified: **right-click** the script → "Open" → "Open" again; or go to System Settings → Privacy & Security and click "Open Anyway" on the matching notice.
3. After installation, always start the game with **`启动天下大同 All Under Heaven`** on your Desktop (or `launch.command` in the package). Do not launch directly from Steam — a direct launch does not load the mod's map-extension component.

## 3. First-run settings (in game)

1. Main menu → Options → Graphics: set **Portrait quality** to **2D** (otherwise generals and agents show the vanilla 3D head models).
2. Make sure the resolution is at least 1280×720.
3. Pick a campaign: the Grand Campaign slot now reads **"天下大同"**.
4. The faction-select screen should offer **"Central Plains" (中原)** and **"Four Frontiers" (四夷)** tabs — seeing them means the install worked.

## 4. Uninstall

1. Double-click **`uninstall.command`** in the package (or delete the mod files per the notes in the package).
2. Uninstalling removes only mod files — not the base game, not your saves. The vanilla campaign works as before.

## 5. Updating

1. Download the new release package from GitHub Release and run the installer again (it overwrites old files).
2. Old saves may not carry over across mod updates — keep backups of important campaigns.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| Launched from Steam, nothing changed | Launch via `启动天下大同 All Under Heaven` on your Desktop (or `launch.command`); use the launch script for the first run after installing too |
| macOS blocks the installer/launch script ("cannot be verified") | Right-click the script → "Open" → "Open" again, or System Settings → Privacy & Security → "Open Anyway" (see section 2) |
| Mod stopped working after a game update | Major base-game updates require waiting for an adapted mod release |
| Save compatibility | Old saves may break across mod updates — back them up first; uninstalling the mod never touches saves; vanilla-campaign saves are never affected |
| Conflicts with other mods | The mod ships a map-extension component and replaces large parts of the campaign data — do not use it together with other campaign-map or large overhaul mods; vanilla-only saves are unaffected either way |
| Game quits at launch or on entering a campaign | Check the log at ~/Library/Application Support/AllUnderHeaven/xiyu_script.log and report it at https://github.com/chrislitality-svg/all-under-heaven-release/issues or in the Tieba thread |
| Generals show vanilla faces | Set "Portrait quality" to 2D in graphics options |
| Mouse stops responding for a dozen seconds | Check third-party mouse utilities for system conflicts (quit them and try again) |
| Occasional crash mid-campaign | Save often; rare crashes are not fully ruled out yet |

## 7. Known issues while running

1. The older issue where the game quit after about 15–20 minutes of play is fixed in 0.1.0; saves are compatible — after restarting, click "Continue" to keep playing.
2. If buttons still stop responding, check for tools like Mos that rewrite wheel or click events; the cause inside the mod itself is fixed.

## Reporting a problem

Double-click `collect-logs.command` in the mod folder (the installer bundle has the same file).
It writes `天下大同-日志-<time>.zip` to your Desktop; attach that zip to the forum thread or GitHub issue.

- It contains mod logs, game logs, crash reports and system info — **no saves, nothing uploaded, and it does not modify the game**.
- Please also fill in `05-feedback.txt` inside the zip: how many minutes in, what happened, other mods/localisations installed.
- For "the game quits by itself / the view shrinks / clicks stop working", `01-mod/dylib-check.txt` is the key file.

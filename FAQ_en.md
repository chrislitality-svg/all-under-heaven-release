# FAQ — All Under Heaven (天下大同)

Distributed with the release package and on the website. `<…>` marks placeholders; answers state verified facts only, and anything not yet settled is marked "to be confirmed by the developers".

## Requirements

**Q: Does this mod cost anything?**
A: No. It is completely free, with no paid content of any kind.

**Q: Do I need the base game? Which version and machine?**
A: Yes — the Steam version of *Total War: ATTILA* for macOS (the Feral port), adapted to version 1.6.1 (build 480285.103778); run the game at least once to the main menu before installing the mod. As for hardware, the mod runs on Apple-silicon Macs only (its map patch targets the game's arm64 build; Intel Macs cannot run it). A resolution of at least 1280×720 is recommended.

**Q: Where do I download it?**
A: Download the installer package from [GitHub Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases) (the open-source map pipeline and engineering toolkit are published at [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit)). The website (<https://www.huyicun.cloud/theword/>) and the Tieba thread (<https://tieba.baidu.com/p/11151924358>) mirror the links. If GitHub is slow, a China-hosted mirror may be added later — the website will announce it.

## Platform

**Q: Does it work on Windows?**
A: Not yet. A Windows build needs a separate port; it is planned, with no timetable.

**Q: Why Mac only?**
A: The mod is developed and tested on Feral's macOS port, and its map-extension component is currently adapted to that build alone. A Windows version needs its own loading and adaptation work, so it sits later in the plan.

**Q: Is multiplayer supported?**
A: To be confirmed by the developers. The mod is built for single-player campaigns; multiplayer has never been tested and is not guaranteed to work.

**Q: Is there an English translation of the mod's text?**
A: The mod's new text is currently Chinese only (the base game's other language options are unaffected, but the mod's new content is untranslated). Translations are welcome — see "How do I contribute" below.

## Installing & running

**Q: How do I install and uninstall?**
A: See the install guide shipped with the package ([INSTALL_en.md](INSTALL_en.md)). In short: subscribe to both Chinese Workshop patches → unzip the package → double-click `install.command` to install → always start the game via `启动天下大同 All Under Heaven` on your Desktop (or `launch.command`); to uninstall, run `uninstall.command` — the base game and your saves are untouched.

**Q: macOS says it "cannot open the script because the developer cannot be verified". What now?**
A: Right-click the script → "Open" → "Open" again; or go to System Settings → Privacy & Security and click "Open Anyway" on the matching notice.

**Q: Why must I launch through the included script instead of Steam?**
A: The mod includes a map-extension component that the launch script loads; launching from Steam does not load the mod, and you get the vanilla game.

**Q: Does it touch my game files or saves?**
A: It never modifies base-game files, and neither the installer nor the uninstaller writes into the game installation folder. Uninstalling removes only mod files — saves are untouched. However, after a mod update, old mod saves may no longer load, so save often.

**Q: Can I use it with other mods?**
A: Not recommended. The mod ships a map-extension component and replaces large parts of the campaign data, so it is incompatible with other campaign-map or large overhaul mods (e.g. 1212 AD, a different era). Vanilla-only saves are unaffected either way.

**Q: Chinese text shows as boxes — what should I do?**
A: You need to subscribe to the Chinese localisation mods on the Steam Workshop first ([`patch_cn` 1694572373](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) and [`mods_cn_jlfont` 1463330229](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229)); the installer picks them up automatically. Both are third-party localisation mods for *Total War: ATTILA* (patch_cn provides the Chinese translation and mods_cn_jlfont the Chinese font); neither is part of this mod. Subscribe to both, let Steam finish downloading them, then run this mod's installer — with both installed, Chinese displays normally.

## In game

**Q: The game quits on its own after playing for a while — what should I do?**
A: Fixed in 0.1.0 (older versions quit after about 15–20 minutes: a startup check that reacts to changed code bytes was being triggered, and the reaction followed). Update to this version; saves are compatible.

**Q: Buttons occasionally can't be clicked?**
A: That was the same cause and is fixed in 0.1.0. If you still see it, check for tools like Mos that rewrite wheel or click events (next answer).

**Q: The first load and loading saves are slow — is that normal?**
A: Yes — the first load takes several minutes, a known situation. Late-game AI turns can take one to two minutes; this is still being optimised.

**Q: Generals show the vanilla faces?**
A: Set Settings → Graphics → "Portrait quality" to 2D to see the mod's 2D portraits.

**Q: The mouse sometimes stops responding for a dozen seconds?**
A: This is usually a conflict between third-party mouse utilities and the system's input hooks (the same has been seen during development testing). Quit such utilities while playing, or add the game to their exception list.

**Q: The mod stopped working after a game update?**
A: The mod carries a version check that disables its extension component after a game update to avoid damage; wait for an adapted mod update before re-enabling.

**Q: What is "Xingsheng" (形胜)?**
A: A new mechanic: the campaign map is grouped into 15 geographic units (Guanzhong, Ba-Shu, Hanzhong, the Hexi Corridor and more). Occupy every region of a unit and hold it to gain that unit's bonus — a unit you already hold in full at the start must first be defended for 10 turns, while units completed later need 3 turns of full possession; the regions containing the 13 passes have stronger defences.

**Q: Why do my units speak Chinese or Korean in battle?**
A: Unit voice responses in battle follow the faction you play: Central Plains factions answer in Chinese, Dongyi factions (Goguryeo, Baekje, Silla, Gaya) in Korean, Indian factions in Sanskrit (voiced with the Hindi voice set), and all other factions keep the vanilla voices. The feature is newly added and not yet fully audited — if something sounds wrong, please report it.

## Feedback & contributing

**Q: How do I report problems (historical errors, crashes, bugs)?**
A: Open an issue at https://github.com/chrislitality-svg/all-under-heaven-release/issues or post in the Tieba thread (<https://tieba.baidu.com/p/11151924358>). For historical matters, citing sources helps — the mod follows a strict "nothing that did not exist in 395 AD" discipline and every report is checked; for crashes and bugs, include the log from ~/Library/Application Support/AllUnderHeaven/xiyu_script.log and steps to reproduce. Rare crashes are not fully ruled out yet — save often.

**Q: How do I contribute translations or anything else?**
A: The campaign-map pipeline, `twkit` CLI, and mod engineering handbook are already published at [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit) (mod-specific scripts follow PolyForm Noncommercial License 1.0.0, the project's own content is CC BY-NC-SA 4.0, and music keeps its own licences). Translations (e.g. an English version of the text), documentation, testing feedback, and toolkit PRs are all welcome: claim translation items in an [issue](https://github.com/chrislitality-svg/all-under-heaven-release/issues) here, or open a pull request on the toolkit repository.

**Q: What licence is the music under?**
A: This beta ships the first 3 new tracks (East Asian campaign map, East Asian battle, victory), all third-party pieces under CC attribution licences; the other chosen tracks arrive in later versions. Per-track credits and licences are in the shipped CREDITS.md and must be kept as-is.

**Q: Will this be on the Steam Workshop?**
A: Possibly as an introduction page for showcase and news. Workshop subscription cannot install this mod's map-extension component, so the macOS version still needs the installer package from GitHub Release and the install script. Whether and when a page goes live will be announced on the website.

This mod is completely free. Selling it in any form, paid downloads and paid bundles are forbidden; you may share and modify it freely (with attribution, non-commercial use only).

## Reporting a problem

Double-click `collect-logs.command` in the mod folder (the installer bundle has the same file).
It writes `天下大同-日志-<time>.zip` to your Desktop; attach that zip to the forum thread or GitHub issue.

- It contains mod logs, game logs, crash reports and system info — **no saves, nothing uploaded, and it does not modify the game**.
- Please also fill in `05-feedback.txt` inside the zip: how many minutes in, what happened, other mods/localisations installed.
- For "the game quits by itself / the view shrinks / clicks stop working", `01-mod/dylib-check.txt` is the key file.

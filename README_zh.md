# 天下大同 · All Under Heaven

**1.0.5E B12 · Steam 创意工坊版** · [English](README.md) / 简体中文

《天下大同》把《全面战争：阿提拉》的战役地图从罗马延伸到日本，你可以在公元 395 年选择东晋、柔然或罗马开局。

![Windows](https://img.shields.io/badge/platform-Windows-0969da)
[![免费，非商用](https://img.shields.io/badge/mod-Free%20%2F%20Non--Commercial-276749)](CREDITS.md)
[![补丁源码公开](https://img.shields.io/badge/patch-open--source-6046a8)](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick)

![天下大同战役地图上的东亚](img/hero.jpg)

> [!TIP]
> 请在[飞书反馈表](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof)附上截图和 `%LOCALAPPDATA%\xiyu\patch.log`。按 **Win + R**，粘贴 `%LOCALAPPDATA%\xiyu`，按回车。

## 三步开玩

1. 在 Steam 创意工坊订阅[天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806)，等 Steam 下载完成（约 14 GB）。
2. 从 Steam 启动《全面战争：阿提拉》。
3. 在官方启动器的模组列表勾选「天下大同」，点「开始」。取消勾选就能玩原版。

首次只勾选「天下大同」。不用另下启动补丁，不用运行批处理文件，也不用往游戏目录复制文件。

主菜单会显示 **AUH 1.0.5E B12**。鼠标停在版本号上可查看游戏版本。

[安装与卸载](INSTALL_zh.md) · [常见问题](FAQ_zh.md) · [更新记录](RELEASE_NOTES_zh.md) · [项目官网](https://www.huyicun.cloud/theword/)

需要 Windows 上的 Steam 版《全面战争：阿提拉》。游戏本身是 32 位，64 位 Windows 也能运行。Mac 仅用于开发。新增内容以中文为主，尚无完整英文版。

**用过旧版 .bat 启动补丁的玩家**，第一次勾选新版进入游戏后，请退出游戏。在「天下大同」清理提示中点「是」。程序会运行之前保留的卸载工具。找不到工具时，只删除本模组的旧 `winmm.dll` 和 `data\` 里的旧模组包。

也可以在首次启动新版前运行旧补丁的「卸载还原.bat」。GitHub 上的旧启动补丁仅供存档，旧补丁和桌面快捷方式都不用了。

## 1.0.5E B12 可以试什么

- 在东莱打一场港口围城战，带舰队参战。
- 对比北魏、东晋和后凉的新盔甲与服色，再看看中原和江南的新城池。东方 84 座城的城墙范围已修正。
- 按 Tab 查看青藏边界，找找「羊同」和「旄牛徼外」。
- 用东晋过几个回合，看看电脑势力何时招出三级精兵。东晋测试中，电脑回合从约 54 秒缩短到 40 秒。

旧存档可以继续玩。八项城池易主机制从读档后第一次城池易主开始计时。

## 为什么需要 DLL

工坊条目的根目录里有 `auh_tick.dll`，随模组包一起下载。勾选「天下大同」后，模组自己的主菜单 Lua 脚本会从下面的位置加载它。取消勾选就不会加载。

`<Steam library>\steamapps\workshop\content\325610\3854234806\auh_tick.dll`

它沿用原补丁的做法，只在内存中调整行军路线规划、战场地图和地区数量的上限。不改游戏文件，不碰版权保护（DRM），也不拦截网络、键盘或鼠标输入。[查看源码](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick) · [核对补丁](INSTALL_zh.md#核对补丁)

B12 的 `auh_tick.dll` 可重复编译得到以下 SHA-256 值。

```text
9c9f303fcbe8bc974505623305909e1c9b7e8a165bca064ac3d8b3930ad4407f
```

## 遇到问题怎么办

| 现象 | 先这样做 |
| --- | --- |
| 启动器找不到「天下大同」 | 等 Steam 下载完成，点「刷新」，或从 Steam 库重新打开启动器。 |
| 换战役时闪退或黑屏 | 开另一局战役或读取其他战役的存档前，请完全退出游戏再重开。只退回主菜单再开局可能闪退或黑屏。我们正在处理这个引擎问题。 |
| 看不到东方头像 | 在「选项 → 图像 → 高级 → Porthole Quality（头像质量）」选 **2D**。 |
| 中文变成方框 | 停用其他字体和汉化模组，等下载完成后重开游戏。 |
| 片头没变 | 片头和过场动画沿用原版。 |

## 怎么恢复原版

退出游戏，在官方启动器里取消勾选「天下大同」，再点「开始」。要移除下载的文件，可到工坊退订。

## 致谢

感谢**今夜的熊猫**同意我们使用模型，并帮忙查找原作者。感谢**蒹葭汉化**提供中文字形。字体致谢包括蒹葭字体、霞鹜文楷、思源宋体。也感谢早期版本使用的 `patch_cn` 和 `mods_cn_jlfont` 的作者。参考了 Earl 的多个模组。

完整名单、作品来源和许可见 [CREDITS.md](CREDITS.md)。本模组免费、非商用，由玩家独立制作，与 Creative Assembly、SEGA 和 Feral Interactive 无关联。

<details>
<summary>音乐署名与许可</summary>

以下是项目曲目署名。Shane Ivers 的《Imperial China Cinematic》用作胜利短曲，已剪辑，截取第 157 至 185 秒，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可使用。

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

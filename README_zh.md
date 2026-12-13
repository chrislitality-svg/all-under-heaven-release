# 天下大同 · All Under Heaven

**1.0.5E · Steam 创意工坊版** · [English](README.md) / 简体中文

《天下大同》把《全面战争：阿提拉》的战役地图从罗马延伸到日本，你可以在公元 395 年选择东晋、柔然或罗马开局。

![Windows](https://img.shields.io/badge/platform-Windows-0969da)
[![免费，非商用](https://img.shields.io/badge/mod-Free%20%2F%20Non--Commercial-276749)](CREDITS.md)
[![补丁源码公开](https://img.shields.io/badge/patch-open--source-6046a8)](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy)

![天下大同战役地图上的东亚](img/hero.jpg)


> [!TIP]
> **报错与建议入口：**[飞书反馈表](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof)。请附上「收集日志.bat」生成的日志 zip 和截图；也可以在 GitHub 提 Issue。

## 三步开玩

> [!IMPORTANT]
> **工坊条目目前仍隐藏。** 工坊版上线后才能订阅和下载启动补丁。新增内容以中文为主，尚无完整英文版。
>
> 1. **订阅模组。** 打开 Steam 创意工坊的[天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806)，点“订阅”，等 Steam 下载完成。
> 2. **下载启动补丁。** 打开 [GitHub 发布页](https://github.com/chrislitality-svg/all-under-heaven-release/releases)，在 **Assets** 下找到 `AUH_1.0.5E_launcher_patch_v3.1.zip`。右键选“全部解压缩”，放在任意方便保留的文件夹里。
> 3. **在解压后的文件夹里双击一次 `开始游戏.bat`。** 它会从 `<Steam 库>\steamapps\workshop\content\325610\3854234806\` 找到订阅的模组包，用 SHA-256 逐一核对文件，装好游戏目录里的 `winmm.dll`，启用模组并启动游戏。**以后用桌面快捷方式开游戏。**

[安装、排错与卸载](INSTALL_zh.md) · [常见问题（英文）](FAQ_en.md) · [项目官网](https://www.huyicun.cloud/theword/)

**开玩前**请确认你用的是 Windows 上的 Steam 正版《全面战争：阿提拉》。32 位指游戏本身，64 位 Windows 也可以运行。Mac 仅用于开发。首次运行请先停用其他模组。如果已经装了 Mat 的 `xinput1_3.dll`，或游戏目录里已有 `winmm.dll`，请先[检查冲突](INSTALL_zh.md#安装前)。

## 1.0.5E 可以试什么

建议新开战役，留好旧存档。旧档能否正常使用这些改动还没确认。

- **带柔然逐水草而居。** 开局没有城，手里有三支军队。选首领军扎营就能招兵。测试版记得勤存档。
- **留意北方军报。** 单人战役选其他势力时，从第 29 回合起留意“漠北风起”。电脑控制的柔然会陆续对周边势力宣战。
- **自己决定何时出战。** 参合陂等历史会战中，双方援军各自在自家城池附近集结。你可以出击、留守或撤退。
- **给城市开新地块。** 新局里可以试试给成都开第 4 格、建康开第 5 格，两处各花 5 点发展点。
- **招兵前看看军费。** 东方陆军的招募费和维持费分成七档，具装骑兵单列一档。

为让长局更稳定，新增的匈人西征、东征剧情线**暂缓推出**。本版仍可按原版玩法体验匈人。

## 为什么还要装补丁

地图加宽后，原版引擎规划行军路线、匹配战场地形时会超出上限。创意工坊可以分发模组内容，无法提供所需的 `.dll` 和 `.bat` 文件，所以启动补丁要单独下载。

启动脚本会安装文件。`winmm.dll` 只在游戏运行时修改内存，不改写游戏程序，不碰 DRM（版权保护），也不拦截网络、键盘或鼠标输入。可以[查看源码并自行编译](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy)。

1.0.5E 的 **`winmm.dll`** 可重复编译得到以下 SHA-256 值。[核对时请选择 DLL 文件](INSTALL_zh.md#核对补丁)，压缩包的值会不同。

```text
249bc0d999cf35c2cce1b85406c9a34cddd586760906f55b0ffbd4c2bf70f64d
```

## 遇到问题怎么办

| 现象 | 先这样做 |
| --- | --- |
| 载入战役时闪退 | 补丁可能缺失或没生效。确认 `Attila.exe` 旁有 `winmm.dll`，再看 `%LOCALAPPDATA%\xiyu\patch.log` 里本次启动的记录。 |
| 中文全是方框 | 先停用其他字体模组，等 Steam 下载完成，再运行 `开始游戏.bat` 核对字体文件。 |
| 打完自定义战斗要开战役或读档 | 直接从主菜单进战役可能闪退。先彻底退出游戏，再用桌面快捷方式重开。 |
| 卡住或闪退 | 重开前双击 `收集日志.bat`，桌面会生成日志压缩包。[怎么反馈](INSTALL_zh.md#收集日志) |

## 怎么恢复原版

退出游戏和启动器，先运行 `卸载还原.bat`，再到工坊退订。删除游戏目录中本模组的 `winmm.dll` 后，下次启动就会恢复原版引擎。开原版战役前，还要[清理已安装的模组包](INSTALL_zh.md#卸载还原)。

## 致谢

感谢**今夜的熊猫**同意我们使用模型，并帮忙查找原作者。感谢**蒹葭汉化**提供中文字形。字体致谢包括蒹葭字体、霞鹜文楷、思源宋体。也感谢早期版本使用的 `patch_cn` 和 `mods_cn_jlfont` 的作者。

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

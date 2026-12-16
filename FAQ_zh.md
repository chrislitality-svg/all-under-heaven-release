# 天下大同 1.0.5E B12 常见问题

[首页](README_zh.md) · [安装指南](INSTALL_zh.md) · [更新记录](RELEASE_NOTES_zh.md) · [English](FAQ_en.md)

## 需要什么

需要 Windows 上的 Steam 版《全面战争：阿提拉》。游戏本身是 32 位，64 位 Windows 也能运行。Mac 仅用于开发。新增内容以中文为主，尚无完整英文版。

## 安装与运行

1. 在 Steam 创意工坊订阅[天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806)，等 Steam 下载完成（约 14 GB）。
2. 从 Steam 启动《全面战争：阿提拉》。
3. 在官方启动器的模组列表勾选「天下大同」，点「开始」。取消勾选就能玩原版。

首次只勾选「天下大同」。不用另下启动补丁，不用运行批处理文件，也不用往游戏目录复制文件。

主菜单会显示 **AUH 1.0.5E B12**。鼠标停在版本号上可查看游戏版本。

### 以前装过启动补丁怎么办？

**用过旧版 .bat 启动补丁的玩家**，第一次勾选新版进入游戏后，请退出游戏。在「天下大同」清理提示中点「是」。程序会运行之前保留的卸载工具。找不到工具时，只删除本模组的旧 `winmm.dll` 和 `data\` 里的旧模组包。

也可以在首次启动新版前运行旧补丁的「卸载还原.bat」。GitHub 上的旧启动补丁仅供存档，旧补丁和桌面快捷方式都不用了。

### 为什么需要 DLL？

工坊条目的根目录里有 `auh_tick.dll`，随模组包一起下载。勾选「天下大同」后，模组自己的主菜单 Lua 脚本会从下面的位置加载它。取消勾选就不会加载。

`<Steam library>\steamapps\workshop\content\325610\3854234806\auh_tick.dll`

它沿用原补丁的做法，只在内存中调整行军路线规划、战场地图和地区数量的上限。不改游戏文件，不碰版权保护（DRM），也不拦截网络、键盘或鼠标输入。[查看源码](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/auh_tick) · [核对补丁](INSTALL_zh.md#核对补丁)

## 游戏中

| 现象 | 先这样做 |
| --- | --- |
| 启动器找不到「天下大同」 | 等 Steam 下载完成，点「刷新」，或从 Steam 库重新打开启动器。 |
| 换战役时闪退或黑屏 | 开另一局战役或读取其他战役的存档前，请完全退出游戏再重开。只退回主菜单再开局可能闪退或黑屏。我们正在处理这个引擎问题。 |
| 看不到东方头像 | 在「选项 → 图像 → 高级 → Porthole Quality（头像质量）」选 **2D**。 |
| 中文变成方框 | 停用其他字体和汉化模组，等下载完成后重开游戏。 |
| 片头没变 | 片头和过场动画沿用原版。 |

### 旧存档还能用吗？

旧存档可以继续玩。八项城池易主机制从读档后第一次城池易主开始计时。

## 怎么恢复原版？

退出游戏，在官方启动器里取消勾选「天下大同」，再点「开始」。要移除下载的文件，可到工坊退订。

## 反馈与参与

欢迎在 [Issues](https://github.com/chrislitality-svg/all-under-heaven-release/issues) 提交翻译、史料或测试建议。音乐署名和许可见 [CREDITS.md](CREDITS.md)。

## 遇到问题怎么反馈

请在[飞书反馈表](https://my.feishu.cn/share/base/form/shrcn8ZKxtxgI9bcnF27x7msNof)附上截图和 `%LOCALAPPDATA%\xiyu\patch.log`。按 **Win + R**，粘贴 `%LOCALAPPDATA%\xiyu`，按回车。

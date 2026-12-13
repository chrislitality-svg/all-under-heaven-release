# 天下大同 1.0.5E Windows 工坊版安装指南

[返回首页](README_zh.md) · [English](INSTALL_en.md) · [卸载还原](#卸载还原)

**创意工坊条目目前仍隐藏。** 正式上线后，需要下载工坊里的模组内容和 GitHub 上的同版启动补丁。缺少任何一项，请等工坊版开放。

## 安装前

- 需要 Windows 上的 Steam 正版《全面战争：阿提拉》。32 位指游戏本身，64 位 Windows 也可以运行。Mac 仅用于开发。
- 先从 Steam 启动一次原版，进主菜单后退出游戏和官方启动器。保持 Steam 运行。
- 保留旧存档。装过旧版《天下大同》的玩家，请先用旧版自带的卸载程序恢复原版。首次开玩前先停用其他模组。
- 在 Steam 库里右键点游戏，选**管理 → 浏览本地文件**。有 `Attila.exe` 的文件夹就是游戏目录。检查是否有 Mat 的 `xinput1_3.dll` 或已有的 `winmm.dll`。它们可能与补丁冲突，请先按原模组说明卸载。不要覆盖来历不明的文件，也不要删 Windows 系统目录里的 DLL。

## 第一步，订阅模组

打开创意工坊的[天下大同｜世界地图扩展](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806)，点**订阅**。在 Steam 的“下载”页面确认下载完成。

启动程序会从下面的位置找模组包。把 `<Steam 库>` 换成实际存放订阅内容的库目录。

```text
<Steam 库>\steamapps\workshop\content\325610\3854234806\
```

例如，库目录是 `D:\SteamLibrary`，就打开 `D:\SteamLibrary\steamapps\workshop\content\325610\3854234806\`。请把文件留在原处，方便 Steam 自动更新。

## 第二步，解压启动补丁

打开 [GitHub 发布页](https://github.com/chrislitality-svg/all-under-heaven-release/releases)，找到 **1.0.5E**，展开 **Assets**，下载 **`AUH_1.0.5E_launcher_patch_v3.1.zip`**。跳过名为 **Source code** 的源码压缩包。

右键点压缩包，选“全部解压缩”。可以解压到任意文件夹。请保留这个文件夹，方便以后用快捷方式启动、收集日志和卸载。打开解压后的文件夹，找到 `开始游戏.bat`。如果只看到“开始游戏”，在资源管理器的“查看”里打开“文件扩展名”。

### 核对补丁

想在运行前自行核对补丁，可以在解压出的 `winmm.dll` 所在目录打开 PowerShell，运行下面一行。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\winmm.dll).Hash
```

下面是用[公开源码](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit/tree/main/tools/winmm_proxy)编译得到的 **`winmm.dll`** 的 SHA-256 值。只核对这个文件，大小写不影响结果。

```text
249bc0d999cf35c2cce1b85406c9a34cddd586760906f55b0ffbd4c2bf70f64d
```

如果有任何一位不同，请先别运行。确认版本后，从发布页重新下载同版补丁。

## 第三步，首次启动

在解压后的文件夹里双击一次 **`开始游戏.bat`**。它会找到工坊下载的模组包，用 SHA-256 逐一核对，在 `Attila.exe` 旁安装 `winmm.dll`，启用模组并启动游戏。

- **第一次玩**，看看桌面上有没有“天下大同·开始游戏”快捷方式。建议新开战役。选柔然开局，应当看到三支军队，没有城池。
- **以后玩**，等 Steam 更新完，双击桌面快捷方式。
- **校验失败**，等 Steam 下载完成，确认工坊和补丁版本一致再试。仍然失败请保留报错截图。

## 常见问题

| 现象 | 处理办法 |
| --- | --- |
| 载入战役时闪退 | 先收集日志。确认 `Attila.exe` 旁有本版 `winmm.dll`。按 Win + R，输入 `%LOCALAPPDATA%\xiyu\patch.log`，查看本次启动是否有 `all sites matched, patched`。日志缺失或出现 `nothing written` 时，先核对版本和其他 DLL，再运行启动脚本。 |
| 中文变成方框 | 字体可能没有载入。停用其他字体和汉化模组，等工坊下载完，再运行 `开始游戏.bat` 核对文件。仍有方框请截下整个界面。 |
| 打完自定义战斗要开新局或读档 | 先完全退出游戏，再用桌面快捷方式重开，直接从主菜单进战役有闪退风险。 |

### 收集日志

卡住时先别关游戏，闪退后先别重开。双击解压目录里的 **`收集日志.bat`**。找到桌面上新生成的压缩包，检查内容后私下交给测试人员。附上截图，写清版本、势力、回合、出事时间和上一步点了什么。

## 卸载还原

1. 退出游戏和启动器。双击解压目录里的 **`卸载还原.bat`**。如果已经退订，也可以试试 Windows 开始菜单里的“天下大同·卸载还原”。
2. 等还原结束，检查是否有警告，再到[工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3854234806)点**取消订阅**。
3. 从 Steam 启动游戏，确认能看到原版主菜单，并能新开原版战役。

**手动处理时**，请先关游戏，只删除 `Attila.exe` 旁由本模组安装的 `winmm.dll`，再退订。下次启动就会恢复原版引擎。已经安装的模组包和设置可能仍在。如果还有模组内容，请先用 1.0.5E 的卸载程序完整还原。还原报错时保留备份并[收集日志](#收集日志)。

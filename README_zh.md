<p align="center">
  <img src="img/hero.jpg" alt="《全面战争：阿提拉》天下大同东亚战役地图" width="100%">
</p>

<h1 align="center">天下大同 All Under Heaven</h1>

<p align="center">
  <b>公元 395 年的欧亚大陆，从不列颠到日本——《全面战争：阿提拉》免费大型历史模组。</b><br>
  24 个新增可选势力 · 500 余个地区 · 覆盖 395–450 年的历史事件与 AI 兴衰演化
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>简体中文</b>
</p>

<p align="center">
  <a href="https://github.com/chrislitality-svg/all-under-heaven-release/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/chrislitality-svg/all-under-heaven-release?label=download&color=2ea44f"></a>
  <a href="https://github.com/chrislitality-svg/all-under-heaven-release/releases"><img alt="Total Downloads" src="https://img.shields.io/github/downloads/chrislitality-svg/all-under-heaven-release/total?label=downloads&color=blue"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20Apple%20Silicon%20(M1%2B)-333333">
  <img alt="License" src="https://img.shields.io/badge/mod-Free%20%2F%20Non--Commercial-8a2b1d">
  <a href="https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit"><img alt="Toolkit" src="https://img.shields.io/badge/toolkit-open--source%20pipeline-2c5282"></a>
</p>

---

## 简介

罗马、萨珊、匈人与晋、魏、燕、柔然、高句丽出现在同一张战役地图上：**《天下大同》（All Under Heaven）** 将原版《全面战争：阿提拉》地图从中亚向东扩展至西域、漠北、中原、辽东、朝鲜半岛与日本，并向南延伸至印度与斯里兰卡。战役事件与各国 AI 的历史兴衰演化延续到公元 450 年。

- **完全免费**，没有任何收费内容。
- **macOS（Apple 芯片）公开测试版**：目前支持 Steam 的 Feral 移植版（Apple 芯片 M1 及以上）；Windows 版在准备中。
- **全中文文本与配音**：模组新增文本与旁白当前为中文（欢迎英文等其他语言翻译贡献）。
- **开源地图流水线与工程工具链**：战役地图编译器、地形流水线、`twkit` CLI 与 11 章工程手册已在 [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit) 公开。

> 本模组是非商业的同人作品，与 The Creative Assembly、SEGA、Feral Interactive 无关联，需要一份正版《Total War: ATTILA》才能运行。

## 快速下载与安装

1. **下载安装包**：前往 [GitHub Releases](https://github.com/chrislitality-svg/all-under-heaven-release/releases/latest) 下载最新版本（`AllUnderHeaven-0.1.0.zip`，压缩包约 `1.54 GiB`，解压后约 `2.3 GB`）。
2. *（可选）* 校验安装包完整性：
   ```bash
   shasum -a 256 -c AllUnderHeaven-0.1.0.zip.sha256
   # 预期输出校验值：e4b17dd4e673115144de22af6f6eeb1e4d66db9e6934c843306c35985fb0f74c
   ```
3. **订阅创意工坊中文补丁**（安装前请先订阅并等待 Steam 下载完成，否则游戏中中文显示为方框）：
   - [`patch_cn`（1694572373）](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) —— 中文翻译
   - [`mods_cn_jlfont`（1463330229）](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229) —— 中文字体
4. **解压并安装**：将压缩包解压到单独文件夹后双击 **`install.command`**（模组会安装到独立目录 `~/Library/Application Support/AllUnderHeaven`，不改动 Steam 游戏目录与原版存档）。
5. **启动与设置**：每次请通过桌面的 **`启动天下大同 All Under Heaven`**（或包内 `launch.command`）启动游戏，不要直接从 Steam 启动；进游戏后在图像选项里将 **「头像质量」** 设为 **2D**。

完整文档：[安装指南 INSTALL_zh.md](INSTALL_zh.md) · [常见问题 FAQ_zh.md](FAQ_zh.md) · [发布说明 RELEASE_NOTES_zh.md](RELEASE_NOTES_zh.md)

## 特色

以下均为 `0.1.0` 测试版已实现并经验证的内容。

### 世界

- **地图东扩至日本、南延至天竺**：战役地图宽度约为原版两倍（`2040` 列，原版 `1016` 列），从不列颠到日本连成一张图，东亚按真实比例绘制，南部延伸至印度与斯里兰卡。
- **500 余个地区**：突破引擎 `255` 地区的上限（最高用到 `511` 上限）；东部海域拆分为 `10` 片可通航海区，舰队可以从长江口一路航行到日本。
- **地理即战略**：黄河、长江等 `24` 条河流贯穿地图，沿途设 `172` 处渡口；山脊不可通行，只留数十处关隘与栈道（潼关、函谷、剑门、虎牢、居庸……）；太行、秦岭、大巴、武夷、南岭、长白、燕山等山脉以约 `1,300` 块山峰贴花呈现。
- **水系与城址**：长江、黄河、淮河恢复为细河道，拉远镜头时也清晰可见；洞庭、彭蠡、太湖、射阳湖按 395 年湖岸呈现；东亚城址按真实经纬度校正。
- **新玩法「形胜」**：关中、巴蜀、汉中、河西等 `15` 个地理单元各有加成，占全一个单元的全部地区并守住即可获得（开局已占全的单元需先守住 `10` 回合，此后占全的守住 `3` 回合）；`13` 座关隘所在地区守备更强。
- **分区地貌**：`16` 类地表区分华北黄土、江南水田、四川盆地、岭南雨林、辽东针叶林、日本山林等；约 `15 万`丛树木按生物群落分布。
- **密度对标原版欧洲**：`79` 个东亚省份，每区约 `1,300` 格、城市间距中位数约 `25` 格，最拥挤的 `21` 处地区已合并，俯瞰不再拥挤。
- **战场对应**：陆战战场按大地图所在区域落点，修复了东部攻城战错落到地中海战场并崩溃的问题。
- **战略地图、小地图与视角**：按 Tab 呼出的战略地图为真实比例；右下角小地图可放大约 `3` 倍并跟随镜头；战役镜头可拉得更远、推得更近，海面色调调深。

### 势力

- **30 余个新增势力（24 个新增可选势力）**：`8` 个中亚王国、东亚诸家（分属汉制、胡汉、草原、东北亚、西域 `5` 个新亚文化）以及天竺 `3` 家可选势力（笈多、伐迦陀迦、帕拉瓦）；选势力界面新增 **「中原」「四夷」** 分组页。
- **专属兵种**：为新势力制作 `180+` 个兵种，配套 `599` 条招募路线与 `64` 处驻军配置。
- **专属玩法机制**（均已接入并通过自动测试局验证）：晋的北府、魏的战利、燕与魏的参合陂、柔然的军法与游牧开局（无定居地、三支部落、营地建筑）、秦的护军改郡、凉的客军与商路断绝、陇右秦的屈伸、高句丽的王旗与山城、龟兹的商道、乌孙的两庭、燕的宗王分镇、吐谷浑的高原与市信、仇池的两属与天险。
- **新增可玩势力「北府」**：395 年以京口为根基（王恭为首领、刘牢之为大将），刘裕此后经事件登场。
- **后起势力**：北凉、南燕、西凉、西蜀、夏、北燕与孙恩起事按史实年份登场。
- **20 座奇观**：`13` 座开局古迹可低成本修缮，白马寺以待修复状态登场，`6` 座（平城宫、麦积山、逍遥园、广开土王碑、炳灵寺、大和王陵）按史实年份解锁营造。

### 内容

- **一千余个纪年事件**（六轮审校、数据校验零错误），覆盖 395–450 年，含各家立国、君主之死、存亡之战等关键节点；任务链与胜利条件按势力重写。
- **AI 按史实行动**：按年份宣战、转地、灭国（至 439 年），扩军目标延续到 450 年；秦、凉等家的开局财政经过回归调平。
- **全中文文本**：约 `3.5 万`条文本经全量扫描修复（无缺字、无时代错位用词）；原版大战役更名 **「天下大同」**；君主称号、党派名与专属政令按文化区分。
- **中文配音与旁白 200 余条**：开场旁白、开局指引、关键事件旁白，含生僻字与多音字的读音校正。
- **战斗应答语音**：按玩家势力决定——中原势力说中文，东夷势力（高句丽、百济、新罗、伽耶）说韩语，印度势力说梵文（以印地语语音呈现），其余势力沿用原版声音。
- **音乐**：东方势力首批 `3` 首 CC 授权配乐——东亚大地图古琴《醉渔唱晚》、东亚战斗曲、胜利短曲；逐首署名见 [CREDITS.md](CREDITS.md)。
- **美术**：数百张图像（事件插图、建筑图标、兵种卡片、加载画面插图），主要势力的兵种卡片为敦煌北朝壁画风格；界面换皮第一轮已接入（暖色漆、绢、金配色）。

## 下载、社区与开源工具链

| 渠道 | 内容 | 链接 |
|---|---|---|
| **GitHub Release** | 模组安装包下载（`v0.1.0` Mac 测试版） | <https://github.com/chrislitality-svg/all-under-heaven-release/releases> |
| **开源工具链** | 战役地图流水线、`twkit` CLI、11 章工程手册与模板 | <https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit> |
| **网站与开发日志** | 开发进展、公告与路线图 | <https://www.huyicun.cloud/theword/> |
| **百度贴吧** | 中文玩家讨论与反馈帖 | <https://tieba.baidu.com/p/11151924358> |

如 GitHub 下载较慢，今后可能增加国内镜像；是否提供及地址以网站公告为准。

## 系统要求

| 项目 | 要求 |
|---|---|
| **游戏** | Steam 版《Total War: ATTILA》（Feral macOS 移植），适配版本 `1.6.1`（内部版本 `480285.103778`） |
| **系统** | 仅支持 Apple 芯片（`M1` 及以上）的 macOS（地图补丁面向游戏 `arm64` 构建，不支持 Intel Mac） |
| **分辨率** | `1280×720` 或更高 |
| **磁盘空间** | 安装包约 `1.54 GiB`（解压后约 `2.3 GB`）；安装与本地生成影片副本需预留约 **`5 GB` 可用空间** |
| **汉化前置** | 需在 Steam 创意工坊订阅两个第三方汉化模组：[`patch_cn`（1694572373）](https://steamcommunity.com/sharedfiles/filedetails/?id=1694572373) 与 [`mods_cn_jlfont`（1463330229）](https://steamcommunity.com/sharedfiles/filedetails/?id=1463330229) |

> 游戏本体后续如有大版本更新，模组需等待对应适配版本发布后再启用。

## 已知问题

**0.1.0 已修复：**
- 旧版「游戏运行约 15–20 分钟后自己退出（或缩画面、吞点击）」已在 `0.1.0` 修复，存档通用。

**当前已知限制与注意事项：**
- **目前仅支持 Apple 芯片 Mac**：暂不支持 Intel Mac 或 Windows。
- **必须通过 `启动天下大同 All Under Heaven` 启动**（即 `launch.command`），直接从 Steam 启动不会加载模组。
- **Mos 等鼠标工具冲突**：使用 Mos（macOS 滚轮平滑工具）等改写滚轮/点击事件的软件时，可能出现十几秒无响应或按钮点不动；游玩时请退出此类工具或将其加入忽略列表。
- **需先订阅创意工坊中文补丁**：未订阅 `patch_cn`（`1694572373`）与 `mods_cn_jlfont`（`1463330229`）时中文会显示成方框。
- **将领头像设置**：请在图像设置里把 **「头像质量」** 设为 **2D**，否则将领显示原版三维头模。
- **加载与回合耗时**：首次进主菜单需要数分钟，战役后期 AI 回合可能需要 1–2 分钟，性能优化仍在继续。
- **请勤存档**：长局已通过 12 家势力各 40 回合的自动测试，但偶发崩溃尚未完全排除；模组大版本更新后旧存档可能不兼容。
- **语音与海战**：战斗应答语音刚接入、仍在持续校对；东亚海战目前共用一张海战战场。
- **模组互斥**：请勿与其他修改战役地图或大型综合模组同时使用（详见 [安装指南](INSTALL_zh.md)）。

## 开发仍在继续

以下内容正在开发或排队中，不设时间表：印度诸家深化事件与南部内容打磨、其余配乐接入、更多东亚风格三维装备模型、事件插图补全、Windows 移植、Steam 创意工坊介绍页。可在 [开发日志](https://www.huyicun.cloud/theword/) 跟踪进度。

## 遇到问题怎么反馈

双击模组文件夹（或安装包根目录）里的 `collect-logs.command`，它会在桌面生成 `天下大同-日志-<时间>.zip`（内含模组日志、游戏日志、崩溃报告和系统信息；**不含存档、不自动上传、不修改游戏文件**）。

1. 顺手填写 zip 里的 `05-feedback.txt`（几分钟后出问题、具体现象、是否安装其他汉化或模组）。
2. 将该 zip 附件发到 [GitHub Issues](https://github.com/chrislitality-svg/all-under-heaven-release/issues/new/choose) 或 [贴吧帖](https://tieba.baidu.com/p/11151924358)。
3. 如遇「游戏自己退出 / 画面缩小 / 点不动」，zip 中的 `01-mod/dylib-check.txt` 是最关键的排查文件。

## 许可证与致谢

- **模组自制文字、美术与配音**：[CC BY-NC-SA 4.0](LICENSE_CONTENT.md)（<https://creativecommons.org/licenses/by-nc-sa/4.0/>）。
- **模组脚本与构建工具**：[PolyForm 非商业许可 1.0.0](LICENSE_POLYFORM_NC.md)（源码公开、禁止商用；说明见 [`LICENSE.md`](LICENSE.md)）。
- **开源地图流水线与 `twkit` 工具链**：已在 [`total-war-attila-map-mod-toolkit`](https://github.com/chrislitality-svg/total-war-attila-map-mod-toolkit) 独立开源，不含任何 CA / Feral 原版文件。
- **第三方音乐**：沿用各曲目自身许可证，逐首署名列在 [CREDITS.md](CREDITS.md)，必须原样保留。
- 本模组完全免费，禁止任何形式的售卖、付费下载或捆绑收费；欢迎非商用前提下的自由分享与署名修改。

感谢 The Creative Assembly 与 SEGA 的原作、Feral Interactive 的 macOS 移植、所有音乐作者与开放授权社区，以及每一位测试并反馈问题的玩家。

# NAC Route Studio · NAC 路由设计工作室

**NAC Route Studio 1.3** 是面向 **GTNH 2.9.0 至 2.9.3** 的纳米芯片组装复合体（NAC）设计工具。先在画布上安装模块、配置真空传送接口和布线，再匹配配方、核对供电并统计目标电路的耗材。

An offline Windows planner for the **Nanochip Assembly Complex** in **GT New Horizons 2.9.0 through 2.9.3**.

[Windows x64 便携版下载](https://github.com/WarketTian/NACRouteStudio/releases) · [图解使用说明书 PDF](NAC%20Route%20Studio%201.3%20使用说明书.pdf) · [快速上手](#快速上手) · [切换配方版本](#切换配方版本) · [更新记录](#更新记录) · [English](#english)

![特殊电路专用 NAC 示例。画布上有模块、彩色多层线路和目标电路，右栏列出了各条线路。](docs/screenshots/special-circuit-layout.png)

*「特殊电路专用 NAC」示例。基面为实线，下沉层用不同疏密的虚线表示。*

内置一些实例，不过是作者测试之举，愿各员工亲历而为！

PS：本软件部分功能由AI实现，但功能都经过测试。

## 下载与启动

1. 在 [GitHub Releases](https://github.com/WarketTian/NACRouteStudio/releases) 的 Assets 中下载 **NACRouteStudio-1.3-win-x64.zip**，完整解压到可写入的文件夹。
2. 双击解压目录根部的 **NACRouteStudio.exe**。请保留同级的 `app/` 和 `data/` 文件夹。
3. 在右上角选择 GTNH 版本。玩 2.9.0 选 **GTNH 2.9.0**，玩 2.9.1、2.9.2 或 2.9.3 选 **GTNH 2.9.1-2.9.3**。
4. 点击顶栏「示例工程」→「特殊电路专用 NAC」，即可打开上图的独立副本。按 `F` 查看全图，展开「目标配方」查看产物和数量，再点「验证」核对布线与供电。

桌面版可以离线使用。首次启动会在 `%LOCALAPPDATA%\NACRouteStudio\RuntimeCache` 准备运行缓存。便携包中的 `data/` 保存本机设置，默认工程目录是 `data/projects/`。可以在「打开工程 → 选择工程文件夹」中改用自己的目录。

## 快速上手

新建工程后，先在主体控制室旁安装一台装置。端口位置和接线示例见[图解使用说明书](NAC%20Route%20Studio%201.3%20使用说明书.pdf)。

![空白工程。主体控制室周围有 12 个装置槽位。](docs/screenshots/new-project.png)

1. **放置结构。** 点击带「＋」的槽位安装组件。右键组件打开「结构详情」，可查看切片，设置外壳、净化水等适用参数。
2. **放接口。** 右键装置底板的空格，在「增加端口」里选真空输入或真空输出。右键主体控制室的空格，可直接选「原料输入」或「成品回收」。每个输出口最多标记 16 种物品。
3. **开始接线。** 选中接口，点「新建线路」，再点另一端。吸附时会提前显示两端的类型和染色是否匹配。按住 `Ctrl` 点击可加折点，`Backspace` 可撤回本次添加的最后一个折点。默认吸附格心，按住 `Shift` 可自由放置。
4. **指定配方。** 右键加工组件，选「匹配配方」。可单独指定，也可点「全部匹配」选中已配齐固体原料的候选。开启「显示流体」后，组件外侧会区分配方消耗和带黄色圆圈的外接流体。
5. **设置目标并验证。** 展开「目标配方」，添加要生产的电路并输入数量。在「供电与精校」里设置电压、输入功率与能量分配，再点「验证」。点问题旁的「定位」，工作室会关闭报告并在画布上高亮相应线路、接口或组件。修好后再点「验证」，按 `F` 可让图纸适合窗口。

每组都提供**原始、晶体、湿件、生物、光学和特殊电路**六份示例。生物电路示例可查看普通及 SoC 配方，特殊电路示例涵盖皮米、量子、普朗克尺度电路和 MAX 联产所需的特殊元件。

## 切换配方版本

![右上角的 GTNH 版本选择器。2.9.0 单独列出，2.9.1 至 2.9.3 合为一项。](docs/screenshots/recipe-version.png)

| 你的整合包 | 右上角和示例窗口 | 示例目录 |
| --- | --- | --- |
| 2.9.0 | GTNH 2.9.0 | `data/example_projects/2.9.0/` |
| 2.9.1、2.9.2、2.9.3 | GTNH 2.9.1-2.9.3 | `data/example_projects/2.9.1-2.9.3/` |

**为什么只有两项？** 2.9.1 至 2.9.3 的 NAC 配方、机器参数、精校和材质相同，三版共用一套示例。2.9.0 的生物集群用线不同，磁物质框架还可以用八级净化水切割，因此单独列出。

**想指定 2.9.2？** 先选范围，再打开「数据来源与版本」→「具体版本」，选 GTNH-2.9.2。配方、材质和来源会切到 2.9.2，示例窗口仍显示共用范围。首次启动或从 2.9.0 切入该范围时默认读取 2.9.3，重启会沿用上次的具体版本。

合成表、耗材和验证会使用当前版本的配方。工程原有的配方选择随图纸保留。若工程需要当前版本没有的工序，可以切回原版本，或在组件里重新指定当前版本的配方。

## 功能

| 功能 | 用法 |
| --- | --- |
| 原版平面布局 | 按游戏内的布局绘制主体控制室与周围 12 个槽位，提供模块结构预览和切片。 |
| 多层线路 | 使用基面及三层下沉线路，按线路或图层切换显隐。在线路列表用 `Ctrl` 点选多条线路、`Shift` 连选一段。修改已连接线路或端口的颜色时，同一段连接同步改色。 |
| 布线整理 | 对比当前图纸与整理预览，两者共享视角。独立勾选「调整端口位置」和「调整装置位置」。软件按全层视图安排并行通道，检查同层交叉、叠线和同色相邻，根据可用空间选择基面或下沉层。 |
| 配方与物品查询 | 内置四个游戏版本各自的配方和材质。NEI 风格配方卡支持查制作与用途。物品、配方和目标电路等搜索支持汉字、拼音及首字母，例如用 `pmdl` 查找「皮米电路」。 |
| 供电与精校 | 核对供电等级，查看当前精校对耗时、功率和流体等参数的影响，配置组装矩阵与其他加工模块的功率比例。 |
| 验证与耗材 | 按目标核对线路、材料、加工条件和供电。「形成最终配方」可查看每个目标的投料、产出和验证结果，有可合并的生产步骤时还可比较推荐配方。点「定位」可直接在画布上查看问题位置。 |

耗材和供电结果用于设计估算。游戏内的逐刻调度、缓冲存量和随机产出会影响实际运行结果。

## 更新记录

- [v1.3](Updates/v1.3.md) 适配 GTNH 2.9.3，按版本范围共用示例，精简布线界面和工程格式，更新图解手册。
- [v1.2](Updates/v1.2.md) 适配 GTNH 2.9.2，六类示例按游戏版本提供，改进自动排线、配方生成和端口物品标记。
- [v1.1](Updates/v1.1.md) 支持切换 GTNH 2.9.0 和 2.9.1 配方，更新使用说明书。
- [v1.0](Updates/v1.0.md) 首次发布，内置 GTNH 2.9.0 配方。

## 工程保存与恢复

- 从「示例工程」打开的是独立副本，默认保存在 `data/projects/` 或自选工程目录。替换共用示例目录里的 `.nac` 后，范围内三个版本都会读到新模板。
- 从旧版迁移时，先关闭工作室。可从原位置打开自己的工程，或将工程复制到新版的 `data/projects/`。请保留新版的 `data/example_projects/`，自定义过的旧模板可单独另存为工程。
- 从「打开本地工程文件」或资源管理器打开现有 `.nac`，编辑会保存回原文件，包括直接从示例目录打开的文件。按 `Ctrl+S` 保存工程。首次保存创建文件，再次保存时会把上一版留作恢复点。
- 一个 `.nac` 包含图纸、操作历史与恢复点。每个工程最多保留 100 步操作历史，可撤销、重做，也可从「操作历史」跳到指定一步。
- 在「工程备份」中选择恢复点，会生成独立的恢复副本。需要分享工程时，可用「另存为 NAC 工程」保存一份可编辑的 `.nac`。
- 旧版 `.nac.json` 可直接打开。文件关联建立后，可双击 `.nac` 打开。若系统出现应用选择框，选择 **NAC Route Studio**。

## 默认快捷键

| 操作 | 快捷键或手势 |
| --- | --- |
| 平移 / 移动线段 / 从选中端口布线 | 拖动空白处 / 拖动线段 / `R` |
| 鼠标所在位置缩放 / 适合窗口 | 滚轮 / `F` |
| 打开合成表 / 选目标配方 / 打开物品目录 | `B` / `T` / `I` |
| 收藏物品 / 调整收藏顺序 | 悬浮物品后按 `A` / `Shift` + 左键拖动 |
| 添加折点 / 撤回草稿折点 / 自由放置 | `Ctrl` + 点击 / `Backspace` / 按住 `Shift` |
| 撤销 / 重做 | `Ctrl+Z` / `Ctrl+Y` 或 `Ctrl+Shift+Z` |
| 保存工程 | `Ctrl+S` |
| 在画布上取消正在绘制的线路 | `Esc` |

## 反馈与素材来源

提交问题时，请附上软件版本、所选 GTNH 配方版本、操作步骤和相关截图。若问题只在某个工程中出现，也可附上方便公开的 `.nac` 示例。 [GitHub Issues](https://github.com/WarketTian/NACRouteStudio/issues)

- 配方、物品材质和六份示例按 GTNH 版本提供。 [GTNH 2.9.0](https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/releases/tag/2.9.0) · [GTNH 2.9.1](https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/releases/tag/2.9.1) · [GTNH 2.9.2 模组清单](https://github.com/GTNewHorizons/DreamAssemblerXXL/blob/master/releases/manifests/2.9.2.json) · [GTNH 2.9.3 模组清单](https://github.com/GTNewHorizons/DreamAssemblerXXL/blob/master/releases/manifests/2.9.3.json) · [数据来源与第三方许可](THIRD-PARTY.md)
- 名称、结构与部分精校说明参考中文 Wiki 和 GTNH 社区汉化。IC2 冷却液、UU 物质等图标使用整合包对应版本的素材。 [GTNH 中文 Wiki · NAC](https://gtnh.huijiwiki.com/wiki/NAC) · [GTNH 汉化项目](https://github.com/GTNewHorizons/GTNH-Translations)
- 拼音数据和运行时的许可文件在便携包内。pinyin-data 许可见 `app/editor/src/data/pinyin-data-LICENSE.txt`，Electron 与 Chromium 的许可见 `app/runtime`。

## 许可

NAC Route Studio 的原创代码采用 [PolyForm Noncommercial License 1.0.0](https://github.com/WarketTian/NACRouteStudio/blob/main/LICENSE)。可按许可条款非商业使用、修改和再分发。商业用途须另行取得授权。

随附的 GTNH 素材、第三方数据和桌面运行时组件适用各自的许可。相关来源和许可见上节。

Required Notice: Copyright (c) 2026 WarketTian

## English

**NAC Route Studio 1.3** is a Windows x64 portable planner for the **Nanochip Assembly Complex** in **GTNH 2.9.0 through 2.9.3**. Lay out modules and vacuum hatches, route materials on four layers, match recipes, and check power and material requirements before building in-game.

The original NAC Route Studio code is licensed under the [PolyForm Noncommercial License 1.0.0](https://github.com/WarketTian/NACRouteStudio/blob/main/LICENSE). The license permits noncommercial use, modification, and redistribution under its terms. Third-party assets, data, and runtime components retain their respective licenses.

[Windows x64 portable download](https://github.com/WarketTian/NACRouteStudio/releases) · [Illustrated guide (Chinese)](NAC%20Route%20Studio%201.3%20使用说明书.pdf) · [v1.3 release notes (Chinese)](Updates/v1.3.md)

1. Extract **NACRouteStudio-1.3-win-x64.zip** in full and run **NACRouteStudio.exe**. Select **GTNH 2.9.0** or **GTNH 2.9.1-2.9.3** in the top right.
2. Open **示例工程** (Examples) to try a layout. GTNH 2.9.1 through 2.9.3 share six examples because their NAC recipes, machine settings and textures match. The app defaults to 2.9.3. To load a specific release and its sources, use **数据来源与版本** → **具体版本**. The app remembers your choice.
3. In a new project, click a slot marked `+` to install a module. Right-click an empty cell on its baseplate and select **增加端口** to add a vacuum input or output hatch.
4. Create a route from a selected hatch. The preview checks hatch direction and dye compatibility. Use `Ctrl` + click to add bends and `Backspace` to remove the most recent draft bend.
5. Select module recipes, add target circuits and quantities, then configure power and calibration. Run **验证** (Validate). Choose **定位** (Locate) to close the report and highlight the issue on the canvas. After fixing it, run **验证** again. Press `F` on the canvas to fit the drawing to the window.

Open `.nac` or legacy `.nac.json` projects. Press `Ctrl+S` to save. Each subsequent save keeps the previous state as a recovery point. Use **另存为 NAC 工程** (Save as NAC project) to share an editable `.nac` copy with its layout, undo history and recovery points. Opening an example from the menu creates a new project. Opening a file directly saves edits back to that file.

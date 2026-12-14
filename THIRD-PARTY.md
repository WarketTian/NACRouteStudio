# 数据来源与导入

## GTNH 版本

各版均包含 24 种电路成品、256 条控制室转换记录及 5 条外部配方。下表链接分别指向整合包清单、机器源码和配方脚本。

| GTNH | 加工配方 | GT5-Unofficial | NewHorizonsCoreMod |
| --- | ---: | --- | --- |
| [2.9.0](https://github.com/GTNewHorizons/DreamAssemblerXXL/blob/master/releases/manifests/2.9.0.json) | 148 | [5.09.54.265](https://github.com/GTNewHorizons/GT5-Unofficial/tree/5.09.54.265/src/main/java/gregtech/common/tileentities/machines/multi/nanochip) | [2.9.99](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.99/src/main/java/com/dreammaster/scripts/ScriptNanochipRecipes.java) |
| [2.9.1](https://github.com/GTNewHorizons/DreamAssemblerXXL/blob/master/releases/manifests/2.9.1.json) | 147 | [5.09.54.275](https://github.com/GTNewHorizons/GT5-Unofficial/tree/5.09.54.275/src/main/java/gregtech/common/tileentities/machines/multi/nanochip) | [2.9.105](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.105/src/main/java/com/dreammaster/scripts/ScriptNanochipRecipes.java) |
| [2.9.2](https://github.com/GTNewHorizons/DreamAssemblerXXL/blob/master/releases/manifests/2.9.2.json) | 147 | [5.09.54.277](https://github.com/GTNewHorizons/GT5-Unofficial/tree/5.09.54.277/src/main/java/gregtech/common/tileentities/machines/multi/nanochip) | [2.9.106](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.106/src/main/java/com/dreammaster/scripts/ScriptNanochipRecipes.java) |
| [2.9.3](https://github.com/GTNewHorizons/DreamAssemblerXXL/blob/master/releases/manifests/2.9.3.json) | 147 | [5.09.54.279](https://github.com/GTNewHorizons/GT5-Unofficial/tree/5.09.54.279/src/main/java/gregtech/common/tileentities/machines/multi/nanochip) | [2.9.108](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.108/src/main/java/com/dreammaster/scripts/ScriptNanochipRecipes.java) |

[GTNHLib 0.11.60](https://github.com/GTNewHorizons/GTNHLib/tree/0.11.60) · [GTNH 2.9.1 发布记录](https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/releases/tag/2.9.1) · [NAC 中文 Wiki](https://gtnh.huijiwiki.com/wiki/NAC) · [简体中文汉化](https://github.com/GTNewHorizons/GTNH-Translations/tree/4b4adcaf484075686209331d16dafc7eccfdc0a5/zh_CN)

- **GTNH 2.9.1-2.9.3** 共用六份示例。三版的 425 项物品与流体、11 类模块、403 条加工与转换记录、5 条外部配方和 754 个材质文件一致。核对各版 37 份 NAC 机器源文件及电压定义后，结构、倍率、精校和物流规则均一致。
- **GTNH 2.9.0** 单独提供六份示例。生物集群使用 24 个钇钡铜氧合金线轴，后续三版改用 24 个铌钛合金线轴。四版都能用 100 mB 维度偏移超流体切割磁物质框架，只有 2.9.0 还能用 500 mB 八级净化水。

在「数据来源与版本」→「具体版本」中选择 2.9.1、2.9.2 或 2.9.3，可查看各自的来源。默认使用 2.9.3，重启后沿用上次选择。

## 素材与许可

说明书的标题使用 TakWolf 的 [Fusion Pixel Font（缝合像素字体）](https://github.com/TakWolf/fusion-pixel-font)，采用 SIL Open Font License 1.1。PDF 仅嵌入所用字符的字体子集，便携包未单独分发该字体软件。

名称以中文 Wiki、原版简体中文和 GTNH 汉化库为依据。物品和 GUI 纹理来自原版模组资源。结构预览由源码中的方块布局和原版纹理生成，通用纹理按材料颜色着色。GT5-Unofficial 使用 [LGPL-3.0](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/LICENSE.txt)，CoreMod 和汉化库使用 [GPL-3.0](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.99/LICENSE)。

各电路族的精校说明和光学模块的净化水描述参照 [中文 Wiki 校准表](https://gtnh.huijiwiki.com/wiki/NAC#校准效果) 和 [光学优化组织器条目](https://gtnh.huijiwiki.com/wiki/Project:沙盒/条目/多方块结构预备/光学优化组织器)。倍率和阈值与 [GT5U 5.09.54.265 精校源码](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/java/gregtech/common/tileentities/machines/multi/nanochip/util/CircuitCalibration.java#L12-L67) 核对。

- **结构。** 画布以主体中心为原点，向东、向南为正。12 个外圈槽位从右上角顺时针编号，13 个底座合计占地 53 × 53 格。[路由样板](https://gtnh.huijiwiki.com/wiki/指南:纳米芯片组装复合体自动化/原始) · [结构定义](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/java/gregtech/common/tileentities/machines/multi/nanochip/util/AssemblyComplexStructureString.java)
- **拼音。** 搜索支持汉字、首字母和全拼混输。读音表来自 MIT 许可的 pinyin-data v0.15.0。[Not Enough Characters](https://github.com/GTNewHorizons/NotEnoughCharacters) · [PinIn](https://github.com/Towdium/PinIn) · [pinyin-data v0.15.0](https://github.com/mozillazg/pinyin-data/tree/v0.15.0)
- **动画。** 每版有 158 个动画图标，其中 48 个为流体。按游戏资源的 `.png.mcmeta` 读取帧序、时长及插值。部分实时渲染效果采用固定视角的循环图标。[GT5-Unofficial 素材元数据](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/resources/assets/gregtech/textures/items/gt.circuitcomponent/processed/processedwirehypogen.png.mcmeta) · [GTNHLib 星空着色器](https://github.com/GTNewHorizons/GTNHLib/blob/0.11.54/src/main/resources/assets/gtnhlib/shaders/avaritia/universium.frag) · [IC2 原版归档](https://downloads.gtnewhorizons.com/Mods_for_Twitch/industrialcraft-2-2.2.828a-experimental.jar)
- **物品。** 导线和光纤图标按原版几何与纹理绘制。细导线沿用线轴图，螺丝、螺栓按有效区域放大，贴片沿用静态像素图。[导线和线缆的物品栏渲染](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/java/gregtech/api/metatileentity/MetaPipeEntity.java#L151-L175) · [1x 无尽导线注册参数](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.99/src/main/java/com/dreammaster/gthandler/GT_Loader_Wires.java#L41-L66) · [光纤线缆原版实现](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/java/tectech/thing/metaTileEntity/pipe/MTEPipeData.java) · [原版细导线纹理](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/resources/assets/gregtech/textures/items/materialicons/NONE/wireFine.png) · [超时空金属旋转渲染](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/java/gregtech/common/render/items/TranscendentMetalRenderer.java#L141-L173) · [彩色玻璃螺栓动画](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/resources/assets/gregtech/textures/items/materialicons/CUSTOM/chromaticglass/bolt.png.mcmeta)
- **光学优化组织器。** 结构图采用 2.9.0 方块布局和原版连接纹理。[中文 Wiki 的光学优化组织器](https://gtnh.huijiwiki.com/wiki/Project:沙盒/条目/多方块结构预备/光学优化组织器) · [正式版光学结构定义](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.265/src/main/java/gregtech/common/tileentities/machines/multi/nanochip/modules/MTEOpticalOrganizerModule.java#L49-L69) · [网格接口连接纹理](https://github.com/GTNewHorizons/GT5-Unofficial/tree/5.09.54.265/src/main/resources/assets/gregtech/mcpatcher/ctm/blockcasings12/nanochipmeshinterfacecasing) · [玻璃连接纹理](https://github.com/GTNewHorizons/GT5-Unofficial/tree/5.09.54.265/src/main/resources/assets/gregtech/mcpatcher/ctm/blockglass1/nanochipglass) · [Angelica 连接规则](https://github.com/GTNewHorizons/Angelica/blob/2.2.43/src/main/java/com/prupe/mcpatcher/ctm/TileOverride.java)

## 导入 NEI 物品

1. 把游戏设为简体中文，进入存档，清空 NEI 搜索和筛选。
2. 打开 NEI「工具 → 数据存储 → 物品面板」。先导出 CSV，得到 `dumps/itempanel.csv`。保持语言、筛选和排序不变，再导出 16 × 16 PNG 到 `dumps/itempanel_icons`。
3. 在源码根目录打开 PowerShell，替换实例路径和 GTNH 版本。省略 `--icons` 只导入名称和标识。

```powershell
python .\scripts\import_nei_catalog.py 'D:\GTNH\.minecraft\dumps\itempanel.csv' '.\本机物品.json' --version 2.9.3 --icons 'D:\GTNH\.minecraft\dumps\itempanel_icons'
```

在工作室顶栏点「导入游戏数据包」，选择生成的 `本机物品.json`。导入范围是 NEI 面板中的可见物品。软件保留注册名、元数据和 NBT，先按注册名与元数据匹配，再按唯一名称匹配。

如果将大量 PNG 嵌入 JSON 会超过 80 MiB，可在命令末尾加 `--copy-icons`。图标会保存在 `%LOCALAPPDATA%\NAC路由设计工作室\NEI物品图标`。在另一台电脑使用这种数据包时，还需复制这个图标目录。

NEI 导出的是单帧 PNG。匹配内置条目后可继续使用动画图标。其他模组的动画可带 `--animated-icons "APNG目录"` 导入，沿用 NEI 文件名，扩展名为 `.png`。[2.9.0 导出源码](https://github.com/GTNewHorizons/NotEnoughItems/blob/2.8.171-GTNH/src/main/java/codechicken/nei/config/ItemPanelDumper.java) · [2.9.1 导出源码](https://github.com/GTNewHorizons/NotEnoughItems/blob/2.8.175-GTNH/src/main/java/codechicken/nei/config/ItemPanelDumper.java)

## 扩展数据

应用接受 UTF-8 JSON，可包含 `items`、`recipes`、`modules` 和 `circuits`。已导入的数据包会叠加到当前选择的内置版本。相同 `id` 的记录以导入字段为准，`circuits` 内填写成品物品 ID。物品数量用个数表示，流体用 mB，配方耗时用 tick，功率用 EU/t。

物品字段为 `id`、`name`、`kind`、`icon`。`kind` 为 `item` 或 `fluid`。`icon` 和可选的 `animatedIcon` 支持应用本地路径或 `data:image/png;base64,` 数据地址，后者可指向 APNG。模块字段为 `id`、`name`、`icon`、`dimensions`，尺寸顺序为宽、高、深。模块可用 `illustration` 提供高清结构图，`wikiImage` 和 `wikiImageSource` 可记录 Wiki 图片与来源。

配方字段为 `id`、`module`、`inputs`、`outputs`、`eu` 和 `ticks`。输入和输出元素包含 `item` 和 `amount`。`alternatives` 用于标记同一输入位置可替代的材料，`continuous` 用于标记按运行计量的流体。`waterTier`、`boardFluidTier`、`casingTier`、`calibration` 和 `alternateOutputs` 记录 NAC 特有的配方条件和产出。

`itempanel.csv` 只提供物品目录。额外配方可从客户端采集后转换为上述格式。[NEI 配方导出器](https://github.com/Hermanoid/NotEnoughRecipeDumps)

## 重建数据

在源码根目录运行以下命令。需要 Python 3.10 或更新版本及 Node.js。首次运行会下载固定版本的源码归档。

```powershell
python -m pip install Pillow
python .\scripts\build_nac_data.py --version 2.9.0
python .\scripts\build_nac_data.py --version 2.9.1
python .\scripts\build_nac_data.py --version 2.9.2
python .\scripts\build_nac_data.py --version 2.9.3
node .\scripts\build_examples.mjs
```

`public/data/versions/index.json` 指定版本列表和默认版本。各版目录中的 `catalog.json` 保存物品、配方与来源，`assets/` 保存材质。

导入脚本核对正式模组清单，将前一发行版与 NAC 数据的 SHA-256 写入 `compatibility`。比较范围包括目录数据、材质内容、配方脚本、机器逻辑和电压定义。只合并发行顺序连续且校验值一致的正式版本。

新增版本时，在 `build_nac_data.py` 补充上游源码标签，使目录名、`catalog.json` 的 `version` 和索引中的 `versions` 一致。生成分组示例后，用组内每个版本分别检查目标、配方和供电。

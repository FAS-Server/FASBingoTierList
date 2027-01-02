# FASBingoTierList

本项目根据 [Youmiel/BingoItemGrading](https://github.com/Youmiel/BingoItemGrading) 的评分，为 [FAS-Server/FASBingoWorldgen](https://github.com/FAS-Server/FASBingoWorldgen) 生成物品难度分级表，并以 [Yet Another Minecraft Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo) 使用的 `*.tierlist.json` 格式导出。本项目只整理物品目标，不包含 `challenge` 和 `advancements`。

## 构建产物

每个受支持的 Minecraft 版本都有独立目录。只有当该版本新增物品或新的获取路线时才会创建新目录；同一版本内更新评分时，现有构建产物会原地覆盖：

```text
<mc_ver>/
  FASBingoTierList_<mc_ver>.full.tierlist.json
  FASBingoTierList_<mc_ver>.full.csv
  FASBingoTierList_<mc_ver>.simplified.tierlist.json
  FASBingoTierList_<mc_ver>.simplified.csv
  meta.json
  presets.json
  tags/
    in_overworld.json
    in_the_nether.json
    in_the_end.json
    needs_silk_touch.json
    tedious.json
  datapack/
    pack.mcmeta
    data/
      fasbingo_tierlist/
        yet-another-minecraft-bingo/
          objectives/
            one_of_*.json
```

- `full.tierlist.json`：Yet Another Minecraft Bingo 的完整物品列表，保留形态变体，不合并任何物品族，只将共享来源的地图组合并为 `fasbingo_tierlist:one_of_*` 目标。
- `simplified.tierlist.json`：Yet Another Minecraft Bingo 的简化物品列表，移除形态变体，并将同物品族、同难度等级的目标与共享来源的地图组合并为本项目的 `fasbingo_tierlist:one_of_*` 目标。
- 两份 `.csv` 文件：供人工检查，含 `feasible_dimension` 与 `route_dimension` 列。
- `meta.json`：记录各 tier list 的 `band_counts`、`one_of` 类型与 `tedious` 判据阈值。
- `presets.json`：用于模组配置的 `itemFilterPresets` 和 `difficultyPresets` 配置块，已根据导出的分级表调整。
- `datapack/`：定义 `fasbingo_tierlist:one_of_*` 目标的数据包，两份 tier list 和 `tags/` 中的目标条目都会引用这些目标。

## 安装

1. 将所需的 `*.tierlist.json` 文件复制到 `config/yet-another-minecraft-bingo/tierlists/`。
2. 将 `tags/*.json` 复制到 `config/yet-another-minecraft-bingo/tags/`。同名标签会覆盖模组内置标签。
3. 将 `datapack/` 文件夹复制到 `<world>/datapacks/`，并确保数据包已启用。它定义了两份 tier list 使用的 `fasbingo_tierlist:one_of_*` 目标。
4. 将 `presets.json` 中的 `itemFilterPresets` 和 `difficultyPresets` 配置块合并到 `config/yet-another-minecraft-bingo/config.json`。
5. 在 `config/yet-another-minecraft-bingo/game-options.json` 和 `config/yet-another-minecraft-bingo/game-options-default.json` 的 `cards` 数组中，找到每张卡片的 `itemFilter` 字段：
   - 完整物品池填写：

     ```json
     "itemFilter": "+FASBingoTierList_<mc_ver>.full -tedious -unobtainable"
     ```

   - 简化物品池填写：

     ```json
     "itemFilter": "+FASBingoTierList_<mc_ver>.simplified -tedious -unobtainable"
     ```

   若不需要更改重置行为，只修改 `game-options.json` 即可。

修改这些配置后需重启游戏或重新加载模组数据。请保留 `presets.json` 提供的 preset key 与条目顺序。Filter key 不得复用模组内置的 preset id；例如配置里名为 `simplified` 的 preset 永远会被模组内置数据覆盖。请保留模组内置的 preset 和 tier list。

用 `+<tierlist_name>` 选择单一 tier list 时，无需额外添加 `-challenge -advancements`；若要保留模组默认排除项，在参数末尾追加 `-tedious -unobtainable`。

## 对 Yet Another Minecraft Bingo 的改动

本仓库为 Yet Another Minecraft Bingo 增加 FAS 专用的筛选预设、难度分布、维度标签、派生的 `tedious` 标签，以及简化 tier list 所需的目标。

### 筛选预设

- `everything`：提供排除 `tedious` 与 `unobtainable` 目标的基础筛选。
- `full_tierlist`：选择完整 FAS tier list，并排除 `tedious` 与 `unobtainable` 目标。
- `simplified_tierlist`：选择简化 FAS tier list，并排除 `tedious` 与 `unobtainable` 目标。
- `overworld_tierlist`：选择完整 FAS tier list，同时排除 `in_the_nether` 与 `in_the_end`，以及 `tedious` 与 `unobtainable` 目标。

请保留 `presets.json` 中的顺序：筛选面板按此顺序显示 preset，难度面板只显示前四个条目。

若只需要主世界卡片，用 `-in_the_nether -in_the_end` 排除维度比用 `+in_overworld` 作包含筛选更合适。单独的包含筛选不会选中任何 tier list，模组会退回内置列表，FAS 的难度等级分配随之丢失；把它与 tier list include 并用则会合并两份列表，而不是按维度筛选。

### 难度预设

- `easy`、`medium`、`hard` 和 `extreme` 在 `S`、`A`、`B`、`C`、`D` 难度等级上提供逐级更难的分布。
- `impossible` 和 `all_s` 提供刻意设计的极端分布。
- `impossible` 和 `all_s` 不在大厅难度面板显示，可通过 `/bingo options difficulty <name>` 选择。
- `all_s` 的全部格子都从 `S` 等级抽取。`S` 等级的物品池足以填满 25 格卡片。

### 维度与精准采集标签

- `in_overworld`、`in_the_nether` 和 `in_the_end` 描述物品推荐所在的维度。
- `needs_silk_touch` 标识需要精准采集才能获得的目标。
- `tedious` 标识重复性的枯燥目标。
- 这些标签可直接用于筛选表达式或筛选 preset。

### 枯燥目标

`tedious` 由 BingoItemGrading 评分表的推荐路线依赖闭包、路线前缀与细档派生，并非照搬模组内置名单。细档是五个难度等级背后的整数级别，`meta.json` 记录了范围：`D` = 细档 1–4、`C` = 5–6、`B` = 7–8、`A` = 9–10、`S` = 11 及以上。下列判据的阈值均为细档数值，记录在 `meta.json` 的 `tedious` 中。

- 等待：依赖闭包中包含 `oxidize` 动作，无细档门槛（含以氧化态方块为原料的涂蜡变种）。
- 不祥宝库：依赖闭包中包含 `loot:trial_chambers:reward_ominous`。
- 考古搜索：路线前缀为 `brush`，且所属结构的行程成本达到细档 10 的下界。
- 精准采集：推荐路线用到精准采集，且细档不低于 11。
- 盔甲纹饰模板与旗帜图案：细档不低于 13。
- 音乐唱片：细档不低于 12，`roam` 路线豁免。
- 生长类：路线前缀为 `grow`、`plant`、`dig`，且细档不低于 11。

成员全部枯燥的 `one_of` 目标也会写入 `tedious`。

### `one_of_*` 目标

- 物品族目标只被简化 tier list 使用：同族、同难度等级；跨等级的概念族按等级分桶，每桶至少两件成员才建为目标。
- 共享来源的地图目标被两份 tier list 使用：`fasbingo_tierlist:one_of_cartographer_map` 合并制图师出售的地图，`fasbingo_tierlist:one_of_abandoned_camp_map` 合并废弃营地里找到的地图。
- 成本按抽取事件计算：当多个成员来自同一次抽取事件（同一张单池战利品表，如考古刷取的陶片目标 `one_of_pottery_sherd_a` / `one_of_pottery_sherd_s`；同一个村民等级报价池，如制图师地图；或一趟同时产出多个成员的动作，如废弃营地地图）时，固定开销只付一次，各成员的概率在这次抽取内相加，并按求出的成本重算细档。没有对应抽取事件的目标按最便宜成员计价。
- 目标 ID 与成员列表始终与同一 Minecraft 版本生成的 tier list 构建产物保持一致。

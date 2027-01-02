# FASBingoTierList

本项目根据 [Youmiel/BingoItemGrading](https://github.com/Youmiel/BingoItemGrading) 的评分，为 [FAS-Server/FASBingoWorldgen](https://github.com/FAS-Server/FASBingoWorldgen) 生成物品难度分级表，并以 [Yet Another Minecraft Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo) 使用的 `*.tierlist.json` 格式导出。项目只整理物品目标，不包含 `challenge` 和 `advancements`。

## 构建产物

每个目标 Minecraft 版本都有独立目录。只有当该版本新增物品或进度路线时才会创建新目录；同一版本内更新评分时，现有构建产物会原地覆盖：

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

- `full.tierlist.json`：Yet Another Minecraft Bingo 的完整物品列表，保留形态变体，不合并物品族，只将共享来源的地图组合并为 `fasbingo_tierlist:one_of_*` 目标。
- `simplified.tierlist.json`：简化物品列表，移除形态变体，并将同难度、同物品族的兼容成员与共享来源的地图组合并为本项目的 `fasbingo_tierlist:one_of_*` 目标。
- 两份 `.csv` 文件：用于人工检查，包含可到达维度和推荐维度列。
- `meta.json`：记录评分标准、输入指纹、各难度等级中的物品数量、`one_of` 类型与 `tedious` 判据阈值。
- `presets.json`：用于模组配置的 `itemFilterPresets` 和 `difficultyPresets` 配置块，已根据导出的分级表调整。
- `tags/`：推荐维度标签、精准采集标签与枯燥目标标签 `tedious`。
- `datapack/`：定义 `fasbingo_tierlist:one_of_*` 目标的数据包；两份分级表和标签都会引用这些目标。目标 ID 和成员列表由分级表统一生成。完整分级表只引用共享来源的地图目标，物品族目标只被简化分级表引用。

## 安装

1. 将所需的 `*.tierlist.json` 文件复制到 `config/yet-another-minecraft-bingo/tierlists/`。
2. 将 `tags/*.json` 复制到 `config/yet-another-minecraft-bingo/tags/`。相同名称的标签会覆盖模组内置标签。
3. 将 `datapack/` 文件夹复制到 `<world>/datapacks/`，也可以压缩为 zip 后复制到该目录，并确保数据包已启用。它定义了两份 tier list 使用的 `fasbingo_tierlist:one_of_*` 目标。
4. 将 `presets.json` 中的 `itemFilterPresets` 和 `difficultyPresets` 配置块合并到 `config/yet-another-minecraft-bingo/config.json`。
5. 在 `config/yet-another-minecraft-bingo/game-options.json` 和 `config/yet-another-minecraft-bingo/game-options-default.json` 的 `cards` 数组中找到每张卡片的 `itemFilter` 字段：
   - 完整物品池填写：

     ```json
     "itemFilter": "+FASBingoTierList_<mc_ver>.full -tedious -unobtainable"
     ```

   - 简化物品池填写：

     ```json
     "itemFilter": "+FASBingoTierList_<mc_ver>.simplified -tedious -unobtainable"
     ```

   `game-options.json` 控制当前配置，`game-options-default.json` 控制重置后的默认配置；若不需要重置为完整列表，可以只修改前者。

这些配置只从 `config/` 读取；修改后需要重启游戏或重新加载模组数据。请保留 `presets.json` 提供的 preset key 和文件顺序，不要使用内置的 `full` 或 `simplified` filter key，并保留模组内置的 preset 和 tier list。

选择单一 tier list 时，例如使用 `+<tierlist_name>`，不需要额外添加 `-challenge -advancements`。若要保留模组默认排除项，可在参数末尾追加 `-tedious -unobtainable`。

## 对 Yet Another Minecraft Bingo 的改变

本仓库为 Yet Another Minecraft Bingo 增加 FAS 专用物品池、筛选 preset、难度分布、维度标签，以及简化 tier list 所需的目标。它不会替换模组的内置 preset 或 tier list。

### 物品池

- 完整 tier list 保留形态变体和独立物品条目，只将共享来源的地图组合并为 `one_of` 目标。
- 简化 tier list 移除形态变体，并将同难度、同物品族的兼容成员与共享来源的地图组合并为 `fasbingo_tierlist:one_of_*` 目标。
- 两份 tier list 都排除 `challenge` 和 `advancements`。
- `.csv` 文件提供人工检查所需的可到达维度和推荐维度等详细信息。

### 筛选预设

- `everything`：提供排除 `tedious` 和 `unobtainable` 目标的基础筛选。
- `full_tierlist`：选择完整 FAS tier list，并排除 `tedious` 和 `unobtainable` 目标。
- `simplified_tierlist`：选择简化 FAS tier list，并排除 `tedious` 和 `unobtainable` 目标。
- `overworld_tierlist`：选择完整 FAS tier list，同时排除 Nether 和 End 目标。

大厅优先显示配置 preset，再显示模组 jar 中的内置 preset。请保留 `presets.json` 中的顺序，因为大厅筛选器和难度面板只会显示每页的前几个条目。

若只需要主世界卡片，使用 `-in_the_nether -in_the_end` 排除维度比使用 `+in_overworld` 作为包含筛选更合适。单独使用包含筛选时，可能无法保留 FAS tier list 的难度等级分配，并会与模组内置 tier list 合并。

### 难度预设

- `easy`、`medium`、`hard` 和 `extreme` 在 S、A、B、C、D 等难度等级之间提供递进的更高难度分布。
- `impossible` 和 `all_s` 提供刻意设计的极端分布。
- 每个 preset 都代表一张包含 25 个格子的卡片，各难度数量之和均为 25。
- 大厅难度面板只显示前四个 preset。可通过 `/bingo options difficulty <name>` 选择 `impossible` 或 `all_s`。
- 可通过 `/bingo options difficulty <S> <A> <B> <C> <D>` 直接应用自定义分布。
- `all_s` 会从 S 难度等级抽取所有格子。S 难度物品池已考虑模组应用目标和分组限制后的容量，足以填满 25 格卡片。

### 维度和精准采集标签

- `in_overworld`、`in_the_nether` 和 `in_the_end` 描述物品推荐所在的维度。
- `needs_silk_touch` 标识需要精准采集才能获得的目标。
- `tedious` 标识消耗重复劳动的枯燥目标，涵盖下列判据；它会覆盖模组内置的 `tedious` 标签。
- 相同名称的标签会覆盖模组内置标签，可直接用于筛选表达式或筛选 preset。

### 枯燥目标

`tedious` 由评分表的推荐路线依赖闭包、路线前缀与细档派生，不抄模组内置名单，阈值用细档整数（`meta.json` 的 `tedious` 记录）：

- 等待：依赖闭包含 `oxidize` 动作，无档位门槛（含以氧化态为原料的涂蜡变种）。
- 不祥宝库：依赖闭包含 `loot:trial_chambers:reward_ominous`。
- 考古搜索：路线前缀 `brush` 且所属结构的旅行成本达到第 10 档下界。
- 精准采集：推荐路线用到精准采集且 `tier` 不低于 11。
- 盔甲纹饰模板与旗帜图案：`tier` 不低于 13。
- 音乐唱片：`tier` 不低于 12，`roam` 路线豁免。
- 生长类：路线前缀 `grow`、`plant`、`dig` 且 `tier` 不低于 11。

成员全是枯燥物品的 `one_of` 目标也写进 `tedious`。

### 简化目标

- 数据包定义两份 tier list 和对应标签所引用的 `one_of_*` 目标。
- 物品族目标只用于简化 tier list：同族、同难度；跨难度的概念族按难度分桶，每桶至少两件才成目标。
- 共享来源的地图目标用于两份 tier list：`fasbingo_tierlist:one_of_cartographer_map` 合并制图师出售的地图，`fasbingo_tierlist:one_of_abandoned_camp_map` 合并废弃营地的地图。
- 成本从「一次抽取」算：成员来自同一次抽取事件时（同一张单池战利品表，如考古刷的 `one_of_pottery_sherd_a` / `one_of_pottery_sherd_s`；同一个村民等级报价池，如制图师地图；或一趟同时产出多个成员的动作，如废弃营地地图），固定开销只付一次、概率在边际相加，并按求出的成本重算难度档；没有命中抽取事件的目标成本取最便宜成员。
- 对于每个目标 Minecraft 版本，生成的目标 ID 和成员列表始终与 tier list 构建产物保持一致。

# FASBingoTierList

Item difficulty tier lists for [FAS-Server/FASBingoWorldgen](https://github.com/FAS-Server/FASBingoWorldgen), exported from [Youmiel/BingoItemGrading](https://github.com/Youmiel/BingoItemGrading) scores in the `*.tierlist.json` format used by [Yet Another Minecraft Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo). This project sorts item objectives only and excludes `challenge` and `advancements`.

## Artifacts

Each target Minecraft version has its own directory. A new directory is created only when that version introduces new items or new acquisition routes; score updates within the same version overwrite the existing artifacts in place:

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

- `full.tierlist.json`: Full item list for Yet Another Minecraft Bingo, preserving shape variants. It collapses no family groups and only collapses the shared-source map groups into `fasbingo_tierlist:one_of_*` objectives.
- `simplified.tierlist.json`: Simplified item list for Yet Another Minecraft Bingo, removing shape variants and collapsing same-family, same-band objectives and the shared-source map groups into our own `fasbingo_tierlist:one_of_*` objectives.
- Both `.csv` files: For manual review, including the `feasible_dimension` and `route_dimension` columns.
- `meta.json`: Records the `band_counts` of each tier list, the `one_of` kinds, and the `tedious` rule thresholds.
- `presets.json`: The `itemFilterPresets` and `difficultyPresets` blocks for the mod configuration, tuned against the exported lists.
- `datapack/`: Data pack defining the `fasbingo_tierlist:one_of_*` objectives referenced by both tier lists and by objective entries in `tags/`.

## Installation

1. Copy the desired `*.tierlist.json` file(s) into `config/yet-another-minecraft-bingo/tierlists/`.
2. Copy `tags/*.json` into `config/yet-another-minecraft-bingo/tags/`. Tags with the same name override the mod's built-in tags.
3. Copy the `datapack/` folder into `<world>/datapacks/` and make sure it is enabled. It defines the `fasbingo_tierlist:one_of_*` objectives used by both tier lists.
4. Merge the `itemFilterPresets` and `difficultyPresets` blocks from `presets.json` into `config/yet-another-minecraft-bingo/config.json`.
5. In `config/yet-another-minecraft-bingo/game-options.json` and `config/yet-another-minecraft-bingo/game-options-default.json`, find the `itemFilter` field in each entry of the `cards` array:
   - For the full item pool, set:

     ```json
     "itemFilter": "+FASBingoTierList_<mc_ver>.full -tedious -unobtainable"
     ```

   - For the simplified item pool, set:

     ```json
     "itemFilter": "+FASBingoTierList_<mc_ver>.simplified -tedious -unobtainable"
     ```

   If reset behavior does not need to be changed, only edit `game-options.json`.

After editing these configurations, restart the game or reload the mod data. Keep the preset keys and entry order provided by `presets.json`. Filter keys must not reuse the mod's built-in preset ids; for example, a config preset named `simplified` is always overridden by the mod's built-in data. The mod's built-in presets and tier lists should remain in place.

When selecting a single tier list with `+<tierlist_name>`, there is no need to add `-challenge -advancements`; to keep the mod's default exclusions, append `-tedious -unobtainable` to the parameter.

## Changes to Yet Another Minecraft Bingo

This repository adds FAS-specific filter presets, difficulty distributions, dimension tags, the derived `tedious` tag, and the objectives required by simplified tier lists.

### Filter Presets

- `everything` provides the base exclusions for `tedious` and `unobtainable` objectives.
- `full_tierlist` selects the full FAS tier list and excludes `tedious` and `unobtainable` objectives.
- `simplified_tierlist` selects the simplified FAS tier list and excludes `tedious` and `unobtainable` objectives.
- `overworld_tierlist` selects the full FAS tier list while excluding `in_the_nether` and `in_the_end`, as well as `tedious` and `unobtainable` objectives.

Preserve the order in `presets.json`: the filter panel shows the presets in this order, and the difficulty panel shows only the first four entries.

For an overworld-only card, excluding `in_the_nether` and `in_the_end` is preferable to adding `+in_overworld` as an include filter. An include filter alone does not select a tier list, so the mod falls back to its built-in lists and the FAS band assignment is lost; adding it alongside a tier-list include would merge both lists rather than filter by dimension.

### Difficulty Presets

- `easy`, `medium`, `hard`, and `extreme` provide progressively more demanding distributions across the `S`, `A`, `B`, `C`, and `D` bands.
- `impossible` and `all_s` provide intentionally extreme distributions.
- `impossible` and `all_s` are not shown in the lobby difficulty panel; select them with `/bingo options difficulty <name>`.
- `all_s` draws every tile from the `S` band. The `S` pool is large enough to fill a 25-tile card.

### Dimension and Silk Touch Tags

- `in_overworld`, `in_the_nether`, and `in_the_end` describe the recommended dimensions for items.
- `needs_silk_touch` identifies objectives that require Silk Touch.
- `tedious` identifies repetitive objectives.
- These tags can be used directly in filter expressions or filter presets.

### Tedious Objectives

`tedious` is derived from the recommended-route dependency closure, route prefixes, and tiers of the BingoItemGrading score table instead of copying the mod's built-in list. Tiers are the fine-grained difficulty levels behind the five bands; `meta.json` records the ranges: `D` = tiers 1–4, `C` = 5–6, `B` = 7–8, `A` = 9–10, `S` = 11 and above. All thresholds below are tier numbers and are recorded in `meta.json` under `tedious`.

- Waiting: the dependency closure contains an `oxidize` action, no tier threshold (this includes waxed variants whose ingredient is an oxidized block).
- Ominous vault: the dependency closure contains `loot:trial_chambers:reward_ominous`.
- Archaeology search: route prefix `brush` with a structure travel cost reaching the lower bound of tier 10.
- Silk Touch: the recommended route uses Silk Touch and `tier` is at least 11.
- Armor trim templates and banner patterns: `tier` at least 13.
- Music discs: `tier` at least 12, `roam` routes excluded.
- Growth: route prefixes `grow`, `plant`, `dig` with `tier` at least 11.

Objective ids whose members are all tedious are written into `tedious` as well.

### The `one_of_*` Objectives

- Family objectives are used by the simplified tier list only: same family, same band; cross-band concept families are split by band and need at least two members per bucket.
- Shared-source map objectives are used by both tier lists: `fasbingo_tierlist:one_of_cartographer_map` for the maps sold by cartographers and `fasbingo_tierlist:one_of_abandoned_camp_map` for the maps found in abandoned camps.
- Costs are computed from the draw event: when members come from the same draw event (one simple single-pool loot table, e.g. the archaeology sherd objectives `one_of_pottery_sherd_a` / `one_of_pottery_sherd_s`; one villager-level offer pool, e.g. the cartographer maps; or one action that yields several members, e.g. the abandoned camp maps), fixed costs are paid once, the member probabilities add up within that draw, and the tier is recomputed from that cost. Objectives with no matching draw event are costed at the cheapest member.
- Objective IDs and member lists always match the tier-list artifacts generated for the same Minecraft version.

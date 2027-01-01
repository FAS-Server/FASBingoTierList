# FASBingoTierList

Item difficulty tier lists for [FAS-Server/FASBingoWorldgen](https://github.com/FAS-Server/FASBingoWorldgen), exported from [Youmiel/BingoItemGrading](https://github.com/Youmiel/BingoItemGrading) scores in the `*.tierlist.json` format used by [Yet Another Minecraft Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo). This project sorts item objectives only and excludes `challenge` and `advancements`.

## Artifacts

Each target Minecraft version has its own directory. A new directory is created only when that version introduces new items or progression routes; score updates within the same version overwrite the existing artifacts in place:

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
  datapack/
    pack.mcmeta
    data/
      fasbingo_tierlist/
        yet-another-minecraft-bingo/
          objectives/
            one_of_*.json
```

- `full.tierlist.json`: Full item list for Yet Another Minecraft Bingo, preserving shape variants without collapsing `one_of` groups.
- `simplified.tierlist.json`: Simplified item list for Yet Another Minecraft Bingo, removing shape variants and collapsing same-family, same-band objectives into our own `fasbingo_tierlist:one_of_*` objectives.
- Both `.csv` files: For manual review, including columns for reachable dimensions and recommended dimensions.
- `meta.json`: Records scoring criteria, input fingerprints, and item counts for each difficulty tier.
- `presets.json`: The `itemFilterPresets` and `difficultyPresets` blocks for the mod configuration, tuned against the exported lists.
- `tags/`: Recommended dimension tags and Silk Touch tags.
- `datapack/`: Data pack defining the `fasbingo_tierlist:one_of_*` objectives referenced by `simplified.tierlist.json` (and by objective entries in `tags/`); the ids and member lists are generated together with the tier list. `full.tierlist.json` does not reference these objectives.

## Installation

1. Copy the desired `*.tierlist.json` file(s) into `config/yet-another-minecraft-bingo/tierlists/`.
2. Copy `tags/*.json` into `config/yet-another-minecraft-bingo/tags/`. Tags with the same name override the mod's built-in tags.
3. Copy the `datapack/` folder into `<world>/datapacks/` (or zip it and copy the archive) and make sure it is enabled. It defines the `fasbingo_tierlist:one_of_*` objectives used by `simplified.tierlist.json`.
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

   `game-options.json` controls the current configuration, while `game-options-default.json` controls the configuration restored after a reset. If reset behavior does not need to be changed, only edit `game-options.json`.

These configurations are read only from `config/`, so you need to restart the game or reload the mod data after editing them. Keep the preset keys and file order provided by `presets.json`. Filter keys must not be `full` or `simplified`, and the mod's built-in presets and tier lists should remain in place.

When selecting a single tier list with `+<tierlist_name>`, there is no need to add `-challenge -advancements`; to keep the mod's default exclusions, append `-tedious -unobtainable` to the parameter.

## Changes to Yet Another Minecraft Bingo

This repository adds FAS-specific item pools, filter presets, difficulty distributions, dimension tags, and the objectives required by simplified tier lists. It does not replace the mod's built-in presets or tier lists.

### Item Pools

- The full tier list preserves shape variants and individual item entries.
- The simplified tier list removes shape variants and combines compatible family members in the same difficulty band into `fasbingo_tierlist:one_of_*` objectives.
- Both tier lists exclude challenge objectives and advancements.
- The CSV files provide manual-review detail, including reachable dimensions and recommended dimensions.

### Filter Presets

- `everything` provides the base exclusions for tedious and unobtainable objectives.
- `full_tierlist` selects the full FAS tier list and excludes tedious and unobtainable objectives.
- `simplified_tierlist` selects the simplified FAS tier list and excludes tedious and unobtainable objectives.
- `overworld_tierlist` selects the full FAS tier list while excluding Nether and End objectives.

The lobby lists config presets before built-in presets. Preserve the order in `presets.json`, because the lobby difficulty and filter panels display only the first entries of each page.

For an overworld-only card, excluding `in_the_nether` and `in_the_end` is preferable to adding `+in_overworld` as an include filter. An include filter alone does not preserve the FAS tier-list band assignment when it is combined with the mod's built-in lists.

### Difficulty Presets

- `easy`, `medium`, `hard`, and `extreme` provide progressively more demanding distributions across the S, A, B, C, and D bands.
- `impossible` and `all_s` provide intentionally extreme distributions.
- Each preset is a distribution of 25 tiles. All presets sum to 25.
- The lobby difficulty panel shows the first four presets. Select `impossible` or `all_s` with `/bingo options difficulty <name>`.
- A custom distribution can be applied directly with `/bingo options difficulty <S> <A> <B> <C> <D>`.
- `all_s` draws every tile from the S band. The S pool is designed to support a 25-tile card after the mod applies objective and group restrictions.

### Dimension and Silk Touch Tags

- `in_overworld`, `in_the_nether`, and `in_the_end` describe the recommended dimensions for items.
- `needs_silk_touch` identifies objectives that require Silk Touch.
- These tags override the mod's built-in tags with the same names and can be used directly in filter expressions or filter presets.

### Simplified Objectives

- The data pack defines the `one_of_*` objectives referenced by the simplified tier list and matching tags.
- The full tier list does not use these objectives.
- Generated objective IDs and member lists stay coordinated with the tier-list artifacts for the target Minecraft version.

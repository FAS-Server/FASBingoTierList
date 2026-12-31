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
4. Merge the `itemFilterPresets` and `difficultyPresets` blocks from `presets.json` into `config/yet-another-minecraft-bingo/config.json`. Filter preset keys must not be `full` or `simplified`: the mod's built-in `filters.json` already defines `simplified` and its data preset overrides a config preset with the same id.
5. Set the default card filter in `cards[].itemFilter` of `config/yet-another-minecraft-bingo/game-options.json` (and `game-options-default.json` for resets): `+FASBingoTierList_<mc_ver>.full -tedious -unobtainable` for the full item pool, or `+FASBingoTierList_<mc_ver>.simplified -tedious -unobtainable` for the simplified item pool.

These configurations are read only from `config/`, so you need to restart the game or reload the mod data after editing them. When selecting a single tier list with `+<tierlist_name>`, there is no need to add `-challenge -advancements`; to keep the mod's default exclusions, append `-tedious -unobtainable` to the parameter.

The mod's built-in presets (`items`, `in_overworld`, `advancements`, `simplified`) and their tier lists are left untouched and remain available; keep the built-in `tierlists/*.tierlist.json` files. Our own presets use different ids so they do not override the built-in `simplified` preset.

## Presets

`presets.json` holds the `itemFilterPresets` and `difficultyPresets` blocks tuned against these tier lists. The mod reads them from `config/`, normalizes the filter tokens, and writes the file back without its hand-written comments.

### Filter presets

- The lobby filter panel lists the config presets first in file order, then the mod's built-in presets from the jar, 4 entries per page, so the 4 config presets fill page 1 and the built-ins fill page 2.
- `overworld_tierlist` restricts the list by excluding `in_the_nether` and `in_the_end` instead of including `in_overworld`: `+<name>` is a union whitelist, so `+FASBingoTierList_<mc_ver>.full +in_overworld` includes the whole list, while `+in_overworld` alone leaves `hasIncludeList` false and merges every built-in tier list, dropping the band assignment.
- With `-tedious -unobtainable` the full pool holds 1281 items and the overworld pool 1138: S 66 to 27, A 152 to 57, B 398 to 389, C 510 and D 155 unchanged.

### Difficulty presets

- Each value is `[S, A, B, C, D]` and must sum to 25.
- The lobby difficulty panel shows only the first 4 keys of `difficultyPresets`, so `impossible` and `all_s` are selectable only through `/bingo options difficulty <name>`. Any distribution can be applied directly with `/bingo options difficulty <S> <A> <B> <C> <D>`.
- `all_s` draws every tile from S. After group exclusivity the S pools still hold 57 items, and 27 and 28 items with `overworld_tierlist`, so a 25-tile card always fills.
- The figures below come from a card-draw simulation over the full list with the mod's draw rules; `clean` is the share of cards with a line whose most expensive tile costs at most 39 TU, which is the C band ceiling.
  - `easy` `[0, 0, 9, 10, 6]`: clean 0.73, median bottleneck 33 TU.
  - `medium` `[0, 0, 11, 12, 2]`: clean 0.41, median bottleneck 43 TU.
  - `hard` `[0, 4, 9, 12, 0]`: clean 0.19, median bottleneck 53 TU.
  - `extreme` `[2, 8, 5, 10, 0]`: clean 0.06, median bottleneck 119 TU.
  - `impossible` `[5, 7, 6, 5, 2]`: clean 0.01, median bottleneck 165 TU.
  - `all_s` `[25, 0, 0, 0, 0]`: clean 0.00, median bottleneck 1224 TU.

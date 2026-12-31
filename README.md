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
- `tags/`: Recommended dimension tags and Silk Touch tags.
- `datapack/`: Data pack defining the `fasbingo_tierlist:one_of_*` objectives referenced by `simplified.tierlist.json` (and by objective entries in `tags/`); the ids and member lists are generated together with the tier list. `full.tierlist.json` does not reference these objectives.

## Installation

1. Copy the desired `*.tierlist.json` file(s) into `config/yet-another-minecraft-bingo/tierlists/`.
2. Copy `tags/*.json` into `config/yet-another-minecraft-bingo/tags/`. Tags with the same name override the mod's built-in tags.
3. Copy the `datapack/` folder into `<world>/datapacks/` (or zip it and copy the archive) and make sure it is enabled. It defines the `fasbingo_tierlist:one_of_*` objectives used by `simplified.tierlist.json`.
4. Add preset filters to `itemFilterPresets` in `config/yet-another-minecraft-bingo/config.json`, for example:
   - `"full_tierlist": "+FASBingoTierList_<mc_ver>.full -tedious -unobtainable"`
   - `"simplified_tierlist": "+FASBingoTierList_<mc_ver>.simplified -tedious -unobtainable"`

   The preset keys must not be `full` or `simplified`: the mod's built-in `filters.json` already defines `simplified` (and other preset ids) and its data preset overrides a config preset with the same id.
5. Set the default card filter in `cards[].itemFilter` of `config/yet-another-minecraft-bingo/game-options.json` (and `game-options-default.json` for resets): `+FASBingoTierList_<mc_ver>.full -tedious -unobtainable` for the full item pool, or `+FASBingoTierList_<mc_ver>.simplified -tedious -unobtainable` for the simplified item pool.

These configurations are read only from `config/`, so you need to restart the game or reload the mod data after editing them. When selecting a single tier list with `+<tierlist_name>`, there is no need to add `-challenge -advancements`; to keep the mod's default exclusions, append `-tedious -unobtainable` to the parameter.

The mod's built-in presets (`items`, `in_overworld`, `advancements`, `simplified`) and their tier lists are left untouched and remain available; keep the built-in `tierlists/*.tierlist.json` files. Our own presets use different ids so they do not override the built-in `simplified` preset.

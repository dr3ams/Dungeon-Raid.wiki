# Developer Guide

Almost everything in Dungeon Raid is **data-driven**: themes, rooms, mobs, bosses' pools, map tiers, modifiers, runes, boons, uniques, shops, merchants, banners, perks, contracts, cosmetics and more are plain JSON files in a **datapack**. You can add, change or remove content **without writing any code**.

This guide assumes no prior datapack experience.

## Developer pages

| Page | What you can change |
|---|---|
| [Datapack Basics](Dev-Datapack-Basics) | Folder layout, add / change / remove, reloading, checking for errors |
| [Config Files](Dev-Config-Files) | The TOML switches and numbers |
| [Tiers, Ranks and Payout](Dev-Tiers-Ranks-and-Payout) | Map tiers, the rank curve, score and token payout, rank titles |
| [Themes and Rooms](Dev-Themes-and-Rooms) | New dungeons, rooms, room pools, the room editor |
| [Enemy Pools](Dev-Enemy-Pools) | Which mobs, elites and bosses spawn |
| [Modifiers and Runes](Dev-Modifiers-and-Runes) | Map modifiers and map currency |
| [Boons](Dev-Boons) | Boon cards |
| [Uniques](Dev-Uniques) | Unique items |
| [Shops and Merchants](Dev-Shops-and-Merchants) | Controller shop, Provisioner, dungeon merchants |
| [Guild Data](Dev-Guild-Data) | Banners, perks, contracts, mercenary kits, forge lines, cosmetics |
| [Loot Tables](Dev-Loot-Tables) | Dungeon loot, maps and uniques in loot, conditions, item groups |
| [Room Events](Dev-Room-Events) | Event settings, forcing events from a map |
| [Hooks and KubeJS](Dev-Hooks-and-KubeJS) | Reacting to dungeon events with functions or scripts |
| [Commands](Dev-Commands) | Operator commands for testing |

## The 30-second version

1. Make a datapack folder: `mypack/pack.mcmeta` and `mypack/data/`.
2. Put your files under `data/<your_namespace>/dungeonraid/<kind>/<name>.json`, for example `data/mypack/dungeonraid/boon/glass_heart.json`.
3. To **change** a built-in file, copy it to the **same path in the `dungeonraid` namespace** in your pack and edit it.
4. To **remove** a built-in file, override it with a file that has a false load condition.
5. Drop the pack in `world/datapacks/`, run `/reload`, then `/dungeonraid validate`.

Details and examples: [Datapack Basics](Dev-Datapack-Basics).

## Where the built-in files are

Open the mod's jar with any zip tool: everything is under `data/dungeonraid/dungeonraid/`. Copy a file from there as a starting point; it's always the quickest way to get the format right.

## JSON schemas

The mod's source ships JSON schemas (`docs/schemas/`) for themes, tiers, rooms, room pools, enemy pools, modifiers, currency, merchants, boons and the shop. In VS Code they give autocomplete and error underlines; see `docs/schemas/README.md` for the settings block.

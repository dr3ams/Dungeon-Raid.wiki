# Datapack Basics

## 1. Make a datapack

A datapack is a folder (or a zip) with this inside:

```
mypack/
├── pack.mcmeta
└── data/
    └── mypack/                 ← your namespace (lowercase, no spaces)
        └── dungeonraid/
            ├── boon/
            ├── modifier/
            ├── theme/
            └── ...
```

`pack.mcmeta` for Minecraft 1.21.1:

```json
{ "pack": { "pack_format": 48, "description": "My Dungeon Raid content" } }
```

Put the folder in `<world>/datapacks/` (or use a datapack-loading mod for a modpack) and run `/reload`.

## 2. Where each kind of file goes

Every Dungeon Raid definition lives at `data/<namespace>/dungeonraid/<kind>/<id>.json`. The file's path becomes its id: `data/mypack/dungeonraid/boon/glass_heart.json` is the boon `mypack:glass_heart`.

| Kind folder | What it defines | Page |
|---|---|---|
| `theme` | A dungeon theme | [Themes and Rooms](Dev-Themes-and-Rooms) |
| `room`, `room_pool` | Rooms and lists of rooms | [Themes and Rooms](Dev-Themes-and-Rooms) |
| `enemy_pool` | Mob lists | [Enemy Pools](Dev-Enemy-Pools) |
| `tier` | Map tiers | [Tiers, Ranks and Payout](Dev-Tiers-Ranks-and-Payout) |
| `rank`, `payout` | Rank titles, score / XP / tokens | [Tiers, Ranks and Payout](Dev-Tiers-Ranks-and-Payout) |
| `modifier`, `currency` | Map modifiers, runes | [Modifiers and Runes](Dev-Modifiers-and-Runes) |
| `boon` | Boon cards | [Boons](Dev-Boons) |
| `unique` | Unique items | [Uniques](Dev-Uniques) |
| `shop`, `provisioner`, `merchant` | Shops | [Shops and Merchants](Dev-Shops-and-Merchants) |
| `banner`, `perk`, `contract`, `mercenary`, `forge`, `cosmetic` | Guild content | [Guild Data](Dev-Guild-Data) |

Room templates (`.nbt`) go in the normal structure folder: `data/<namespace>/structure/<path>.nbt`. Loot tables go in `data/<namespace>/loot_table/`.

## 3. Add, change, remove

### Add something new
Create a new file in **your own namespace**. Example, a new boon:

`data/mypack/dungeonraid/boon/glass_heart.json`
```json
{ "type": "max_health", "amount": 6, "rarity": "uncommon", "tags": ["defense", "tank"], "icon": "minecraft:red_dye" }
```

Some things also need to be **referenced** to appear: a new room must be listed in a room pool, a new enemy pool in a theme. Each page says what links to what.

### Change a built-in file
Copy the file from the mod's jar into your pack **at the same path, in the `dungeonraid` namespace**, and edit the copy. Your pack wins over the mod.

Example: make Brawler stronger. Copy `data/dungeonraid/dungeonraid/boon/brawler.json` into `mypack/data/dungeonraid/dungeonraid/boon/brawler.json` and change `"amount": 0.1` to `0.15`.

### Remove a built-in file
Override it (same path, as above) with a file whose load condition is always false. The mod then skips it:

```json
{ "neoforge:conditions": [ { "type": "neoforge:false" } ] }
```

Things to check after removing:
- Remove a **room** → also take it out of its room pool (or the pool points at nothing).
- Remove a **theme** → maps of that theme can't open; also check boss maps and contracts that name it.
- Remove an **enemy** from a pool → edit the pool file instead.

For items in weighted lists (shop offers, merchant offers, pool entries) it's often simpler to edit the list.

### Depend on another mod
Any definition can carry NeoForge load conditions. This theme only loads with Alex's Mobs:

```json
{ "neoforge:conditions": [ { "type": "neoforge:mod_loaded", "modid": "alexsmobs" } ],
  "display_name": "Feral Den", "...": "..." }
```

## 4. Names and text (lang)

Most names come from **lang keys**, e.g. a boon `mypack:glass_heart` reads `boon.mypack.glass_heart` and `boon.mypack.glass_heart.desc`. Datapacks can't add lang files, so put them in a **resource pack** (`assets/mypack/lang/en_us.json`), or with KubeJS's assets folder:

```json
{
  "boon.mypack.glass_heart": "Glass Heart",
  "boon.mypack.glass_heart.desc": "+%s max health inside the dungeon"
}
```

A few things accept plain text directly: a theme's `display_name`, a modifier's `name`, a merchant's `name`, a rank file's `title`.

## 5. Check your work

1. `/reload`
2. `/dungeonraid validate`: checks every theme, room and pool and names the file and the problem.
3. Read the log (`logs/latest.log`): every broken file is listed as `<kind> <id> skipped (<path>): <reason>`. **A broken file never stops the world from loading**; it's skipped and the rest keeps working.
4. Test in game: `/dungeonraid test room <id>`, `/dungeonraid test theme <theme>` (see [Commands](Dev-Commands)).

## 6. Common mistakes

| Problem | Fix |
|---|---|
| File ignored | Wrong folder: it must be `data/<ns>/dungeonraid/<kind>/`, note the second `dungeonraid`. |
| "unknown type" in the log | A typo in `type`, or a type that doesn't exist; copy one from a built-in file. |
| Name shows as `boon.mypack.x` | The lang key is missing; add it in a resource pack. |
| SNBT errors in enemy pools | Number types matter: `0.0f`, `36.0d`, `1b`. |
| Changes not showing | Run `/reload`. Rooms and stages already built keep their old content; open a new run. |

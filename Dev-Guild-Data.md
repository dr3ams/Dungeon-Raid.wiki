# Guild Data

Everything in the Dungeon Guild is data: banners, perks, contracts, mercenary kits, forge lines, cosmetics and rank titles (rank files: see [Tiers, Ranks and Payout](Dev-Tiers-Ranks-and-Payout)).

## Banners — `banner/<id>.json`

Lang: `banner.<ns>.<id>` (name), `banner.<ns>.<id>.role` (role line).

```json
{
  "order": 20,
  "tier": 2,
  "rank": 2,
  "cost": 300,
  "emblem": "axe",
  "colors": { "base": "#2A0A0A", "field": "#6E1414", "emblem": "#E8E8E8" },
  "lines": ["dungeonraid:warrior"],
  "unlocked_by": [ { "banner": "dungeonraid:warrior", "mastery": 3 } ],
  "tree": { "col": 0, "row": 1 },
  "restrictions": { "no_shield": true },
  "modifiers": [
    { "attribute": "minecraft:generic.attack_damage", "amount": 0.1, "operation": "add_multiplied_base", "rank": 0, "scope": "dungeon" },
    { "attribute": "minecraft:generic.armor", "amount": -0.2, "operation": "add_multiplied_base", "rank": 0, "scope": "dungeon" }
  ],
  "mastery_bonus": [
    { "attribute": "minecraft:generic.attack_speed", "amount": 0.02, "operation": "add_multiplied_base" }
  ]
}
```

| Field | Meaning |
|---|---|
| `order` | Position in the picker |
| `tier` | 1 starter, 2 branch, 3 capstone |
| `rank` | Raid rank to buy or carry it |
| `cost` | Vault tokens (0 = owned from the start) |
| `emblem` | Built-in emblems: `sword`, `bow`, `shield`, `staff`, `star`, `axe`, `rapier`, `scythe`, `flame`, `dagger`, `wing`, `compass`, `laurel`… (or your own texture at `assets/dungeonraid/textures/gui/banner/<emblem>.png`) |
| `colors` | Cloth (`base`), inner panel (`field`) and emblem tint |
| `requires_any_mod` | Hidden unless one of these mods is loaded |
| `lines` | The starter line(s) it belongs to; mastery bonuses work within a line |
| `unlocked_by` | Opens when any listed banner reaches that mastery level |
| `tree` | Its place in the picker tree |
| `restrictions` | `no_shield` (dungeon only) |
| `modifiers` | Attribute bonuses. `rank`: the raid rank it starts at. `scope`: `dungeon` or `everywhere`. `prefer`: a replacement used when another mod's attribute exists |
| `behaviours` | Built-in special rules: `duelist`, `ambush`, `momentum`, `souls`, `oath`, `cinder`, `frostward`, `standard`, `pathfinder` |
| `mastery_bonus` | Given at mastery V to banners of the same line (works everywhere) |

**Guild attributes** you can use anywhere: `dungeonraid:melee_damage`, `dungeonraid:ranged_damage`, `dungeonraid:damage_reduction` (0.05 = 5%), `dungeonraid:life_steal`.

**Example: a simple starter "Scout's Banner"**
```json
{ "order": 5, "tier": 1, "rank": 0, "cost": 150, "emblem": "compass",
  "colors": { "base": "#1E2A14", "field": "#3E5A28", "emblem": "#E8E0B0" },
  "tree": { "col": 6, "row": 0 },
  "modifiers": [
    { "attribute": "minecraft:generic.movement_speed", "amount": 0.08, "operation": "add_multiplied_base", "rank": 0, "scope": "dungeon" },
    { "attribute": "minecraft:generic.luck", "amount": 1, "operation": "add_value", "rank": 3, "scope": "dungeon" }
  ] }
```

## Perks — `perk/<id>.json`

Lang: `perk.<ns>.<id>` and `.desc` (`%s` = the level's amount; or `.desc1` / `.desc2` / `.desc3`).

```json
{ "row": 3, "rank": 6, "order": 2, "type": "plunderer", "amounts": [0.1, 0.2, 0.3], "costs": [5, 10, 15], "icon": "minecraft:chest" }
```

| Field | Meaning |
|---|---|
| `row` | 1–4 (a player holds one perk per row) |
| `rank` | Raid rank the perk opens at |
| `order` | Position within the row |
| `type` | The effect: `free_reroll`, `merchant_discount`, `scavenger`, `contractor`, `executioner`, `rune_sense`, `surveyor`, `runesmith`, `starting_boon`, `vanguard`, `plunderer`, `banner_bearer`, `second_wind`, `wardens_resolve`, `death_discount`, `deep_delver` |
| `amounts`, `costs` | One entry per level, costs in Boss Marks |

Config `[perks]`: `enabled`, `change_cost` (tokens to switch perks in a row).

## Contracts — `contract/<id>.json`

Lang: `contract.<ns>.<id>` (title), `.goal` (`%1$s` = count), `.story.0` … `.story.N-1`.

```json
{
  "type": "kill",
  "icon": "minecraft:spider_eye",
  "rank": 1,
  "weight": 10,
  "difficulty": 2,
  "count": [12, 20],
  "stories": 3,
  "filter": { "entity": ["minecraft:cave_spider"] },
  "rewards": { "tokens": 30, "supplies": 6, "raid_xp": 200, "xp_bottles": 3, "maps": 0, "map_tier": 0, "map_modifiers": 0,
               "items": [ { "item": "minecraft:diamond", "count": 1 } ] }
}
```

| `type` | Counts | Filters |
|---|---|---|
| `kill` | Run mobs killed (every participant gets +1) | `entity` (ids or `#tags`), `role`, `theme`, `min_tier` |
| `chest` | Containers opened first | `rich` (vaults and secret caches only), `theme` |
| `clear` | Maps cleared | `theme`, `min_tier`, `min_modifiers`, `max_seconds`, `no_deaths`, `clean` (Bandit alarm never rang) |
| `lore` | New lore notes read | `theme` |
| `supplies` | Supplies earned | — |
| `rescue` | Free a captive (needs Raid Companion) | — |

`filter.banner` (`any` or a banner id) works on every type. `rank` is a minimum or a range `[3, 7]`; `count` fixed or `[min, max]`; `difficulty` 1–3 skulls; `map_tier` 0 follows the player's rank.

**Example: kill 30 blazes in the Ashen Foundry**
```json
{ "type": "kill", "icon": "minecraft:blaze_rod", "rank": 4, "weight": 8, "difficulty": 2, "count": [20, 30], "stories": 1,
  "filter": { "entity": ["minecraft:blaze"], "theme": ["dungeonraid:ashen_foundry"] },
  "rewards": { "tokens": 60, "supplies": 5, "raid_xp": 400 } }
```

### Member requests (fix149)

Contract files named `request_<kind>` (`hunt`, `elites`, `boss`, `clear`, `chests`, `supplies`) are the favours Guild members ask for. Give them `"weight": 0` so they never appear on the normal board. Their stories get the member's name as `%2$s` (the count is `%1$s`). Override one to change a request, or set its file to a `neoforge:false` condition to stop that kind being asked.

## Mercenary kits — `mercenary/<role>.json`

Gear by member rank (needs the Raid Companion mod). Roles: `warrior`, `archer`, `bulwark`, `bard`.

```json
{
  "brackets": [
    { "min_rank": 1, "mainhand": "minecraft:bow", "offhand": "",
      "armor": ["minecraft:leather_helmet", "minecraft:leather_chestplate", "minecraft:leather_leggings", "minecraft:leather_boots"],
      "bag": [ { "item": "minecraft:arrow", "count": 64 }, { "item": "minecraft:cooked_beef", "count": 8 } ],
      "health": 0, "damage": 0, "armor_bonus": 0, "speed": 0, "enchant": 0 }
  ]
}
```

`requires_mod` / `fallback` swap the kit when a mod is missing (the bard needs Immersive Melodies). `enchant` = enchanting levels for the weapon (half for armour).

## Forge lines — `forge/<kind>.json`

What the Blacksmith's Forge can roll. Kinds: `weapon`, `ranged`, `armor`, `trinket`.

```json
{ "lines": [
  { "attribute": "minecraft:generic.attack_damage", "operation": "add_value", "min": 1.0, "max": 2.5, "weight": 12 },
  { "attribute": "dungeonraid:melee_damage", "operation": "add_value", "min": 0.04, "max": 0.1, "weight": 10 }
] }
```
Attributes that don't exist (a missing mod) are skipped.

## Cosmetics — `cosmetic/<id>.json`

Lang: `cosmetic.<ns>.<id>` and `.desc`.

```json
{ "category": "companion", "style": "frost_drone", "price": 900, "rank": 4, "order": 4, "color": 11069183, "icon": "minecraft:blue_ice" }
```

| Field | Meaning |
|---|---|
| `category` | `companion`, `trail`, `portal` or `weapon` |
| `style` | What's drawn. Companions: `firefly` (uses `color`), `ember`, `bee`, `amethyst`, `frost_drone`, `soul_lantern`, `gilded_star`. Trails: `dust` (uses `color`), `notes`, `petals`, `embers`, `frost`, `soul`, `stars`. Portals: `dust` (uses `color`). Weapons: `edge_dust` (uses `color`), `edge_flame`, `edge_frost`, `edge_petal`, `edge_storm`, `edge_soul`, `edge_arcane`, `edge_void` |
| `price`, `rank`, `order` | Tokens, raid rank, list position |
| `color` | RGB as a number (`0xA8E6FF` = 11069183) |

**Example: a green trail**
```json
{ "category": "trail", "style": "dust", "price": 300, "rank": 2, "order": 10, "color": 5635925, "icon": "minecraft:lime_dye" }
```

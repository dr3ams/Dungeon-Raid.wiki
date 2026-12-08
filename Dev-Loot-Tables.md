# Loot Tables

Dungeon chests, bosses and payouts use normal vanilla loot tables, so anything a loot table can do works here. Dungeon Raid adds two loot functions, two conditions, and a few tables to know about.

## Tables the mod uses

| Table | Used for |
|---|---|
| A room's `loot_table` (e.g. `dungeonraid:chests/...`) | Chests in that room (`chest` markers can name their own) |
| `dungeonraid:chests/treasure_vault` | Treasure room vaults |
| `dungeonraid:entities/boss_bonus` | Rolled on top of **every** boss's own drops |
| `dungeonraid:entities/boss/<theme>` | Extra drops for one theme's boss |
| `dungeonraid:crates/common` … `/legendary` | What each Loot Crate rolls (once per item it opens into) |
| `dungeonraid:kits/starter` | The Starter Kit |
| `dungeonraid:payout/default` | Payout rolls, only when the config's `item_rewards` is on |

Override any of them by putting a table at the same path in your pack, or edit them in the room editor's loot tabs (**C** chests, **B** boss drops).

## `dungeonraid:set_map` — make a Dungeon Map

```json
{
  "type": "minecraft:item",
  "name": "dungeonraid:dungeon_map",
  "functions": [
    { "function": "dungeonraid:set_map", "tier": 2, "themes": ["dungeonraid:cherry_shrine"], "modifiers": { "min": 1, "max": 2 } }
  ]
}
```

- `tier`: the map tier, a number or `{"min": 2, "max": 3}`. `themes` (optional): pick from these themes, otherwise a random theme of that tier. `modifiers`: how many random modifiers (a number or min/max).
- Works in loot tables, shop and Provisioner offers.

## `dungeonraid:set_unique` — make a unique

```json
{ "type": "minecraft:item", "name": "minecraft:stick",
  "functions": [ { "function": "dungeonraid:set_unique", "id": "dungeonraid:dawnforged_blade" } ] }
```

- `id`: that unique. The input item is replaced by the unique's base item.
- `source` instead of `id` (e.g. `"source": "chest"`): a random unique of that source that fits the opener's current stage (tier and theme). Drops nothing if none fits or the opener isn't in a run.

## `dungeonraid:rank` — a loot condition

Only lets an entry drop when the player's raid rank is in range:

```json
{ "type": "minecraft:item", "name": "minecraft:diamond",
  "conditions": [ { "condition": "dungeonraid:rank", "min": 4 } ] }
```

## `dungeonraid:map_tier` — a loot condition

Only lets an entry drop when the loot is rolled in a run whose current map is tier `min`–`max` (both optional). It reads the loot's position (chests, mob and boss drops); outside the dungeon the tier counts as 0.

```json
{ "type": "minecraft:item", "name": "dungeonraid:lootbox_legendary",
  "conditions": [ { "condition": "dungeonraid:map_tier", "min": 3 } ] }
```

## `dungeonraid:run_chance` — a loot condition

A random chance that grows with the run: `chance + per_tier × (tier − 1) + per_heat × heat`, capped at `max`. Tier and heat are the run's at the loot's position; outside a run it's just `chance`. Put it on a pool to gate the whole pool.

```json
"conditions": [ { "condition": "dungeonraid:run_chance", "chance": 0.04, "per_tier": 0.01, "per_heat": 0.006, "max": 0.25 } ]
```

## Elite drops — `dungeonraid:entities/elite_bonus`

Rolled once for every elite a player kills. The default has one pool gated by `run_chance` (4% on tier 1, +1% per tier, +0.6% per heat, at most 25%) with a Common crate (70), a Rare crate (18) and another Rare (12) from tier 3. Override the file, or edit it in the editor's **Boss drops** list: select the pool's header to get Chance, + per tier, + per heat and Chance max controls.

## Loot Crates

A crate file `data/<namespace>/dungeonraid/crate/<id>.json` says which table a crate rolls, which key opens it, and how many items an opening gives. The item `dungeonraid:lootbox_<id>` opens crate `dungeonraid:<id>` (common, rare, epic, legendary).

```json
{
  "loot_table": "dungeonraid:crates/common",
  "key": "dungeonraid:key_common",
  "color": "#E8E2D4",
  "tiers": [
    { "id": "single", "item_count": 1, "base_weight": 65, "luck_weight_bonus": -5,
      "primary_color": "#B0BEC5", "beam_count": 4, "buildup_seconds": 1.4, "shake_intensity": 3.5, "particle_style": "sparks" },
    { "id": "triple", "item_count": 3, "base_weight": 30, "luck_weight_bonus": 4, "primary_color": "#FFD54F" }
  ]
}
```

- `tiers`: one is rolled per opening by `base_weight + luck × luck_weight_bonus`; `item_count` (1–12) is how many times the table is rolled. The rest is the look: `rainbow_beams`, `beam_count`, `buildup_seconds`, `shake_intensity`, `particle_style` (`sparks`, `confetti`, `prism_burst`), `buildup_sound`, `pop_sound`, `finale_sound`. Tier names come from lang `tier.dungeonraid.crate.<id>`.
- Leave out `key` to let a crate open without one.
- **Add your pack's materials** to the item tags the crate tables use, rather than editing the tables: `dungeonraid:crate/common_metals`, `common_minerals`, `common_drops`, `rare_metals`, `rare_gems`, `rare_drops`, `epic_materials`, `legendary_materials`. Mark modded entries `"required": false` so a missing mod is skipped:

```json
{ "replace": false, "values": [ { "id": "create:zinc_ingot", "required": false } ] }
```

## Example: a crypt chest

`data/mypack/loot_table/chests/crypt.json`
```json
{
  "type": "minecraft:chest",
  "pools": [
    { "rolls": { "min": 2, "max": 4 },
      "entries": [
        { "type": "minecraft:item", "name": "minecraft:bone", "weight": 10,
          "functions": [ { "function": "minecraft:set_count", "count": { "min": 2, "max": 6 } } ] },
        { "type": "minecraft:item", "name": "dungeonraid:healing_salve", "weight": 4 },
        { "type": "minecraft:item", "name": "dungeonraid:rune_of_addition", "weight": 2 },
        { "type": "minecraft:item", "name": "dungeonraid:dungeon_map", "weight": 1,
          "functions": [ { "function": "dungeonraid:set_map", "tier": 2, "modifiers": { "min": 0, "max": 1 } } ] }
      ] }
  ]
}
```
Use it in a room file (`"loot_table": "mypack:chests/crypt"`) or a marker (`chest mypack:chests/crypt`).

## Item group headers (tooltips)

Every dungeon item shows a group header under its name. Add your own items to a group with an item tag `dungeonraid:tooltip_group/<group>`:

| Group | Header |
|---|---|
| `consumable` | ✚ Consumable |
| `ward` | ⛨ Hazard Ward |
| `key` | ⚷ Dungeon Key |
| `gear` | ⚒ Dungeon Gear |
| `quest` | ❖ Quest Item |
| `relic` | ✪ Boss Relic |
| `lore` | ✎ Lore |
| `supply` | ✉ Supply Kit |

`data/dungeonraid/tags/item/tooltip_group/consumable.json`
```json
{ "values": ["mypack:trail_mix"] }
```

## Supplies from containers

Ordinary containers give 1 supply; these "rich" tables give 3 (any namespace): `chests/treasure_vault`, `overflow_cache`, `bandit_stash`, `surveyor_cache`, `cold_furnace`, `former_occupant`, `brood_cell`, `shrine_offering`, `sealed_cell`.

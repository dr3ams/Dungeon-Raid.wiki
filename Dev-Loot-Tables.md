# Loot Tables

Dungeon chests, bosses and payouts use normal vanilla loot tables, so anything a loot table can do works here. Dungeon Raid adds two loot functions, one condition, and a few tables to know about.

## Tables the mod uses

| Table | Used for |
|---|---|
| A room's `loot_table` (e.g. `dungeonraid:chests/...`) | Chests in that room (`chest` markers can name their own) |
| `dungeonraid:chests/treasure_vault` | Treasure room vaults |
| `dungeonraid:entities/boss_bonus` | Rolled on top of **every** boss's own drops |
| `dungeonraid:entities/boss/<theme>` | Extra drops for one theme's boss |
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

# Themes and Rooms

A **theme** is a dungeon: its rooms, its mobs, its boss and which map tiers it appears on. A theme is made of four kinds of file:

```
theme/<theme>.json            ← the dungeon itself
room_pool/<pool>.json         ← lists of rooms
room/<theme>/<room>.json      ← one room: its template + settings
structure/<theme>/<room>.nbt  ← the room's blocks (a vanilla structure template)
enemy_pool/<pool>.json        ← mob lists (see Enemy Pools)
```

## Theme — `theme/<id>.json`

```json
{
  "display_name": "Cherry Shrine",
  "biome": "minecraft:cherry_grove",
  "map_tiers": [1, 2, 3, 4],
  "tags": ["shrine", "nature"],
  "start_room": "dungeonraid:cherry_shrine/start",
  "boss_rooms": ["dungeonraid:cherry_shrine/boss", "dungeonraid:cherry_shrine/boss_compact"],
  "room_pool": "dungeonraid:cherry_shrine",
  "treasure_pool": "dungeonraid:cherry_shrine_treasure",
  "merchant_pool": "dungeonraid:cherry_shrine_merchant",
  "enemy_pools": {
    "normal": "dungeonraid:cherry_shrine_mobs",
    "elite": "dungeonraid:cherry_shrine_elites",
    "boss": "dungeonraid:cherry_shrine_bosses"
  }
}
```

| Field | Meaning |
|---|---|
| `display_name` | Name on maps (plain text or a lang key) |
| `biome` | The biome of the stage (sky, fog, music) |
| `map_tiers` | Which tiers can roll this theme |
| `tags` | Used by modifiers (`allowed_theme_tags`, e.g. Venomous needs `undead`) |
| `start_room`, `boss_rooms` | One start room; one or more boss rooms (picked at random) |
| `room_pool` | Combat rooms and corridors |
| `treasure_pool`, `merchant_pool` | Treasure and merchant rooms |
| `enemy_pools` | `normal`, `elite` and `boss` mob lists |

After adding a theme, maps can roll it on its tiers. To make sure it shows up, put it in a map with the `set_map` loot function (see [Loot Tables](Dev-Loot-Tables)). Its Discoveries page and lore need lang keys (`discovery.<ns>.<theme>.name`, `.lore`, `.phases`, `.mechanics`, `.secrets`, `.note.1`–`3`).

## Room pool — `room_pool/<id>.json`

Just a list of room ids. Each room's own `weight` decides how often it's picked.

```json
{ "rooms": ["mypack:crypt/arena", "mypack:crypt/hall", "mypack:crypt/corridor_straight"] }
```

## Room — `room/<id>.json`

```json
{
  "template": "mypack:crypt/arena",
  "kind": "combat",
  "cells": [[0, 0], [1, 0], [0, 1], [1, 1]],
  "weight": 10,
  "enemy_role": "normal",
  "budget": { "min": 8, "max": 14 },
  "locked": true,
  "floor_y": 0
}
```

| Field | Meaning |
|---|---|
| `template` | The `.nbt` structure (`data/mypack/structure/crypt/arena.nbt`) |
| `kind` | `start`, `combat`, `corridor`, `treasure`, `merchant` or `boss` |
| `cells` | Which 16×16 chunk cells it covers (1–4; an L shape lists 3). Omit for 1 cell. |
| `weight` | How often it's picked from its pool |
| `enemy_role` | Which enemy pool its spawn markers use (`normal`, `elite`, `boss`) |
| `budget` | How many mobs (cost points) it spawns; defaults to the number of spawn markers |
| `locked` | Red locks on every exit until all mobs are dead |
| `floor_y` | Floor height inside the template (0–12) for pits and sunken arenas |
| `loot_table` | Chests without their own table use this (treasure rooms) |
| `merchant` | The merchant file for a merchant room |

Corridors (kind `corridor`) never count towards the boss. Rooms with no mobs (gardens, puzzles) are corridors too.

## Building a room

**Rules the generator checks** (`/dungeonraid validate` tells you exactly what's wrong):
- Width and depth are whole chunks: 16, 32, 48 or 64. Height at most 48.
- Fill everything outside the listed cells with **structure void**.
- The floor is at template y = 0 (or `floor_y`). Every room's floor lands at the same height.
- A **1-block wall** on every outer side, at least 6 blocks high.
- **Doors** are 4 wide × 4 high, on blocks 6–9 of a cell side, from y 1 to 4. Build the wall solid; the generator cuts the opening.

**Markers.** The creative tab has a marker block for everything (they're replaced when the room is placed):

| Marker | Use |
|---|---|
| Door / Exit Door Marker | A possible door. Face the wall while placing it. Boss rooms have exactly one exit door. |
| Mob Spawn / Ranged Spawn Marker | Where mobs stand. Ranged markers take pool entries tagged `ranged`. |
| Elite Marker | Always one elite, outside the budget |
| Boss Marker | The boss (boss rooms) |
| Chest Marker | A chest from the room's loot table |
| Entry Marker | Where players arrive (start rooms) |
| Exit Portal Marker | Where the Boss-Room Controller appears |
| Merchant Marker | The merchant |

Structure-block **data markers** work too (`door north`, `spawn ranged`, `chest mypack:chests/crypt`, `waystone`, `chaos_shrine`, `merchant mypack:smith`…).

**Save it with one command:**
```
/dungeonraid room save mypack:crypt/arena combat ~ ~ ~ ~31 ~20 ~31
```
This writes the template and a room file into the world's datapack `dungeonraid_custom_rooms`, works out `floor_y` from the doors, and validates it at once. Then add the room id to a room pool.

**Test it:**
```
/reload
/dungeonraid validate
/dungeonraid test room mypack:crypt/arena 0        (builds it at your feet, rotation 0–3)
/dungeonraid test theme mypack:crypt                (builds a whole stage and takes you there)
/dungeonraid test stress mypack:crypt 20            (checks 20 stages all reach a boss)
```

## The in-game room editor

Creative operators outside the dungeon can open the **room editor** (New · Load · Save · Clear):
- **New:** pick a name, theme, kind, cell shape and height and get a walled shell with door markers to build in.
- **Save:** first opens the room's settings (weight, enemies, budget, loot table, merchant), then saves and reloads.
- A **Tools** sidebar on the left, in four sections:
  - **Loot:** chest loot tables, boss drops (also `elite_bonus`, the elites' crate table, with its chance knobs) and **Loot crates** (each crate's key and tiers, and the table it rolls). Drag items into rows, scroll for weight, set counts. **Odds** shows each slot's real chance. Long lists get a scrollbar right of the grid (or Ctrl+scroll).
  - **Shops:** merchants, and **Shop and Provisioner** (the controller shop and the Guild Provisioner's offers: tokens, supplies, rank, stock, group and offers per day).
  - **Tuning:** the **Map tier tuner** (every tier's values side by side; Copy gives ready-to-paste files) and the **Rank curve tuner** (time to reach each rank for a run you measured; Save to file writes the curve).
  - **Server:** **Server stats** (players, open runs and this mod's cost per tick, live; also `/dungeonraid serverstats`).
- Saved files go to `<world>/datapacks/dungeonraid_editor/` (old versions in `backups/`) and the data is reloaded.
- **The Guild Hall:** `guild_hall` at the top of the list (or `/dungeonraid editor hall`) loads the whole [Guild Hall](Guild-Hall) at your feet: every piece at its offset, with its markers (structure blocks in Data mode: `station <name>`, `npc_spot <tag>`, `npc provisioner|blacksmith`, `hall_entry <facing>`, `hall_exit`, `dummy`). **Save** writes every piece to `<world>/generated/dungeonraid/structures/guild_hall/` (older copies in `editor_backups/`); the hall in its own world is placed again the next time nobody is in it, or at once with `/dungeonraid hall reset`. Copy the pieces to `src/main/resources/data/dungeonraid/structure/guild_hall/` to ship them.

## Theme props

Hazard counter-objects (wash grates, quench barrels, shrine bells…) and secrets are placed automatically when a room is built, on free floor away from doors. To place one by hand, put its block in the room: a copper grate in the floor (Sewer wash grate), a water cauldron (Foundry quench barrel / Beehive rinse basin), an oxidized copper grate (Grotto vent), an amethyst cluster on white wool (Geode damper), a bell (Cherry shrine bell). `/dungeonraid props` highlights the props of the room you're in.

## Removing or replacing a built-in room

- **Replace its blocks:** put your own `.nbt` at the same path (`data/dungeonraid/structure/cherry_shrine/zen_garden.nbt`).
- **Remove it:** override the theme's room pool file without it.

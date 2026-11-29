# Uniques

A unique is **any item** plus a definition file. The file gives it an orange name, base attributes, a power and a drawback, and says where it drops. The built-in uniques use the mod's own items, but `base` can be a vanilla item or an item from any mod.

File: `data/<ns>/dungeonraid/unique/<id>.json`

```json
{
  "base": "minecraft:diamond_sword",
  "slot": "mainhand",
  "attributes": [
    { "attribute": "minecraft:generic.attack_damage", "amount": 2, "operation": "add_value", "slot": "mainhand" }
  ],
  "effects": [
    { "type": "normal_kill_score", "amount": 1 },
    { "type": "attribute", "attribute": "minecraft:generic.movement_speed", "amount": -0.05, "operation": "add_multiplied_total" }
  ],
  "tier_min": 2,
  "themes": ["dungeonraid:bandit_hideout"],
  "sources": ["boss", "elite"],
  "weight": 10,
  "modifiers": [],
  "everywhere": false
}
```

| Field | Meaning |
|---|---|
| `base` | The item it's built on |
| `slot` | Where it must be to work: `mainhand`, `offhand`, `hand` (either), `head`, `chest`, `legs`, `feet`, `inventory` (trinkets: anywhere in the inventory or a Curios slot) |
| `attributes` | Base stats on the item, working everywhere (`operation`: add_value, add_multiplied_base, add_multiplied_total) |
| `effects` | The power and drawback (below). Only active inside a run, unless `everywhere` |
| `tier_min` | Only drops on maps of this tier or higher |
| `themes` | Only drops in these themes (empty = any) |
| `modifiers` | Only drops on maps with one of these modifiers (e.g. `dungeonraid:of_greed`) |
| `sources` | Where it can drop: `boss`, `elite`, `goblin`, `mimic`, `hunter`, `bounty`, `puzzle`, `event`, `shrine`, `chest`, `merchant`, `shop` |
| `weight` | Its weight among the uniques of the same source |
| `everywhere` | `true` = a **general unique**: the power works everywhere after awakening (250 dungeon kills by default) |

Drop chances per source are in the features config `[uniques]` (boss 10%, elite 2%, goblin 25%…).

## Effect types

The most useful ones for new uniques:

| Type | Meaning |
|---|---|
| `attribute` | An attribute while the power is active. Optional `condition`: `always`, `event` / `no_event` (during a room event or not), `still` / `moving`, `bounty` / `no_bounty` |
| `damage_dealt` / `damage_taken` | ±amount damage dealt / taken |
| `boss_damage`, `normal_damage` | ±amount damage vs bosses / normal mobs |
| `normal_kill_score` | +amount score per normal kill |
| `kill_tokens` | amount chance per kill to pay vault tokens |
| `token_bonus` | +amount vault tokens from the run |
| `kill_heal_any` | Heal amount per kill |
| `heal_bonus`, `half_heal` | Stronger / weaker healing |
| `dodge` | amount chance to dodge a hit |
| `poison_hit` | Melee hits poison for amount seconds |
| `fire_immune`, `fire_weakness` | Fire immunity / more fire damage |
| `chest_double`, `empty_chest` | Chests roll twice / are sometimes empty for you |
| `mimic_chance` | Changes your mimic chance |
| `merchant_markup` | Merchants charge more |
| `start_heat`, `extra_heat`, `heat_tokens` | Heat-based effects |
| `boss_rune`, `boss_shield`, `boss_health` | Boss-based effects |
| `no_crit` | You can't crit |

Many more power types exist for the built-in uniques (spears, staffs, swarms, chain arrows, area digging…). The full list is printed in the log if you use an unknown one, and every built-in unique file is an example.

## Lang keys (resource pack)

```json
{
  "unique.mypack.bandit_cutlass": "Bandit's Cutlass",
  "unique.mypack.bandit_cutlass.effect": "+1 score per normal kill",
  "unique.mypack.bandit_cutlass.drawback": "-5% movement speed",
  "unique.mypack.bandit_cutlass.lore": "Still smells of the hideout."
}
```

## Giving uniques

- Loot tables: the `dungeonraid:set_unique` function (see [Loot Tables](Dev-Loot-Tables)).
- Shop / Provisioner / merchant offers: a result with the function, or the item with the unique component.
- Commands: `/dungeonraid unique list`, `/dungeonraid unique give <id> [players]`.

## Example: a trinket for the Cherry Shrine

```json
{
  "base": "minecraft:pink_petals",
  "slot": "inventory",
  "effects": [
    { "type": "dodge", "amount": 0.1 },
    { "type": "damage_dealt", "amount": -0.05 }
  ],
  "tier_min": 1,
  "themes": ["dungeonraid:cherry_shrine"],
  "sources": ["boss"]
}
```

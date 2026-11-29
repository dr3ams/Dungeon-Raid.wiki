# Boons

File: `data/<ns>/dungeonraid/boon/<id>.json`. Name and description come from lang keys `boon.<ns>.<id>` and `boon.<ns>.<id>.desc` (`%s` = amount, `%2$s` = amount2).

```json
{
  "type": "damage_vs",
  "role": "elite",
  "amount": 0.2,
  "rarity": "uncommon",
  "min_rank": 1,
  "max_rank": 2,
  "tags": ["offense", "elite"],
  "icon": "minecraft:netherite_sword"
}
```

| Field | Meaning |
|---|---|
| `type` | What the boon does (table below) |
| `amount`, `amount2` | Its numbers (meaning depends on the type) |
| `rarity` | `common` (weight 60), `uncommon` (30), `rare` (10). An offer holds at most one rare. |
| `weight` | Overrides the rarity's weight |
| `tags` | Build tags: each owned boon sharing a tag raises this boon's weight by half (up to 4 matches). The tag `coop` makes it a co-op boon (only offered with 2+ players). |
| `min_rank` | Raid rank needed before it's offered |
| `max_rank` | How many times it can stack (default 1) |
| `min_stage` | Only offered from this stage of a run |
| `icon` | The item shown on the card |
| `effect`, `amplifier` | For type `effect` |
| `role` | For type `damage_vs`: `normal`, `elite` or `boss` |

## Types

| Type | Effect |
|---|---|
| `damage_vs` | +amount damage vs `role` |
| `damage_taken` | −amount damage taken (80% cap) |
| `kill_heal` | Heal amount per kill |
| `score_bonus` | +amount score per kill |
| `token_bonus` | +amount vault tokens at the end |
| `chest_rolls` | +amount loot rolls on chests |
| `max_health` | +amount max health |
| `speed` | +amount movement speed |
| `effect` | Keeps `effect` (at `amplifier`) on the player |
| `armor` | +amount armour, +amount2 toughness |
| `momentum` | +amount per chained kill, cap amount2 |
| `opening_strike` | +amount vs mobs at full health |
| `giant_slayer` | +amount per 10 max health the target has over you |
| `shatter` | +amount vs slowed or freezing mobs |
| `last_stand` | Below amount2 health: +amount damage, hits heal |
| `second_breath` | Room cleared: heal amount of max health |
| `antidote` | Harmful effects amount shorter |
| `guardian_angel` | Once per stage, survive a lethal hit |
| `thornmail` | Melee attackers take amount back |
| `elite_score` | +amount score per elite |
| `chest_score` | +amount score per chest opened first |
| `clean_sweep` | All combat rooms cleared: +amount of the stage's score |
| `lucky_coin` | amount chance of +amount2 tokens |
| `fleet_foot` | Speed I, Speed II for amount s after a kill |
| `warband` | +amount damage per other player nearby |
| `shared_spoils` | Others get amount of your kill score |
| `boss_repair` | Boss kill repairs amount of gear durability |
| Co-op: `revive_speed`, `revived_buff`, `reviver_buff`, `ally_aura`, `bleed_time`, `rally`, `bodyguard`, `shared_burden`, `revive_health`, `pack_hunter` | See the built-in co-op boons for their amounts |

## Examples

**Glass Heart: +6 max health, uncommon**
```json
{ "type": "max_health", "amount": 6, "rarity": "uncommon", "min_rank": 1, "tags": ["defense", "tank"], "icon": "minecraft:red_dye" }
```
Lang (resource pack):
```json
{ "boon.mypack.glass_heart": "Glass Heart", "boon.mypack.glass_heart.desc": "%s extra max health inside the dungeon" }
```

**Water Breathing utility boon**
```json
{ "type": "effect", "effect": "minecraft:water_breathing", "amplifier": 0, "rarity": "common", "tags": ["utility"], "icon": "minecraft:turtle_helmet" }
```

**Boss hunter: +30% damage vs bosses, stacks twice, from stage 3**
```json
{ "type": "damage_vs", "role": "boss", "amount": 0.3, "rarity": "rare", "max_rank": 2, "min_stage": 3, "tags": ["offense", "boss"], "icon": "minecraft:wither_skeleton_skull" }
```

## Settings

Reroll cost and its step are in the features config: `[boons] reroll_cost`, `reroll_cost_step`.

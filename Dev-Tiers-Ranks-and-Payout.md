# Tiers, Ranks and Payout

## Map tiers — `tier/tier_<N>.json`

One file per tier.

```json
{
  "tier": 3,
  "rooms_before_boss": { "min": 6, "max": 8 },
  "base_mob_scale": { "health": 1.3, "damage": 1.2 },
  "base_reward": 1.5,
  "max_reward": 3.0,
  "max_prefixes": 2,
  "max_suffixes": 2,
  "treasure_chance": 0.15,
  "merchant_chance": 0.15
}
```

| Field | Meaning |
|---|---|
| `rooms_before_boss` | Combat rooms to clear before the boss room opens (corridors don't count) |
| `base_mob_scale` | Health and damage multipliers for every mob |
| `base_reward` / `max_reward` | The map's reward multiplier before modifiers, and its cap |
| `max_prefixes` / `max_suffixes` | Modifier slots |
| `treasure_chance` / `merchant_chance` | Chance that a room is a treasure or merchant room |

Which rank opens each tier is the config list `[raid] tier_open_ranks` (default `[0, 1, 2, 4, 5]`). Which themes appear at a tier is each theme's `map_tiers`. Kill XP per tier is the payout file's `xp_tier_factor`.

**Example: make tier 1 shorter**
```json
{ "tier": 1, "rooms_before_boss": { "min": 4, "max": 5 }, "base_mob_scale": { "health": 1.0, "damage": 1.0 },
  "base_reward": 1.0, "max_reward": 2.0, "max_prefixes": 1, "max_suffixes": 1, "treasure_chance": 0.15, "merchant_chance": 0.1 }
```
Save it as `data/dungeonraid/dungeonraid/tier/tier_1.json` in your pack.

## Payout — `payout/<id>.json`

Score per kill, raid XP, the rank curve, mob scaling per rank and vault tokens. The config's `payout_file` picks which file is used (default `dungeonraid:default`).

```json
{
  "score": { "kill": 1, "elite": 5, "boss": 10 },
  "xp": { "kill": 10, "elite": 10, "boss": 10 },
  "rank_curve": { "base": 700, "step": 400, "curve": 150 },
  "xp_tier_factor": [1.0, 1.3, 1.45, 1.7, 2.0],
  "death_xp_penalty": 0.1,
  "rank_scaling": { "health_per_rank": 0.05, "damage_per_rank": 0.02, "max_health_bonus": 1.0, "max_damage_bonus": 0.5 },
  "tokens": { "score_per_token": 2, "min": 0, "max": 500, "rank_bonus": true },
  "rank_bonus": 0.1,
  "pity_score": 5,
  "score_per_roll": 10, "min_rolls": 1, "max_rolls": 32,
  "loot_table": "dungeonraid:payout/default"
}
```

| Field | Meaning |
|---|---|
| `score` | Score per normal / elite / boss kill |
| `xp` | Raid XP per kill (then × `xp_tier_factor` of the stage's tier) |
| `rank_curve` | XP to go from rank N to N+1 = `base + step × N + curve × N²` (700, 1,250, 2,100, 3,250…) |
| `death_xp_penalty` | Share of the XP earned inside the current rank lost on death |
| `rank_scaling` | Mob health / damage per rank of the highest-ranked player, and their caps |
| `tokens` | Vault tokens = weighted score ÷ `score_per_token` × the rank bonus, between `min` and `max` |
| `rank_bonus` | Extra payout per rank (0.1 = +10%) |
| `pity_score` | Below this raw score a player gets nothing |
| `loot_table`, `*_rolls` | Only used when the config's `item_rewards` is on: payout as loot-table rolls (e.g. a pack's coin item) |

**Example: faster ranks and double tokens.** Copy the default to your pack as `data/dungeonraid/dungeonraid/payout/default.json` and set:
```json
"rank_curve": { "base": 500, "step": 300, "curve": 100 },
"tokens": { "score_per_token": 1, "min": 0, "max": 1000, "rank_bonus": true }
```

## Rank files — `rank/<any>.json`

Only for what has no other home: the Guild title, extra Provisioner slots and a rank-up message. Everything else a rank unlocks (tiers, boons, events, hazards, offers) sits in its own file with a `rank` / `min_rank` field, and the rank-up screen collects it automatically.

```json
{ "rank": 2, "title": "Delver", "provisioner_slots": 13, "message": "The Provisioner will see you now." }
```

| Field | Meaning |
|---|---|
| `title` | A lang key or plain text |
| `provisioner_slots` | Provisioner offers a day **added** at this rank (they add up over ranks) |
| `message` | One line under the title on the rank-up screen |

**Example: rename rank 8**
```json
{ "rank": 8, "title": "Lord of the Deep" }
```

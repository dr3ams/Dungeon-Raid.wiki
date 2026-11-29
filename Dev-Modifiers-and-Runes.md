# Modifiers and Runes

## Map modifiers — `modifier/<id>.json`

```json
{
  "kind": "prefix",
  "group": "mob_health",
  "name": "Fortified",
  "weight": 10,
  "min_tier": 1,
  "max_tier": 5,
  "min_rank": 0,
  "allowed_theme_tags": ["undead"],
  "reward_value": [0.1, 0.3],
  "effects": [
    { "type": "dungeonraid:mob_attribute", "attribute": "minecraft:generic.max_health",
      "operation": "add_multiplied_base", "range": [0.2, 0.5], "scope": "all" }
  ]
}
```

| Field | Meaning |
|---|---|
| `kind` | `prefix` (enemies and rooms) or `suffix` (players, environment, rewards) |
| `group` | Two modifiers of the same group never share a map |
| `name` | Plain text or `{"translate": "..."}` |
| `weight` | How often it rolls |
| `min_tier` / `max_tier` | Which tiers can roll it |
| `min_rank` | Raid rank needed (default: the open rank of `min_tier`) |
| `allowed_theme_tags` | Only on themes with one of these tags |
| `requires_any_mod` | Only rolls with one of these mods installed |
| `reward_value` | Added to the map's reward multiplier |
| `effects` | What it does (below) |

**One roll for everything.** A modifier rolls one number from 0 to 1 when it's added. Every `range` *and* `reward_value` read that same roll, so a strong roll is harder and pays more. A range is `[min, max]` or a plain number.

### Effect types

| Type | Fields | Effect |
|---|---|---|
| `dungeonraid:mob_attribute` | `attribute`, `operation`, `range`, `scope` (`all`, `normal`, `elite`, `boss`) | Attribute on every spawned mob of that role |
| `dungeonraid:extra_mobs` | `range` | Room budgets × (1 + value) |
| `dungeonraid:mob_hit_effect` | `effect`, `chance`, `duration` (ticks), `amplifier` | Mob hits apply an effect |
| `dungeonraid:mob_hit_ignite` | `chance`, `seconds` | Mob hits may set the player on fire |
| `dungeonraid:mob_hit_random` | `effects` (list), `chance`, `duration` | Mob hits apply one random effect |
| `dungeonraid:hazard` | `effect`, `interval`, `radius`, `amplifier` | Effect clouds under players during fights |
| `dungeonraid:player_debuff` | `effect`, `amplifier` | Players keep the effect in the stage |
| `dungeonraid:player_attribute` | `attribute`, `operation`, `range` | Attribute on players in the stage |
| `dungeonraid:loot_bonus` | `range` | Extra loot rolls |
| `dungeonraid:currency_bonus` | `range` | Bigger payout |
| `dungeonraid:room_weight` | `kind`, `range` | Multiplies treasure / merchant chance or combat / corridor weight |
| `dungeonraid:merchant_chance` | `range` | Added merchant chance |
| `dungeonraid:run_timer` | `minutes` | A stage time limit |
| `dungeonraid:event` | `event`, `delay_seconds`, `name`, `data` | Starts a room event (or fires the `map_event` hook for your own) |
| `dungeonraid:event_weight` | `types` (boon, bane, opportunity, chaos), `factor` | Multiplies the weight of those room event types (0 = never) |
| `dungeonraid:rule` | `rule`, `amount` | Built-in rules: `vampiric`, `volatile`, `splitting`, `shielded`, `haunted`, `thorned`, `frenzied`, `isolation`, `glass`, `silence`, `echoes`, `greed`, `antagonist`… |

### Examples

**"Brutal": mobs hit harder and have more health, tier 3+**
```json
{
  "kind": "prefix", "group": "brutal", "name": "Brutal", "weight": 6, "min_tier": 3,
  "reward_value": [0.25, 0.4],
  "effects": [
    { "type": "dungeonraid:mob_attribute", "attribute": "minecraft:generic.attack_damage",
      "operation": "add_multiplied_base", "range": [0.2, 0.4], "scope": "all" },
    { "type": "dungeonraid:mob_attribute", "attribute": "minecraft:generic.max_health",
      "operation": "add_multiplied_base", "range": [0.2, 0.4], "scope": "all" }
  ]
}
```

**"of the Blind": players have Darkness, pays well**
```json
{ "kind": "suffix", "group": "darkness", "name": "of the Blind", "weight": 4, "min_tier": 2,
  "reward_value": 0.3, "effects": [ { "type": "dungeonraid:player_debuff", "effect": "minecraft:darkness" } ] }
```

**"of Storms": a Blood Surge always strikes 1–3 minutes in**
```json
{ "kind": "suffix", "group": "storm", "name": "of Storms", "weight": 4, "reward_value": 0.2,
  "effects": [ { "type": "dungeonraid:event", "event": "blood_surge", "delay_seconds": [60, 180], "name": "Blood Surge" } ] }
```

**Reward multiplier:** `R = min(max_reward, base_reward + sum of reward values)`. Above 1 it adds `round(R − 1)` loot rolls to chests and the boss and multiplies the payout.

## Runes (map currency) — `currency/<id>.json`

Any item can be a rune.

```json
{ "item": "dungeonraid:rune_of_addition", "action": "dungeonraid:add_modifier", "kind": "any" }
```

| Action | Effect | Refuses when |
|---|---|---|
| `dungeonraid:add_modifier` (`kind`: prefix, suffix, any) | Adds a random valid modifier | No free slot or nothing valid |
| `dungeonraid:remove_modifier` (`kind`) | Removes a random modifier | None of that kind |
| `dungeonraid:reroll_modifiers` | New random set, same count | No modifiers |
| `dungeonraid:raise_tier` | Tier +1, keeps modifiers that fit | Theme lacks the next tier |
| `dungeonraid:change_theme` | Another theme of the same tier | No other theme fits |
| `dungeonraid:reroll_values` | New rolls for every modifier | No modifiers |

**Example: diamonds add a prefix**
```json
{ "item": "minecraft:diamond", "action": "dungeonraid:add_modifier", "kind": "prefix" }
```
Players use it like any rune: map in the portal slot, the diamond beside it, Apply.

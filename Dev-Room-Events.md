# Room Events

The room events themselves are built into the mod; you control **which** run, **how often**, **from which rank**, and you can **force** them from maps or trigger your own.

## Settings — `config/raid/dungeonraid-events.toml`

```toml
[room_events]
per_stage_events = true    # one random event per stage
chance = 0.8               # chance a stage gets one
min_delay_s = 20           # earliest, after the stage clock starts
max_delay_s = 120          # latest
duration_seconds = 60
type_weights = ["boon=1.0", "bane=1.0", "opportunity=1.2", "chaos=0.8"]
theme_events = true        # theme-bound events (Sculk Growth in the Deep Dark)
```

- `random_events`: which events the random pick can choose.
- `event_ranks`: `event=rank` keeps an event out until the run owner has that rank. The list replaces the default, so copy it and change what you need.
- `[chests]`: `mimic_chance`, `loot_explosion_chance`, cursed chests, guardians; `ambush_chance` for the boss-death ambush.
- `[rival_raiders]`: `chance`, `chance_per_rank`, `max_chance`, `entity` (a pillager by default; any mob id).

Event ids: `blood_surge`, `frozen_dungeon`, `score_frenzy`, `inferno`, `cursed_sight`, `dungeons_gift`, `haste_surge`, `darkness_falls`, `elite_surge`, `treasure_goblin`, `golden_hour`, `bounty_hunt`, `fountain_of_fortune`, `pacifists_reward`, `the_hunter`, `collapse`, `mirror_images`, `bloodmoon`, `silence`, `glass_cannon`, `chain_reaction`, `gravity_shift`, `sculk_growth`.

## Forcing an event from a map

Use the `dungeonraid:event` effect in a [modifier](Dev-Modifiers-and-Runes):

```json
{
  "kind": "suffix", "group": "omen", "name": "of the Blood Moon", "weight": 3, "min_tier": 3,
  "reward_value": 0.25,
  "effects": [ { "type": "dungeonraid:event", "event": "bloodmoon", "delay_seconds": [60, 240], "name": "Bloodmoon" } ]
}
```

Or change the odds by event type with `dungeonraid:event_weight` (this is how *of Omens* allows only banes):

```json
{ "type": "dungeonraid:event_weight", "types": ["boon", "opportunity", "chaos"], "factor": [0.0, 0.0] }
```

## Your own event

Give the `event` effect an id the mod doesn't know, e.g. `mypack:meteor_shower`. Nothing built-in happens, but the **`map_event` hook** fires after the delay, with the event id. React to it with a function or a KubeJS script (see [Hooks and KubeJS](Dev-Hooks-and-KubeJS)):

`data/dungeonraid/tags/function/map_event.json`
```json
{ "values": ["mypack:meteor_shower"] }
```

`data/mypack/function/meteor_shower.mcfunction`
```
execute if data storage dungeonraid:event {event:"mypack:meteor_shower"} at @s run summon minecraft:fireball ~ ~12 ~ {ExplosionPower:0b,power:[0.0,-0.3,0.0]}
```

## A stage timer

```json
{ "type": "dungeonraid:run_timer", "minutes": [15, 8] }
```
Closes the run when time runs out with the boss alive (warnings at 5 min, 1 min, 30 s).

## Testing

`/dungeonraid event start <event|random>`, `/dungeonraid event list` (why each event can or can't roll), `/dungeonraid event stop`. `[debug] events = true` in the features config logs every decision.

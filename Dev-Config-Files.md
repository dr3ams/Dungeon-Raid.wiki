# Config Files

Config files are in `config/raid/` and are made the first time the game runs. They're per-installation switches and numbers; content (what exists) lives in datapacks. Every option has a comment in the file itself.

| File | What it holds |
|---|---|
| `dungeonraid-common.toml` | The controller, runs, death and rescue (`[death]`), rooms, locks and the generator (`[generator]`: corridors, shrines, waystones) |
| `dungeonraid-features.toml` | Feature switches and their numbers: `[raid]` (payout, rank, mob scaling, downed state, first-run calm, tier ladder…), `[messages]`, `[kills]`, `[combat]`, `[items]`, `[commands]`, `[shop]`, `[boons]`, `[uniques]`, `[discoveries]`, `[hazards]`, `[perks]`, `[cosmetics]`, `[debug]` |
| `dungeonraid-heat.toml` | Run heat and late-run escalation (`[heat]`), the pact runes (`[difficulty]`: `enabled`, `rank`, `health_per_level`, `damage_per_level`, `elites_per_level`, `heat_per_ranks`, `max_start_heat`, `death_ends_run`), plus theme hazard meters |
| `dungeonraid-events.toml` | `[room_events]`, `[chests]` (curses, guardians, mimics, loot explosions), `[rival_raiders]` |
| `dungeonraid-hall.toml` | The [Guild Hall](Guild-Hall): `[hall]` (`enabled`, `rank`, `return_after_run`, `party_radius`), `[members]` (hooded raiders, spectral in single player, overheard lines), `[bar]` (meal prices), `[extras]` (scrying pool, run echoes, party board) |
| `dungeonraid-bossphases.toml` | One section per boss: phase thresholds, damage, effect length, intensity and each boss's attacks |
| `dungeonraid-artifacts.json` | Each artifact: on/off, uses per run and per stage, its numbers |
| `dungeonraid-client.toml` | Client only: `[crates] animation_style` (`CHEST`, `WHEEL` or `ROULETTE`) for [Loot Crates](Loot-Crates); `[journal] button` (true), `button_x` / `button_y` (-1 = automatic, after FTB's sidebar icons when FTB Library is installed) for the [Raider's Journal](Raiders-Journal) button |

## Examples

**Turn off downed and revive**
```toml
# dungeonraid-features.toml
[raid]
downed_state = false
```

**Longer bleed-out, faster revive**
```toml
[raid]
bleed_out_seconds = 45
revive_seconds = 2
```

**Open every tier at any rank**
```toml
[raid]
tier_rank_gate = false
```

**Change when tiers open** (tier 1 first)
```toml
[raid]
tier_open_ranks = [0, 1, 2, 3, 4]
```

**Fewer room events**
```toml
# dungeonraid-events.toml
[room_events]
chance = 0.5
```

**Keep an event out until rank 4**
```toml
[room_events]
# The list replaces the default one: copy the default line and change only what you need.
event_ranks = ["inferno=1", "cursed_sight=1", "darkness_falls=1", "elite_surge=1", "pacifists_reward=1", "collapse=1",
               "the_hunter=2", "mirror_images=2", "bloodmoon=2", "chain_reaction=2", "sculk_growth=2",
               "silence=4", "glass_cannon=4", "gravity_shift=3"]
```

**Gentler heat**
```toml
# dungeonraid-heat.toml
[heat]
health_per_heat = 0.08
damage_per_heat = 0.05
```

**Use a coin item for tokens** (adds Withdraw / Deposit to the shop)
```toml
[raid]
currency_item = "mypack:raid_coin"
currency_item_value = 1
```

Score, XP, rank and token numbers are in the **payout datapack file**, not the config, so a modpack can ship them per world. See [Tiers, Ranks and Payout](Dev-Tiers-Ranks-and-Payout).

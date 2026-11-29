# Hooks and KubeJS

**Hooks** let your datapack or script react to what happens in a run: a mob dies, a room is cleared, a run ends. Every hook fires two ways:

1. **A function tag** `#dungeonraid:<hook>`: plain datapack functions, no mods needed.
2. **A NeoForge event** `com.dreams.dungeonraid.api.DungeonHookEvent`: for KubeJS or Java.

A hook only *reports*. To give score, run `/dungeonraid score add <player> <amount>` (or call `DungeonRaidApi.addScore(player, n)`).

## The hooks

| Hook | When | Player | Extra data |
|---|---|---|---|
| `player_entered` | Each Enter at the home controller | the player | `rank`, `raid_xp`, `xp_to_next` |
| `run_started` | The start room stands | — | |
| `stage_started` | Every stage starts | — | `time_limit` (s) |
| `stage_cleared` | The stage's boss room is cleared | — | |
| `room_entered` | First time each player enters each room | the player | `room`, `kind`, `room_file`, `pos` |
| `room_cleared` | A locked room opens | — | `room`, `kind`, `room_file`, `pos` |
| `mob_killed` | A dungeon mob dies | the killer | `role` (normal / elite / boss), `entity`, `entity_uuid`, `points`, `room`, `pos`, `kills`, `score` |
| `container_opened` | First opening of each container (before loot) | the player | `pos`, `block`, `loot_table` |
| `player_died` | A player dies in the run | the player | `pos`, `xp_lost` |
| `map_event` | An `event` effect's delay has passed | a random player inside | `event`, `event_data`, `inside` |
| `run_ended` | The run closes, payout done | — | `reason`, `seconds`, `stages`, `stages_cleared`, `players` (score, tokens, xp, kills, deaths, rank_up…) |

**Data in every hook:** `hook`, `run`, `region`, `owner`, `participants`, `home`, `stage`, `map` (theme, tier, reward, modifiers), and `player` / `player_name` when there is one.

## With a datapack (functions)

The functions run **as the player** (or the server when there's none), at permission level 2. The hook's data is in the command storage `dungeonraid:event`.

**Example: a level-up sound on every elite kill**

`data/dungeonraid/tags/function/mob_killed.json`
```json
{ "values": ["mypack:elite_chime"] }
```

`data/mypack/function/elite_chime.mcfunction`
```
execute if data storage dungeonraid:event {role:"elite"} run playsound minecraft:entity.player.levelup player @s
```

**Example: +5 score for every treasure room entered**

`data/dungeonraid/tags/function/room_entered.json`
```json
{ "values": ["mypack:treasure_bonus"] }
```

`data/mypack/function/treasure_bonus.mcfunction`
```
execute if data storage dungeonraid:event {kind:"treasure"} run dungeonraid score add @s 5
```

To inspect what a hook sends: `/data get storage dungeonraid:event` right after it fires. The config switch is `[raid] function_hooks`.

## With KubeJS 7

`kubejs/server_scripts/dungeonraid.js`
```js
const DungeonHookEvent = Java.loadClass('com.dreams.dungeonraid.api.DungeonHookEvent')

NativeEvents.onEvent(DungeonHookEvent, e => {
  if (e.getHook() !== 'mob_killed') return
  const data = e.getData()            // a CompoundTag
  const player = e.getPlayer()        // may be null
  if (player && data.getString('role') === 'boss') {
    player.tell('The boss falls!')
    e.getServer().runCommandSilent(`dungeonraid score add ${player.username} 25`)
  }
})
```

A fuller example ships in the mod's source: `docs/kubejs/server_scripts/dungeonraid_hooks_example.js`.

## For mod developers

- `RegisterDungeonExtensionsEvent` (game bus, once during common setup) registers new modifier effect types.
- `DungeonHookEvent` on the game bus for every hook above.

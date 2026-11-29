# Enemy Pools

An **enemy pool** is a weighted list of mobs. Each theme names three: `normal`, `elite` and `boss`. Any mob from any mod works.

File: `data/<ns>/dungeonraid/enemy_pool/<id>.json`

```json
{
  "entries": [
    { "entity": "minecraft:zombie", "weight": 10, "cost": 1 },
    { "entity": "minecraft:skeleton", "weight": 6, "cost": 2, "tags": ["ranged"] },
    { "entity": "minecraft:husk", "weight": 4, "cost": 3, "min_tier": 3,
      "nbt": "{Health:40.0f,attributes:[{id:\"minecraft:generic.max_health\",base:40.0d}]}" }
  ]
}
```

| Field | Meaning |
|---|---|
| `entity` | The mob's id |
| `weight` | How often it's picked |
| `cost` | Budget points it uses. A room with budget 10 spawns e.g. 10 zombies or 5 skeletons. |
| `tags` | Only spawns on markers with one of these tags (`ranged` for Ranged Spawn Markers) |
| `min_tier` | Only from this map tier up. [Heat](Heat) counts too: every 2 heat = one tier higher. |
| `nbt` | SNBT (or a JSON object) applied to the mob: name, health, gear, effects |

- Mobs with `nbt` don't get vanilla's random equipment.
- Bad entries are logged with their index and skipped; the rest of the pool still works.
- Every spawned mob also gets the tier's scaling, rank scaling, heat and map modifiers on top.

## Examples

**A named elite with gear that never drops**
```json
{ "entity": "minecraft:wither_skeleton", "weight": 2, "cost": 1,
  "nbt": "{CustomName:'\"Bone Warden\"',HandItems:[{id:\"minecraft:netherite_sword\",count:1},{}],HandDropChances:[0.0f,0.0f]}" }
```

**A vanilla mob as a boss** (the boss pool usually holds one entry)
```json
{ "entries": [ { "entity": "minecraft:ravager", "weight": 1, "cost": 1,
  "nbt": "{CustomName:'\"The Beast\"',CustomNameVisible:1b,Health:300.0f,attributes:[{id:\"minecraft:generic.max_health\",base:300.0d}],PersistenceRequired:1b}" } ] }
```

**Two possible bosses** (like the Sewer's Cistern King or Rat King): two entries in the boss pool; their weights decide the odds.

**Add a mob to a built-in theme:** copy e.g. `data/dungeonraid/dungeonraid/enemy_pool/cherry_shrine_mobs.json` into your pack at the same path and add an entry.

## Notes

- **Number types** in SNBT matter: `40.0f` (float), `40.0d` (double), `1b` (byte).
- Vanilla mobs drop no vanilla loot in the dungeon by default (config `[raid] vanilla_mob_loot`). Give them loot with loot tables if you want.
- The custom modelled bosses (`dungeonraid:deep_king`, `dungeonraid:hollow_regent`…) can be placed in any boss pool, but their phase effects are tuned for their own arena.

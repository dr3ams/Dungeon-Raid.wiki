# Shops and Merchants

There are three kinds of shop, each with its own file:

| Shop | Where | Refreshes | File |
|---|---|---|---|
| **Controller shop** | Home controller, Shop tab | After each run (per player) | `shop/<id>.json` (the config's `[shop] shop_file`, default `dungeonraid:default`) |
| **Provisioner** | Guild Hall, rank 2 | Midnight (per player) | `provisioner/*.json` (**all files are merged**) |
| **Dungeon merchants** | Merchant rooms in a run | Per merchant room | `merchant/<id>.json` |

You can also edit them visually in the [room editor's](Dev-Themes-and-Rooms#the-in-game-room-editor) Tools sidebar (Shops: Merchants, Shop and Provisioner).

## Controller shop — `shop/<id>.json`

```json
{
  "rotation": {
    "slots": 7,
    "refresh": "run_end",
    "groups": [ { "group": "rune", "count": 3 }, { "group": "consumable", "count": 2 }, { "group": "artifact", "count": 2 } ]
  },
  "offers": [
    { "price": 30, "always": true, "result": { "id": "dungeonraid:dungeon_map", "count": 1 },
      "functions": [ { "function": "dungeonraid:set_map", "tier": 1, "modifiers": { "min": 0, "max": 0 } } ] },
    { "price": 110, "always": true, "requires": { "rank": 2 }, "result": { "id": "dungeonraid:dungeon_map", "count": 1 },
      "functions": [ { "function": "dungeonraid:set_map", "tier": 3, "modifiers": { "min": 0, "max": 0 } } ] },
    { "group": "rune", "price": 12, "weight": 16, "result": { "id": "dungeonraid:rune_of_removal", "count": 1 } }
  ]
}
```

| Field | Meaning |
|---|---|
| `rotation.slots` | Rotating offers shown |
| `rotation.groups` | How many rotating offers come from each `group` |
| `price` | Vault tokens |
| `items` | Extra item costs: `[{"item": "dungeonraid:rune_of_fortune", "count": 1}]` (taken from the controller storage, then the inventory) |
| `always` | Always on sale (not part of the rotation) |
| `weight` | Weight in the rotation |
| `stock` | Purchases per rotation (−1 = unlimited) |
| `requires.rank` | Raid rank needed |
| `result` | The item (`id`, `count`) |
| `functions` | Loot functions applied to the item (`dungeonraid:set_map`, `dungeonraid:set_unique`, `minecraft:set_components`…) |

**Add an offer:** copy `data/dungeonraid/dungeonraid/shop/default.json` to your pack at the same path and add to `offers`. Or make your own shop file and point `[shop] shop_file` at it.

## Provisioner — `provisioner/<any>.json`

Every file in this folder is **merged**, so to add offers you only need a new file in your own namespace.

```json
{
  "groups": { "hazard": [1, 3] },
  "offers": [
    { "group": "hazard", "result": { "id": "dungeonraid:cooling_draught", "count": 2 },
      "tokens": 0, "supplies": 6, "items": [], "rank": 0, "weight": 10, "stock": 2, "hazard": "heat" },
    { "group": "map", "result": { "id": "dungeonraid:dungeon_map", "count": 1 }, "tokens": 120, "supplies": 4, "rank": 4,
      "weight": 10, "stock": 1, "repeat": true,
      "functions": [ { "function": "dungeonraid:set_map", "tier": 4, "modifiers": { "min": 1, "max": 3 } } ] }
  ]
}
```

| Field | Meaning |
|---|---|
| `groups` | `group: [min, max]` offers per day. Built-in groups: `unique`, `map`, `artifact`, `key`, `hazard`, `book`, `potion`, `vanilla` |
| `tokens`, `supplies`, `items` | The price (any mix) |
| `rank` | Raid rank needed (a map never shows below its tier's open rank) |
| `stock` | How many a player can buy that day |
| `repeat` | The offer may be picked more than once a day (each pick rolled again) |
| `hazard` | Only offered once the player has unlocked that hazard (`heat`, `frostbite`, `chill`, `overgrowth`, `failing_lamps`, `honey`, `petals`, `resonance`, `sludge`, `spores`, `alarm`) |
| `functions` | Loot functions applied when the stock is rolled |

How many offers a player sees per day is capped by the rank files' `provisioner_slots` (see [Tiers, Ranks and Payout](Dev-Tiers-Ranks-and-Payout)).

## Dungeon merchants — `merchant/<id>.json`

```json
{
  "name": "Wandering Smith",
  "offer_count": { "min": 4, "max": 6 },
  "offers": [
    { "price": 15, "result": { "id": "dungeonraid:repair_kit", "count": 1 }, "weight": 16, "uses": 3 },
    { "cost": [ { "id": "dungeonraid:rune_of_addition", "count": 3 } ],
      "result": { "id": "minecraft:diamond", "count": 1 }, "weight": 10, "uses": 2 }
  ]
}
```

| Field | Meaning |
|---|---|
| `name` | Shown above the merchant |
| `offer_count` | How many offers each merchant rolls |
| `price` | Vault tokens, **or** `cost`: item costs (one or two items) |
| `uses` | How often it can be bought |
| `weight` | How often the offer rolls |

A merchant room names its merchant with its `merchant` field (or a `merchant <file>` marker). A theme can have its own merchant room in its `merchant_pool`.

**Example: a theme merchant that sells for runes**
```json
{
  "name": "Crypt Peddler",
  "offer_count": { "min": 3, "max": 4 },
  "offers": [
    { "cost": [ { "id": "dungeonraid:rune_of_removal", "count": 2 } ], "result": { "id": "minecraft:totem_of_undying", "count": 1 }, "weight": 4, "uses": 1 },
    { "price": 20, "result": { "id": "dungeonraid:healing_salve", "count": 2 }, "weight": 12, "uses": 3 }
  ]
}
```
Then make a merchant room with `"kind": "merchant", "merchant": "mypack:crypt_peddler"` and list it in your theme's `merchant_pool`.

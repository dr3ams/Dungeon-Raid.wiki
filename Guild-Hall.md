# The Guild Hall

The **Guild Hall** is the Guild's headquarters, a candle-lit timber and stone hall in its own little world. Raiders meet there between runs. Every Guild screen is a real place in it, the Guild's members walk around as hooded raiders, and you can start runs from its map table. There is **one hall per server**: everyone who comes in sees the same hall and the same people.

> 📷 *Screenshot: the Guild Hall's common room*
<!-- ![Guild Hall](images/guild-hall.png) -->

## Getting there

The hall opens at **raid rank 1**, together with the [Guild](The-Dungeon-Guild).

- **⌂ Go to the Guild Hall** at the bottom of the Guild book (the controller's house tab).
- The same button at the foot of the [Raider's Journal](Raiders-Journal)'s chapters.
- **Go to the Guild Hall** beside *Close* on the run summary.
- `/dungeonraid hall`.

You can't go from inside a run. To leave, walk out through the **double door** behind the arrival point (or click *Leave the Hall* there), or press **⌂ Leave the Guild Hall** in the Guild book or the Journal. You go back to the place you came from.

The hall is a safe place: nobody gets hurt, nothing can be built or broken, containers stay shut, and falling into the void brings you back to the door.

## Stations

Walk up to a station and its name floats over it. Right-click it to use it.

| Station | Where | What it opens |
|---|---|---|
| **Contract Board** | common room, north wall | [Daily contracts](Provisioner-and-Contracts) |
| **Notice Board** | common room, north wall | [Guild Members](Guild-Members-and-Mercenaries): the board and hiring |
| **Map Table** | common room | Your own controller (see below) |
| **The Deep Cellar** | the bar | A meal for your next run |
| **Provisioner** | its counter (rank 2) | The [Provisioner](Provisioner-and-Contracts); its keeper opens it too |
| **Forge** | behind the Provisioner (rank 3) | The [Blacksmith](Blacksmith); the smith opens it too |
| **Banner Racks** | the armoury | The Guild book's banner page: [choose your banner](Banners) |
| **Mirror** | the wardrobe alcove | The [Wardrobe](Wardrobe), with your character in a mirror beside it |
| **The Ledger** | the library's lectern | [Uniques and the Ledger](Uniques-and-the-Ledger) |
| **Scrying Pool** | the scrying room | The runs going on now, and echoes of your own |
| **Party Board** | the entrance hall | Looking for a party |

*Back* on a station's page steps away from the station.

## The map table

The map table is a **controller of your own**. It works just like the one at home: the map slot, crafting with runes and pacts, the shop, storage, your party and Enter. Its storage is separate from your home controller's.

- **Right-click**: your controller. If you've joined someone's party at the table, you get theirs instead, so you can press Enter.
- **Sneak + right-click** (empty hand): accept a party invite, or Enter.
- Anyone in the hall can be invited, not only players standing next to you.
- When a run opened at the map table ends, you come back beside the table. A server can change that so you go home instead (`return_after_run`).

## Guild members

Every Guild member who is at the Guild is in the hall as a **hooded raider**: red cloaks for warriors, green for archers, steel blue for bulwarks, purple for bards. They go where their routine takes them, the same *Now:* you see on the Members page, and it changes every quarter of an hour:

- warriors spar in the yard, sharpen blades at the hearth or arm-wrestle at the bar;
- archers shoot on the range or sit fletching on a bench;
- bulwarks mend shields in the armoury or guard the door;
- bards tell stories at the hearth, tune a lute on a bench or collect rumours at the bar.

Members who are injured lie in the **infirmary**. Members away on an expedition, hired or missing are not in the hall.

- **Walk past** a member and you may overhear what he's up to.
- A gold **!** over a member's head means he has a favour to ask you.
- **Right-click** a member to talk: his greeting depends on how well you know each other. You'll also see what he's doing, your bond, the last map you ran together, and his expeditions and gear. From there you can **hire** him (as on the Members page) or hear the **favour** he asked you.
- In **single player** the members are spectral: see-through, with a faint glow.

## The bar: Well Fed

At **The Deep Cellar** you can order one meal, paid in supplies. You eat it when you walk into your next run, and its bonus lasts while you're in the dungeon:

| Meal | Supplies | For the run |
|---|---|---|
| Hearty Stew | 6 | +2 hearts of max health |
| Dwarven Ale | 8 | +10% attack damage |
| Honeyed Bread | 5 | +10% movement speed |

You can only have one meal ordered at a time.

## The training dummy

The yard's **training dummy** (a target for a head) never breaks. Every hit shows the hit's damage, the damage over the last ten seconds and per second, and your best hit. It's good for comparing weapons and gear.

## The scrying pool

- **In the depths now**: every run going on, whose it is, the dungeon and tier, the stage, how many players are inside and how long it's been open.
- **Your echoes**: your last five runs. Pick one and an **echo of you** steps out of the mist beside the pool, holding your weapon. It tells the run: the map and its pacts, each stage, the fights and bosses, how it ended, the score. Then it fades.

## The party board

**Pin a note** and everyone in the hall sees that you're looking for a party, with what's on your map table (tier, dungeon and pacts). Others press **Ask to join**, and you get a chat line with an **[Invite]** link: a normal invite to your map table party. The note comes down when your run starts, when you leave the hall, or after 15 minutes.

## For server owners

`config/raid/dungeonraid-hall.toml`:

| Section | Options |
|---|---|
| `[hall]` | `enabled`, `rank` (1), `return_after_run` (`hall` or `home`), `party_radius` (48, from the map table) |
| `[members]` | `enabled`, `ghosts_in_singleplayer`, `overheard`, `overheard_seconds` |
| `[bar]` | `enabled`, `stew_supplies`, `ale_supplies`, `bread_supplies` |
| `[extras]` | `scrying_pool`, `run_echoes`, `party_board`, `post_minutes` |

The building comes from the structure pieces listed in `data/dungeonraid/dungeonraid/hall/guild_hall.json`. A datapack can replace them. When the manifest's `version` goes up, or the hall is edited, the hall is placed again the next time nobody is in it. Operators can do it right away with `/dungeonraid hall reset`. To edit the hall by hand, see [the room editor](Dev-Themes-and-Rooms#the-in-game-room-editor).

# Commands

Operator commands (permission level 2) for building and testing content.

## Content checks

| Command | What it does |
|---|---|
| `/reload` | Reloads datapacks (Dungeon Raid files included) |
| `/dungeonraid validate` | Checks every theme, room and pool; names the file and the problem |
| `/dungeonraid room save <id> <kind> <from> <to>` | Saves a built room (template + room file) into `dungeonraid_custom_rooms` |
| `/dungeonraid test room <id> [rotation]` | Builds one room at your feet |
| `/dungeonraid test theme <theme>` | Builds a whole stage and takes you there |
| `/dungeonraid test stress <theme> <n>` | Checks that n stages all reach a boss |
| `/dungeonraid props` | Lists and highlights the props of the room you stand in |
| `/dungeonraid artifacts reload` | Rereads the artifacts config |

## Runs and events

| Command | What it does |
|---|---|
| `/dungeonraid status` | Your current run |
| `/dungeonraid event start <event\|random>` | Starts a room event now |
| `/dungeonraid event list` | Every event and whether it can roll in this run |
| `/dungeonraid event stop` | Ends the running event |
| `/dungeonraid boss <id> [0-3]` | Spawns a modelled boss at a phase |
| `/dungeonraid adminkit` | God-mode effects and netherite gear for testing fights |
| `/dungeonraid serverstats` | Opens **Server stats**: players, open runs, TPS and this mod's cost per tick. It only measures while the window is open |

## Players and progress

| Command | What it does |
|---|---|
| `/dungeonraid tokens <player> [add\|set\|take <amount>]` | Vault tokens (`take` fails if the balance is too low: usable as a price in scripts) |
| `/dungeonraid score add <player> <amount>` | Run score |
| `/dungeonraid rank xp <player> add\|set <amount>` | Raid XP |
| `/dungeonraid rank set <player> <rank>` | Sets the rank and shows the rank-up screen |
| `/dungeonraid unique list` / `unique give <id> [players]` | Uniques |
| `/dungeonraid discoveries <player> complete <theme> [times]` | Theme completions |
| `/dungeonraid discoveries <player> note <theme> <n>` / `reset` | Lore notes / reset |
| `/dungeonraid guild <player> marks add\|take <n>` / `marks reset` | Boss Marks (reset refunds every perk) |
| `/dungeonraid guild <player> banner mastery <banner> <runs>` | Banner mastery |
| `/dungeonraid guild <player> provisioner reset` | New Provisioner stock |
| `/dungeonraid guild <player> hone <runs>` / `runend` | Honing on the main-hand weapon |
| `/dungeonraid guild <player> intros reset` | Hazard introductions show again |
| `/dungeonraid guild <player> members return` / `members regenerate` | Guild roster |
| `/dungeonraid guild <player> merc clear` | Cancel a hire |
| `/dungeonraid guild <player> request` | A Guild member asks this player for a favour now (replaces a pending one) |
| `/dungeonraid hall reset` | Places the [Guild Hall](Guild-Hall) again from its structure pieces (after editing it, or when it got damaged) |
| `/dungeonraid editor hall` | Loads the whole Guild Hall into the room editor at your feet; Save writes every piece |
| `/dungeonraid tracker reset` | Resets the XP tracker panel (config `[raid] xp_tracker`) |

## Everyone

`/raidhelp`, `/raidstats`, `/dungeonraid stats`, `/dungeonraid lastrun`, `/dungeonraid journal [contracts|wardrobe|history]` (opens the Raider's Journal), `/dungeonraid hall` (go to the [Guild Hall](Guild-Hall)), `/dungeonraid hall leave`, `/dungeonraid hall invite <player>` (the party board's Invite link).

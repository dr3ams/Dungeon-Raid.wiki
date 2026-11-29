# Runs and Stages

A **run** is one trip into the dungeon. It's made of one or more **stages**; every stage is one map's worth of dungeon, ending in a boss.

## A stage

A stage is a chain of rooms built fresh when it opens:

1. You arrive in the **start room**. It has a **Return Waystone**: right-click it to go home *without* ending the run (come back with Enter).
2. Doors lead on. A purple **veil** in a doorway is a room not yet explored.
3. Step into a **combat room** and its exits lock (red locks) until every enemy is dead.
4. The HUD counts the rooms you've cleared. Clear enough and the **boss room** opens. Higher tiers need more rooms.
5. Along the way: corridors, shrines, treasure rooms, merchants, puzzles and secrets. See [Rooms](Rooms).

Kills, chests and events all add to your **score**.

## The boss

The boss hall holds the theme's boss. Bosses have three phases (at 75%, 50% and 25% health) and the room itself joins in. See [Bosses](Bosses).

When the boss dies:
- Its loot drops, and every player in the run gets a **Boss Mark**.
- Sometimes an **ambush** of mobs spawns behind a player. Stay alert.
- A **Boss-Room Controller** appears.

## The Boss-Room Controller: continue or end

1. **Pick a boon.** Every player gets their own offer of boon cards. Take one (or reroll for tokens). See [Boons](Boons).
2. Then choose:
   - **Continue:** insert a map and the next stage is built behind the exit door. You keep your score, boons and progress. Bring a spare map: bosses don't always drop one.
   - **End run:** everyone goes home and gets paid.

You can also use runes on the next map right there.

Every boss you beat adds **1 heat**: the next stages have stronger and more numerous mobs, and from stage 10 elites and enraged bosses. Deeper is richer and deadlier. See [Heat](Heat).

## How a run ends

- You press **End run** at a boss controller.
- Someone closes the run at the home controller.
- A stage timer runs out (some maps have one).

When it ends, every player who took part gets paid, even if they died or logged off: the reward waits for them.

## The payout

Your score becomes **vault tokens** and **raid XP**.
- Elites and bosses are worth much more than normal mobs.
- Maps with modifiers pay more (see the reward multiplier on the map).
- Higher ranks earn a little more per point.
- Boons, uniques and perks can add more.

A **run summary** pops up: score → tokens, raid XP, kills, run time, then elites, bosses, stages, deaths, boons and rank progress. If you ranked up, the **rank-up panel** shows what you just unlocked. `/dungeonraid lastrun` shows it again in chat.

## Dying

Dying doesn't end the run. You're sent back to the start of the current stage with your inventory, and lose a little raid XP. See [Death, Downed and Revive](Death-Downed-and-Revive).

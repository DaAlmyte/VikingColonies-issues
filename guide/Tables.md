# Tables

Some of what the colony knows is kept in plain tables that you, a server owner or another mod can add to. Since 1.10.0
there is one, `biomes`: which boss opens which land.

## Where they go

Put a file in `BepInEx/config/VikingColonies/tables/`, named after its table: `biomes.txt`. The mod's own rows are built
in, so an update can bring new ones. Your file only adds rows, or replaces the row with the same name in its first
column. The tables are read when a world loads, so a change counts from the next world you load.

On a server everyone uses the server's tables, so the file goes on the server. A player's own file counts only when they
play alone or host.

## How a row looks

One row a line, its columns split by `|`. Anything after a `#` is a note and is skipped. A row the mod can't use, such as
a land the game doesn't have or a word where a number goes, is left out with a line in the log, and the built-in row it
meant to replace stays. Check how you spell a boss's key: any key that starts with `defeated_` is taken, since other
mods' bosses have them too, and a misspelt one leaves that land shut.

## biomes.txt

The columns are the land, what opens it, the camp level at which its kinds join the colony's lists, and how dangerous it
is from 1 to 8.

- The land is the game's own name for the biome, written as one word: `BlackForest`, `Swamp`, `AshLands`.
- What opens it is the world key a boss sets when it falls, such as `defeated_gdking`, or `always`.
- The camp level and the danger are read by later updates (the mine, and trips in 2.0).

These are the built-in rows:

```
Meadows | always | 1 | 1
BlackForest | defeated_eikthyr | 2 | 2
Swamp | defeated_gdking | 2 | 3
Mountain | defeated_bonemass | 3 | 4
Plains | defeated_dragon | 3 | 5
Mistlands | defeated_goblinking | 4 | 6
AshLands | defeated_queen | 5 | 7
DeepNorth | defeated_fader | 5 | 8
```

A server that wants the Swamp open from the start would put this line in its `biomes.txt`:

```
Swamp | always | 2 | 3   # open from the first day on this server
```

A land counts as open for the colony once a player who may manage it has stood there and come home, and the boss in its
row has fallen. The camp's Saga says when that happens.

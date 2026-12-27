# Work areas (1.9.0)

A work area is a rectangle of ground you mark with two posts and give to a hut. Give one to a Forager's Hut and it
becomes that forager's garden. Give one to a Lumberjack's Hut and it becomes that lumberjack's wood. You can also mark
ground that nobody works at all: a place left as it is.

## Marking an area

The **Work area post** is in the hammer's Misc tab and costs 2 Wood. It needs no workbench, and it stands on its own.
A first post is a stake in a small cairn with a red cloth; its far corner is the same stake with a white cloth and no
stones, so you can tell the two apart from across the area.

1. Place the first post inside your colony. It sets the area's turn: the area's sides run along the way the post
   faces, in the hammer's usual steps. While you place it, two short arms on the ground show which way the area will
   lie, and the line under the crosshair says "A new work area: its first post".
2. Place a second post at the opposite corner. While you hold it, the rectangle it would make is drawn on the ground,
   and the line says how big it is ("Far corner of a new work area: 24 × 16 m"). Each side can be 4 to 48 m long
   (setting `Area.MaxSide`). The second post may stand outside the colony, so a wood can lie past the village.

A post that fits no waiting first post becomes a new first post, so finish one area (both posts) before you start the
next one beside it. Look at either post to see the area's name: "Brynja's garden", "Ulf's wood", "Left as it is",
"Work area (nobody's)" for an area given to nobody, or "Place its far corner" while a first post waits for its partner.

To make an area bigger or smaller, take its far corner down (you get the wood back) and place a new one. The area keeps
its hut. If the first post goes, the area ends and its far corner becomes a new first post, given to nobody, and turns red.

## Giving it to a hut

Press E on either post to open the area's window. It shows the area's size, who it's given to and how far away that hut
is, with a count of what's in it ("12 plants, 5 ripe" or "6 trees it can fell, 4 saplings growing, 3 bare spots").

The table lists the colony's Forager's and Lumberjack's Huts, each with its worker and how far it is. **Give** hands
the area to that hut. **Take it back** makes it nobody's again, and **Leave it as it is** keeps everyone off it (below).

- A hut has room for one area per level.
- The area must be near enough: within the hut's work radius and 20 m more (setting `Area.MaxDistance`). If you move a
  corner so the area ends up too far away, it goes back to being nobody's and its window says why.
- Only someone who manages the colony can give, take back or change its areas.

The hut's own window (Shift+E on the hut) lists its areas on the Hut tab, each with its size and which way it lies. Its
**Work areas** tab shows how many areas it has of how many it has room for, the colony's areas with **Give** or **Take it
back** in each row (an area another hut works is taken back there first), and the tick **Only in its areas**. With
it ticked, the worker works only in the hut's areas. With it unticked, they work in their areas first and then round
the hut as before. The tick starts on for a Lumberjack's Hut and off for a Forager's Hut. A hut with no area works
round itself as it always has, whatever the tick says.

A tree in a wood is felled only where its trunk can fall clear of your buildings with room to roll. Between two buildings less than about 12 m apart there is no such way, so trees there stay standing and the lumberjack plants nothing there; leave about 6 m between a wood and a long wall.

## The forager's garden

In their own garden a forager picks everything ripe that grows back and is ticked on the hut's **What to pick** list,
whoever planted it. Bushes, flowers and mushrooms you planted yourself count too, and that includes plants from other
mods such as Plant Everything. Giving them the garden is your say-so. The garden is picked before anything round the
hut, and it can lie past the hut's usual reach.

They never take a crop that doesn't grow back (a carrot, a turnip), never touch a Farm's field, and leave other
foragers' gardens alone. The garden grows back at the game's own pace: a forager picks what you would have picked
yourself. They don't plant, weed or fence it: the layout is yours.

## The lumberjack's wood

In their own wood a lumberjack fells every tree their axe can manage and the hut's **Trees** list lets them fell. The
"Leave trees near buildings" distance shrinks to 1.5 m inside a wood, since you marked the wood to be felled, but a tree
right against a wall still stays. Every fall is checked against the real shape of your walls, beams and posts, the two
area posts included, so a trunk never comes down on them. A tree with no safe way to fall is left standing.

They also try to drop each trunk clear of the other standing trees, so one felled tree doesn't knock the next one over.
Where no clear way exists, the tree falls the way it otherwise would.

With **Only in its areas** ticked (the default), they fell only in their own woods. The trees round the hut and in the
village stay. If the wood isn't loaded where the lumberjack is, they wait for it ("Its area isn't loaded here") rather
than start on the village.

### Planting the wood

A lumberjack plants saplings on their wood's bare ground, so a wood marked on an open meadow grows into a forest. They
use a grid of spots 5 m apart, nearest the hut first, and plant up to five spots a trip. Seeds come from their own hut's
chest. They plant the kinds ticked Replant on the Trees list in turn, each only where it grows. A Cultivator must be in
the colony's chests, as for replanting.

A spot is left bare if it's within 4 m of something you built, on a Farm's field or a building site, on rock, in water
or under a log, or if the grown tree would have no safe way to fall. Grown trees in the wood come first, then the bare
spots, then (with the tick off) the trees round the hut. When only saplings are left the hut says "Its wood is growing".

### Trees you planted

A tree that grew from a sapling a player planted remembers it. A lumberjack fells such a tree only inside a wood given
to their hut. Anywhere else they leave it, and when those are all that's left in reach the hut says "Leaving the trees
you planted. Mark a wood to fell those". Hover a tree you planted to see which: "Planted, in a marked wood: this one
gets felled" or "Planted: the lumberjack leaves it". On a server, a sapling planted by any player counts.

Trees that grew before 1.9.0 don't carry the mark, so they're felled as wild trees.

## A place left as it is

Give an area to nobody and press **Leave it as it is**: no forager picks and no lumberjack fells inside it, wild plants
included, whichever hut's reach it lies in. A lumberjack also leaves a tree standing if every way it could fall lands in
a garden or a place left as it is ("Leaving the trees that would fall into a garden or a place left as it is"). Use it
for a stand of trees you like by the longhouse or a meadow of flowers. A builder still clears a site you order inside
it, since that order is yours.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `Area.WoodCost` | 2 | Wood for one post (0-500) |
| `Area.MaxSide` | 48 | The longest side an area can have, in metres (16-96) |
| `Area.MaxDistance` | 20 | How far past a hut's work radius its areas may lie, in metres (0-60) |

On a server, all three are the server's. A smaller `Area.MaxSide` leaves areas already marked as they are.

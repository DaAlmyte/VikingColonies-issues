# Buildings

![The Lumberjack's Hut among the trees, with a lantern by the door](../pictures/1.5.1/01-lumberjacks-hut.jpg)

*The Lumberjack's Hut. Every hut is a Viking building made for its trade.*

A button whose name doesn't say everything (Sound the alarm, Hand over, Auto-hire, Do first, Send away, the guards'
Role and Orders, Keep in stock's − / + / × and others) tells what it does when you rest the pointer on it, in the
game's own tooltip box (1.7).

## Chieftain's Camp
- The colony's start: a camp round a fire (called the Town Hall before 1.5.1; only the name changed).
- Cost: 20 Wood, 10 Stone (settings `Town Hall.WoodCost`, `Town Hall.StoneCost`). Needs a workbench nearby.
- It founds a colony. On first build it adopts nearby settlers without a colony, then tops up to the starting settler
  count (4 by default). Later, any settler without a colony who comes inside its area joins too.
- **E** opens the 24-slot colony chest. Keep food here for newcomers; settlers eat from any colony chest. The chest
  keeps 10 food of any kind for newcomers to start with, and the next newcomer's meal once that's more (see its
  [Keep in stock](#keep-in-stock) list; once you change the list, it keeps what you set), and settlers eat food beyond
  that first.
- **Shift+E** opens the colony's window, in five tabs: **Overview** (it opens there, 1.5.1), **People**, **Work**,
  **Saga** and **The camp**.

  Along the bottom, **Sound the alarm** (1.3) sits on the left. Everyone in the colony shelters indoors as in a raid,
  and the guards gather round where you stood (each at their own spot) and fight any monster within 30 m of it (a call
  for help still brings them), for 5 minutes or until **All clear**. Players in the colony's area are told when it
  starts and ends. **Close** is in the middle. **Report a problem** (1.6: a small window with the bug form on GitHub or
  our Discord's #bug-reports, and where your bug report file is saved) and **Feedback** (1.4.2: our Discord or the
  feedback form, opened in your browser; nothing is sent from the game) are smaller, on the right. The window's size is
  a setting of your own, `Windows.Scale` (1.5.1).

  **With a controller** (1.7.0) the windows work as the game's own: the d-pad (or the left stick) moves a gold frame
  from button to button, A presses the framed one, LB and RB change the tab and B closes the window. The framed
  button's tooltip shows on its own, and a line under the window names the buttons. Pick up the mouse and the frame
  goes.
  - **Overview** (1.5.1) shows the colony at a glance, with a box for each part (1.6.0: big numbers, a bar of how full
    the camp is, green for what's well and orange for what needs you). The boxes cover its settlers (how many, of how
    many it may have, and the free beds); food in the camp's chest, what it keeps for newcomers and who is hungry; the
    colony's mood and the reasons that weigh most across it; what the next newcomer waits for and the food they'll
    eat; what the builders still need, with **Hand over**; and, while couriers carry, when the storehouse is full or
    couriers hold loads with nowhere to put them, with what to do. A **Danger** box shows while monsters are near, and a **Quick start** box
    until your first hut (1.8.0; see [Getting started](Getting-Started.md)).

    Since 1.7.0 the settlers' box also says who isn't working: "3 not working: 1 without a tool, 2 with nothing to
    do", orange when one of them needs you. A settler shows there once the same reason has lasted 30 seconds, so a
    short pause never counts. Click the line to see them on the People tab.

    **Signs over huts** (1.7.0): a hut whose work waits on you shows a small sign a metre above its roof, seen from up to 60 m (the
    nearest six). It shows the tool its worker needs (a sword over a Watchtower whose guard has no weapon), what a
    building site waits for (its wood), a full chest, or an orange mark over a hut with no worker while someone is free
    to take the job. A worker who is stuck, has nothing to do or has no job gives no sign. The signs hide while one of the mod's windows is open. A
    hut's own window says why its worker isn't working, in the same words as the People tab.

    **Signs by the doors** (1.8.0): hang the game's own sign (the hammer's Misc tab) within 2 m of a hut's door and
    leave it empty. About ten seconds later the hut's mark and short name appear on it, in white: an axe for the
    Lumberjack's Hut, a mushroom for the Forager's Hut, a sheaf for the Farm, a hammer for the Builder's Hut, a shield
    for the Watchtower, a crate for the Storehouse, meat for the Mead Hall and a bed for the Longhouse. Your own words on
    a sign are never changed; empty a sign to get the mark back. Only the player who hung the sign writes it, and only
    at a colony they may manage. Nothing of the mod's is saved with the sign, so it keeps its words if the mod goes.

    With the game's raven hints on (Settings, "Enable raven hints"), **Hugin's next step** shows too. It came in with 1.5.1.
    It runs through six steps for a new colony (a Builder's Hut, a job for a settler, a Longhouse, food in the camp's
    chest, a Watchtower, the camp's level 2), the last one done and the next, with what Hugin says of it. Each is read
    from the colony as it stands, so an older colony starts with what it has ticked off, and the block goes once all
    are done. Under the boxes (1.7.0) there's a small line, "Ideas, sneak peeks, help: our Discord"; a click opens the
    mod's Discord in your browser.
  - **People** is a table of every settler (1.7.0: name, job, what they're doing, where they work and their mood; a
    newcomer's reads *Settling in* for about a minute), ten a page. Settlers nobody is near show their last known
    status. Vanished settlers show as *Missing* and drop off after 3 in-game days.

    **Sort** (1.7.0) can also put the list in **needs you** order: those who can't work until you help come first,
    and their Doing column says why ("Needs a weapon in the Watchtower's chest", "No job: give them one in a hut's
    window"), orange when it's yours to fix. **Show me**, beside Send away, closes the window and pins your own map for
    a minute where the chosen settler is, or was last seen. Only you see the pin.

    Click a settler to see their page in the box under the list (1.5.1): who they are, their mood and why, their
    skills, their home, what they carry and their newest lines in the Saga. **Recall**, in that box, brings them at once
    to a free spot by the camp, wherever they are in the loaded world (stuck somewhere, or just far off), and they
    carry on with their work from there. Only players who may manage the colony (its owner, or players on a ward
    covering it) can recall.

    A settler marked *Missing* (their body is lost) gets **Bring back** instead, from the day after they went missing. The camp keeps what it needs of every
    member (name, looks, job, home, skills) and brings them back as themselves, empty-handed, if their body isn't
    anywhere in the world. The window tells how it went: back, back but gone indoors again (night or a raid), or why not
    (no free spot by the camp, not your colony).

    Settlers left behind by an old camp show here at once as "On the way from the old camp (here in about 4 min)"
    (1.7.0).

    **Send away** (1.7.0), beside Recall, says goodbye to a settler for good. Press it and it asks "Sure? Astrid leaves
    for good"; press again within 5 seconds. What they carry goes into the camp's chest first. If the chest has no room,
    nothing happens and the window says what to make room for. Then they walk out of the colony and are gone once
    nobody is near. A settler far away is gone at once; what they carried still comes to the chest, and anything that
    doesn't fit is put down beside it, as is anything while a player keeps the chest open. If the window says to try
    again, the settler or the camp was just changing hands between players' computers. The Saga says "Astrid left the
    colony." They don't come back, and there's no Bring back for them. Their clothes and a guard's armour were made for
    them, so they keep those. Only players who may manage the colony can send someone away, and not a settler marked
    *Missing*. A settler with "No colony" is on no camp's list: raise a camp beside them first, then send them away from
    its People tab.
  - **Work** (called Work orders before 1.5.1) lists every building, upgrade and repair the colony has ordered and not
    finished, in the order builders take them, eight a page, in a table (1.7.0): the order, what it becomes ("new",
    "level 2" or "repair"), pieces up of all, and how it stands (who is building it, what it needs, waiting for a
    builder, set aside).

    At the top, in a box, it shows what all open orders still need that the colony's chests don't hold and the builders
    don't already carry ("Still to bring: 15 Wood, 12 Stone"), with **Hand over** beside it (0.23). Hand over moves what
    the chosen order (or the first) still needs beyond the colony's chests and its builder's load from your bag into the
    camp's chest ("Handed over 12 Wood, 4 Stone"). When the camp keeps one of those items in stock, its own amount is
    topped up first, so the builder can still take what's short (0.26).

    Click an order to see its full description in the box under the list, with its buttons:
    - **Do first** makes builders take it before everything else, even their own hut. A builder busy elsewhere comes
      over within seconds. The order builders take first is tagged in the list. On an order marked first the button reads
      **Not first**: press it to take the mark off, and builders take it in its usual place again (an order you marked
      earlier, if any, is then the first one). If it waits on you (materials, a tool, a higher Builder's Hut), they still
      set it aside after a minute and work on something else, and the button reads Do first again meanwhile. Press Do
      first once you've helped and they come back at once.
    - **Set aside** means no builder takes it until you press **Resume** (a builder on it leaves it at once). Handy for
      an order you can't supply yet.
    - **Cancel the upgrade** works as in the hut's window, only before the builder has changed anything.
    - **Leave as it is** (in its place for a repair) means the missing pieces aren't put back, and aren't asked for
      again.
  - **Saga** shows, in a box, what happened in the colony, newest first, twelve lines a page: who came to live here, who
    died and how, which huts were built or went up a level, who started or left work where, and who was called back or
    got boxed in and was moved out. The last 60 lines are kept with the camp. Beside it sits **the colony's deeds**
    (1.5.1), a table of today and all time: trees felled, harvested and foraged, items carried, pieces mended,
    buildings built, raids held off and settlers lost. Counting began with 1.5.1, so an older colony starts at 0.
    **What the colony knows** (1.10.0) lists the lands open to it, the ones you've stood in that still wait for a boss
    ("Swamp (beat The Elder)"), and how many kinds of wild plants, tree seeds, ores and metals have reached its chests.
    A land opens when the boss before it has fallen (see [Tables](Tables.md)).
  - **The camp** has two boxes side by side (1.7.0; before, two parts one at a time). **Levels** shows the camp's level
    and its next (below), and What's built round its chest. **Keep in stock** (0.21) shows what its chest keeps, as on
    every hut (below). To start, it holds Food (any) × 10, for newcomers.
- Its colony area is a 50 m circle at level 1 (setting `Colony.ColonyRadius`), 10 m more per level. Job huts can only
  be built inside it.
- The camp goes from level 1 to 5 (1.4, the Hall of Trophies). **Shift+E › The camp** shows its level, what it gives,
  and what the next level needs and gives:

  | Level | Show the camp | Materials (from its chest, used up) | Colony area | Settlers | Huts up to |
  |---|---|---|---|---|---|
  | 1 | none | none | 50 m | 10 | level 1 |
  | 2 | Eikthyr's trophy | 40 Wood, 20 Stone, 10 Deer Hide | 60 m | 15 | level 2 |
  | 3 | The Elder's and Bonemass's trophies | 40 Core Wood, 40 Stone, 20 Bronze, 20 Iron | 70 m | 20 | level 3 |
  | 4 | Moder's and Yagluth's trophies | 40 Fine Wood, 30 Silver, 20 Black Metal | 80 m | 25 | level 4 |
  | 5 | The Queen's trophy | 30 Yggdrasil Wood, 40 Black Marble, 10 Refined Eitr | 90 m | 30 | level 5 |

  - To show a trophy, hang it on an item stand within 10 m of the camp, or put it in its chest (levels 3 and 4 need two
    trophies), then press **Raise to level N**. A Forsaken your world has already beaten counts without its trophy
    ("beaten in this world"), so trophies already on the sacrificial stones needn't be won again
    (`Town Hall.BeatenBossesCount`). The trophy isn't used up; take it to the sacrificial stones afterwards if you
    like. The camp tab also lists every Forsaken's trophy shown at the camp now.
  - Newcomers stop at the level's number of settlers (never past `Colony.MaxSettlers`); nobody leaves.
  - A hut can be upgraded to the camp's level at most ("Upgrading to level 3 needs a level 3 Chieftain's Camp"), besides
    needing a Builder's Hut of that level, so each camp level opens the next age of huts. Huts already higher keep their
    level.
  - **Raise every hut to level N** (1.9.0), on the camp's Hall and Work orders tabs, orders every hut up to the camp's
    level in one go: the Builder's Huts first (they decide what the others may reach), then the hut nearest the camp,
    one order every few seconds so your builders take them in that order. The first click shows the whole cost and what
    the chests still lack; a second click within 5 seconds starts it. A hut whose next level has no room waits a minute
    and is tried again (the Hall tab says why), a hut you cancel leaves the list, and **Stop raising every hut** ends it
    (orders already placed stay). It needs a Builder's Hut, and only players who may manage the colony can use it. It
    takes the huts loaded around you when you click: huts far off in a Watchtower's circle may need another click from
    nearer. When every hut stands at the new level, the Saga says so.
  - The camp's chest gets a row more per level (`Storage.RowsPerLevel`).
  - Only players who may manage the colony can raise it. The Saga records it, and everyone in the colony's area is
    told. Costs and numbers are settings (`Town Hall.Level2Cost` …, see [Settings](Settings.md)); `Town Hall.Levels =
    false` turns levels off (the colony as before 1.4).
  - A Chieftain's Camp from before 1.4 is level 1. A new camp that takes over a colony keeps the level it had reached.
- **When you beat a boss** (1.9.0), the colony hears of it and waits for you to come home, for up to three days. Come
  within 30 m of the camp or a settler in daytime (walking in, through a portal or waking in your bed all count) and
  the settlers near you turn and cheer, three call out over their heads, and the Saga writes that the colony welcomed
  you home. With other players on the server, the colony waits for whoever carries the boss's trophy. That evening, at
  the colony's gathering, the settler who has lived there longest stands and raises two cups, one to Odin and one to
  you (to "the chieftain" if nobody came home with the trophy in time). A camp founded after a boss fell holds no party
  for it. Settlers talk about the homecoming for two days.
- Colony buildings aren't destroyed by falling trees or rolling logs; monsters can still damage them.
- Only players can damage the camp's chest. Monsters, raids, fire and stray rocks can't break it. You can still remove
  it with the hammer; the Ashlands' heat and lava, the Deep North's cold and a collapse (no support) can still destroy
  it, like any building.
- If the camp is lost anyway, the colony lives on for 3 in-game days (setting `Colony.TownHallGraceDays`, 0–10). Its
  settlers keep their jobs and its huts keep working, and the huts say "The Chieftain's Camp is gone: raise a new one
  here within N days to keep the colony". A new camp raised among them in that time takes the colony over: the same
  settlers, huts and orders, and no newcomers. After that, settlers lose their colony and job as before, and the next
  Chieftain's Camp founds a new colony. With `TownHallGraceDays = 0` a colony ends 30 seconds after its camp is gone.

## The camp's fire, seats and trophy racks (1.4)
- The place the colony gathers: a camp site round one fire. The builder puts it up round the camp's chest (the chest
  stays where you put it, at the back of the camp under its shelter, facing the fire), and it grows with the camp's
  level:

  | Camp level | What it adds |
  |---|---|
  | 1 | a shelter over the chest (6 m wide, open to the fire), a fire pit in front of it, two standing torches |
  | 2 | sitting logs round the fire, a shelter on its left with two trophy stands, the colony's banner pole at the camp's way in |
  | 3 | the fire becomes a bonfire; a chieftain's stone seat across it; a shelter on its right with two more trophy stands |
  | 4 | shingles on the shelters, a third trophy stand in each, dvergr lanterns at their fronts |
  | 5 | grausten pillars under the shelters, lava lanterns where the torches stood |

- Trophies hung on the shelters' stands are within 10 m of the camp's chest, so they count for raising the camp.
- In the evening the colony gathers at the camp's fire before any other burning one, and settlers keep it fed with wood
  from the colony's chests.
- A new Chieftain's Camp orders its fire and seats at once, and a builder puts it up after the huts (you can move its
  order first in Work orders). A Chieftain's Camp from before 1.4 gets none until you press **Build the camp** in its
  window's The camp tab.
- Raising the camp a level orders what's built for it. That order waits while pieces of yours stand where it goes (the
  builder never takes down your buildings), or for a Builder's Hut of that level; The camp tab says what it waits for.

## Lumberjack's Hut
- Cost: 20 Wood (setting `Lumberjack Hut.WoodCost`). It needs a Chieftain's Camp nearby instead of a workbench, and it
  only shows in the hammer while you stand well inside a colony's area (within about 44 m), so the hut lands inside it.
  A hut outside every colony (its camp was destroyed) says "Build near a Chieftain's Camp" and joins as soon as a
  Chieftain's Camp is in range.
- **E** opens 18-slot storage, where the lumberjack delivers wood and seeds and fetches seeds for replanting.
- Inside, along the right wall, is a workbench (1.5), raised to level 2 by the chopping block by the door, so you have
  somewhere to repair your axe. A Lumberjack's Hut built before 1.5 gets it at its next upgrade; one already at level 5
  keeps its old layout, its chopping block only for show. From level 2 (1.7) the adze stands in the woodshed, and from
  level 3 the tool shelf hangs on the cabin's left wall, making it a level 3, then a level 4 bench.
- Put a Cultivator in its storage, or any of the colony's chests, to let the lumberjack replant (it isn't used up). The
  hut window shows "Fells 5 of 6 kinds, replants 3 · Replanting: on" ("needs a Cultivator in the colony's chests", "off
  in the settings").
- **Trees…** (0.22, in place of the replanting list; MineColonies' Saplings tab) gives a line per tree kind (Beech,
  Birch, Fir, Pine, Oak, Ancient tree…, and a mod's trees by name) with two ticks. **Fell** lets the lumberjack cut
  that kind down; it's ticked for every kind their axe allows, and if you untick one they leave those trees standing.
  **Replant** makes them plant the ticked kinds' saplings in turn where they fell a tree. It's greyed for a kind with no
  sapling, that doesn't grow there, or whose grown tree needs a better axe ("replanting needs a level 3 hut"). Your
  replanting choices from before 0.22 are the Replant ticks.
- **Stop at** (0.22) offers "no limit", 200, 500 or 1000 Wood. With that much Wood in the colony's chests they rest
  ("Enough wood") and start again below it.
- **Shift+E** shows the worker (name and status), **Hire**, **Fire** and **Auto-hire** (on by default: a hut without a
  worker hires a jobless settler by itself). Firing switches auto-hire off so the same settler isn't re-hired at once.
  A hut hires only from its own colony, the camp nearest to it when it was placed. If the jobless settlers belong to
  another camp of yours, Hire says so (1.10).
- Destroying the hut makes its worker jobless after about 30 seconds. A building has to be missing that long to count
  as gone, so one that is still loading isn't mistaken for a destroyed one.
- **Take down** (0.23, any finished hut's window; click twice, "Sure? Take it down") sends a builder to take its
  building down from the top (with any leftovers of an older level), as they take old pieces away in an upgrade, and the
  materials go to their hut. They clear nothing round it first. It is ordered only when all of the hut is loaded
  ("Come closer…"), so no piece stays standing out of reach (0.26). When the last piece is down, what still lies of its
  materials on the hut's own ground goes to the camp's chest (a pile of yours beside it stays). The hut's chest goes
  too: its contents into the camp's chest (what doesn't fit drops by the hut), and its worker is let go, and the saga
  says "the Forager's Hut was taken down". The window says "Being taken down (12 of 30 pieces left)", and Work orders
  shows it as "take down". Only players who may manage the colony can do it, and never to the camp.

  **Cancel take down** (on its window or Work orders) stops it, and what came down is put back as a repair. While it is
  taken down it can't be upgraded. Your own pieces resting on the building (a bench on its floor, a torch on its wall)
  fall when it comes down, as in the game. The first click says so ("Your Bench and 2 more rest on the building and will
  fall when it comes down: move them first to keep them"), so you can move them first (1.6).
- A new hut only hires once the builder has finished its building. Huts from before 0.3.0 keep working and have a
  **Build** button.
- (1.10) While you place one, a line under the crosshair says how many trees a new hut's axe could fell within its 40 m:
  "In reach (40 m): 34 trees it can fell (Pine 22, Beech 12)". Under twelve the line turns orange and ends "little to
  do here". Trees by your buildings aren't counted, since the lumberjack leaves them standing. Its window says the same
  at the hut's own reach and axe, and counts the kinds you unticked under **Trees…** apart: "Trees it can fell in reach:
  34 (Pine 22, Beech 12) · 6 of kinds you keep (see Trees…)".

## Builder's Hut
- Cost: 20 Wood (setting `Builder Hut.WoodCost`). Needs a Chieftain's Camp nearby, like the Lumberjack's Hut.
- It hires a builder straight away. They build their own hut first, then every other hut's building in the order the
  huts were placed. Until their own hut first stands, they stay at it while it waits on you (1.6), as a MineColonies
  builder does. They go elsewhere meanwhile only when another site has everything it needs, or when the wait isn't one
  you can answer there (a tree or rock above level 1, no support, out of reach). **Do first** or **Set aside** in the
  camp's Work tab sends them elsewhere at once. **Shift+E** shows the worker, what they're working on, and how many
  buildings wait.
- **E** opens 18-slot storage. Put building materials here; they also take from the camp and the other huts.
- Its workbench (1.5) is yours to use. From level 2 it stands in the covered yard, with its chopping block, adze and
  (1.7) tanning rack beside it (a level 4 bench). From level 3 the tool shelf hangs inside the workshop on the same
  wall, making it a level 5 bench. The artisan table (level 4) stands inside the workshop, where the bench was, and at
  level 5 (1.7) the artisan press beside it raises it to level 2. A Builder's Hut built before 1.5 gets this at its next
  upgrade. One already at level 5 keeps its old layout, where the upgrades don't reach the bench and the artisan table,
  out in the open yard, is too exposed to use.
- **Hand over** (0.23, on its Hut tab; MineColonies' arrow) moves what their current order (or the colony's first)
  still needs beyond what the colony's chests hold for them and what they already carry (0.26) from your bag into this
  chest, as much as you carry ("Handed over 12 Wood, 4 Stone"). Equipped items stay with you. Your own crafted or
  partly used items go in as they are (1.10.0), and settlers take plain items from a chest before ones you crafted.
- A site that waits on you (a tree or rock above their level, a tool, materials, something in the way) holds them for a
  minute at most when there is other work (their own hut before it first stands: see above). They build another hut
  (their own first) and come back after five minutes, once they are free or that hut waits on you too. They say why
  (1.6): a player nearby (in multiplayer, the one whose game runs that builder) is told "Ragnar leaves the Lumberjack's
  Hut for now: it needs Flint. Back in 5 minutes", and for those five minutes their hover says "Waiting for Flint at the
  Lumberjack's Hut, working here meanwhile" (the Work tab's row says what it needs). If only a builder from a higher
  Builder's Hut can go on with it, they leave even with nothing else to do, and their hover says "The Lumberjack's Hut
  waits for a builder from a higher Builder's Hut". Otherwise, with nothing else to do, they stay at the site and carry
  on as soon as you have helped.
- Every hut's window shows its building: "Under construction: 12 of 29 pieces" (or "Being repaired: 2 pieces to put
  back"), the builder's name, what they need, and pieces they left out (underground at this spot, or they kept
  falling).
- With nothing to build, the builder mends damaged colony buildings, the worst-damaged first. Pieces a troll or a fire
  broke off a finished hut are put back as a repair order, while the hut keeps working. A piece you take away with your
  hammer stays away. See [Settlers and jobs](Settlers-and-Jobs.md#builder).

## Forager's Hut
- Cost: 20 Wood (setting `Forager Hut.WoodCost`). Needs a Chieftain's Camp nearby.
- It hires a forager once its building stands (see [Settlers and jobs](Settlers-and-Jobs.md#forager)). They pick what
  grows wild within 40 m (10 m more per level) and grows back, and fill the hut's chest with food the colony eats and
  herbs such as dandelions and thistles for you.
- **E** opens storage. **Shift+E** shows the worker, their status, what the hut's level gives and how many kinds they
  pick. **What to pick…** opens the hut's list, with a tick per kind, where it grows and whether it's food. Everything
  is ticked to start except flint and branches (tick them if you want piles of them); untick what you don't want (each
  hut has its own list).
- (1.10) While you place one, a line under the crosshair says what it could pick within its 40 m: "In reach (40 m): 16
  plants to pick (Raspberries 12, Mushroom 4)". Under six the line turns orange and ends "little to do here". Its
  window says the same at the hut's own reach, with how many are ripe and when the next one is: "In reach: 12 plants,
  3 ripe, the next ripe in about 2 days". A bush you planted counts, unless it's on a Farm's field.

## Farm
- Cost: 20 Wood (setting `Farm.WoodCost`). Needs a Chieftain's Camp nearby.
- It hires a farmer once its building stands (see [Settlers and jobs](Settlers-and-Jobs.md#farmer)). They work only the
  fields you mark with **field markers** (below), as in MineColonies: a Farm has no ground of its own (since 0.20.1).
  Place a marker near the Farm, choose its crop and size, and the Farm takes it, with one field per level (1 at
  level 1, 5 at level 5). With no field the Farm's window says "No field yet" and the farmer says "Needs a field".
  Crops that grew round a Farm before 0.20.1 are yours to harvest.
- (1.4.3) A field in the Farm's own yard (on its site, outside its walls) is worked like any other, since a finished
  Farm's yard is farmland. While the Farm is being built or upgraded its yard is building ground, and the builder clears
  what grows there (ripe crops are picked first). A Farm whose fields have no free ground says so: "Its field has no
  free ground (too near a building or water?)".
- Put seeds in its chest (**E**) and a Cultivator in it or any of the colony's chests. That means carrot, turnip or
  onion seeds, barley, flax, whatever the ticked crops need. The harvest comes back to the chest as food the colony
  eats.
- **Shift+E** shows the worker, how many fields it works per level, and how many crops it grows. **What to grow…**
  opens its list, with one tick per crop the game's Cultivator can plant, and its seed. Crops that don't grow where the
  Farm stands are greyed. Everything that grows there is ticked to start. Like every hut's list it shows 12 lines a
  page, with how many are ticked and the page under them ("8 of 12 ticked · page 1 of 2"); **< Prev** / **Next >** turn
  the pages. Tick both Carrot and Carrot seeds and the Farm grows its own seed.
- With PlantEverything (or another mod that lets the Cultivator place bushes), its berry bushes, mushrooms, thistle and
  dandelions are on the list too, unticked until you tick them, with their price ("seed: 5 Raspberries"). Ticked, the
  farmer plants a bush on a free plot for that price from the Farm's chest, picks it whenever it's ripe and leaves it to
  regrow. A bush takes its plot for good; take it away with the hammer to plant crops there again.
- The Farm window's **Fields** tab says "Fields: 2 of 3", then lists every field of the colony, nearest first, with
  **Assign** / **Leave**, and a tick, **New fields join this Farm by themselves** (on).

## Memorial stone (1.5.1)
- Where the colony remembers its fallen: a tall carved stone of our own (1.10.0; one of the game's runestones before
  that). Each stone carves its fallen in runes up its ribbon, oldest first, about ten names; a settler who came back
  keeps their runes, unpainted. When a stone is full, its hover says how many more it can't hold. Stones already raised
  take the new look; if one now faces a wall, take it down with the hammer and raise it again. It lists every
  settler the colony has lost, their trade, the day and how. Build it from the hammer's Misc tab, inside a colony you
  may manage (the camp is its station), one per colony ("The colony already has a memorial stone"); it costs 20
  Stone (`Memorial.StoneCost`). E reads it like a runestone, 20 lines a page, newest first. See
  [Settlers and jobs](Settlers-and-Jobs.md) for the fallen return.

## Field markers
- A **scarecrow** (1.7.0; a sign before) in the hammer's **Misc** tab (setting `Field.WoodCost`, 4 Wood), placed inside
  a colony's area like the huts. It marks a square field round it, turned with it: plots 1.25 m apart, its own spot
  left out. While you place one, and while you look at one with the hammer or the Cultivator, its square shows on the
  ground.
- Look at it to read the field's crop ("Carrots", or "Mixed crops" for the Farm's list), its size and its Farm.
- **E** on it opens its window, with how its plots stand under the title (growing, ripe, bare). **The field** sets the
  crop (**Crop…** gives the Farm's list, or one crop; crops that don't grow there are greyed, a bush shows its price)
  and the size (**−** / **+**: 3×3, 5×5, 7×7, 9×9 or 11×11 plots, 8 to 120; a new one is 5×5). **Worked by** names the
  Farm that works it, or why none does, with **Assign to a Farm** / **Leave it**.
- A new marker joins the nearest Farm of its colony that takes new fields by itself and has room. With none, it says
  "No Farm" until one has room (upgrade a Farm, or build another; a Farm being upgraded takes fields too).
- A field you took from its Farm with **Leave it**, or gave a Farm with **Assign**, stays as you set it, and new fields
  joining by themselves don't move it. If its Farm is taken down, it joins another with room by itself.
- Only players who may manage the colony place a marker in it or change one; anyone may look. Removing it ends the
  field, and what grows there stays, for you.

## Watchtower
- (1.1) Cost: 20 Wood (setting `Watchtower.WoodCost`). Needs the colony nearby, as every hut: within the colony's area
  (see [The colony's area](#the-colonys-area)).
- While you place one (1.8.0), a white ring shows the land it would add to the colony and a blue one its guards' watch.
- It hires a guard once its building stands (see [Settlers and jobs](Settlers-and-Jobs.md#guard)), with two at level
  3–4, three at level 5 (1.2), each at their own place by the door. They keep watch and fight monsters that come near
  the colony with the best gear in its chest (copies, the items stay in the chest):
  - **Role** (its window's button, 1.2): **Warrior** (to start) takes the best melee weapon (a club, an axe, a sword, a
    spear, an atgeir, a mace…) and a shield with a one-handed one. **Archer** takes the best bow or crossbow that has
    its ammunition in the chests (arrows, bolts), and that ammunition (never used up). Tools, torches and things
    thrown are left alone.
  - **Armour** (1.2): the best helmet, chest, legs and cape in the chest, worn in place of their trade's clothes. It
    protects them as a player's armour does.
  - With nothing in its chest they take the best in the colony's other chests; with nothing anywhere they say "Needs a
    weapon in the Watchtower's chest" (an archer: "a bow and arrows") and shelter like anyone.
- It pushes the colony's border out, as MineColonies' guard towers do. Once its building stands, the ground 25 m round
  it (5 m more per level, 45 m at level 5) is part of the colony's area, so you can build huts by it. A Watchtower in
  the area can stand at its edge, and the next one at the edge of that, so the colony grows tower by tower, up to
  `Colony.MaxReach` (150 m) from the camp. Of a tower near that edge only the part of its circle within reach counts
  (none when less than 10 m is left; its guard still keeps watch). Upgrading or repairing a tower never takes its
  ground away.
- **Orders** (1.3, its window): **Patrol** (to start: rounds of the colony's buildings) or **Hold post** (no rounds, a
  gatehouse). With Hold post the guards stand in front of the tower's door, or at its guard post, and keep to their watch:
  a call for help past their patrol doesn't pull them away, though they fight what comes at their post (the alarm still
  calls them).
- **Guard post** (the hammer's Misc tab, Wood 4 and a Leather scrap): a round shield on a pole with two spears crossed
  behind it, on a small stone base, built where a tower's guards should stand. It can stand anywhere in your colony's
  area, even far from the tower, at a gate or the swamp's edge. While you place it, a blue ring round it
  shows the ground its guards will keep watch over ("Guards keep watch 25 m round this post"), and the colony's own area
  shows in white beside it. It joins the nearest Watchtower that has no post yet; a tower has one post. Its guards walk
  out to it and keep watch round it: monsters near the post are theirs, and on Patrol their rounds take in the huts
  near the post. With Hold post they stand side by side in front of it. Hurt or unarmed, they head back to the tower to
  heal or wait for a weapon; with the tower far off, they go as far as the ground round you reaches and rest there. They stay at the post when you're there and the tower is far behind you, and when you come
  back from a trip straight to the post they're already there or walking in. **E** on the post shows which tower it
  belongs to, with **Next tower** to give it to another tower that has no post. **Guards to the tower** in the tower's
  window sends the guards back to its door; the post then stays with no tower until you press Next tower on it. Outside
  your colony a guard post can't be placed. Take the post down and the guards go back to the tower; take the tower down
  and within a minute the post joins another Watchtower of the colony that has no post, or the next one built. Orders changed at the tower reach a guard out at a far post
  the next time you're near them both; the tower's window says so. A post someone chose with the old Post here (before
  1.7.0) keeps working until you build a guard post for that tower.
- No monsters spring up within a finished tower's circle (1.3), as by a workbench or a fire (setting
  `Watchtower.StopsSpawns`).
- **E** opens storage (the guards' armoury). **Shift+E** shows its guards ("2 of 2: Ulf (Fighting 12, 7 kills): On
  watch; …"), Hire, Fire (one at a time), Auto-hire, Recall, **Role**, **Orders**, where its guards stand (with **Guards to the tower** while
  they stand at a post), what the tower's level
  gives ("keeps watch and holds the border 25 m around"), and Keep in stock.

## Storehouse
- (1.5) Cost: 20 Wood (setting `Storehouse.WoodCost`). One per colony, and it needs a **Builder's Hut** in the
  colony to build it (placing says so in red otherwise). Within the colony's area, as every hut.
- A Norse storehouse stands up off the ground on posts, with a stair to its door (levels 1-2; a store room on a stone
  base behind from level 3). Its outline starts 0.75 m up while you place it, so it stands on its posts. Lower it
  with Page Down (the Placing keys) if the ground there is higher, and if it turns red as "too high", lower it a step.
- The colony's store is its own chest and every chest standing inside its walls, both the ones its design brings and any
  you place in it. Your personal chests, carts and ships don't count, nor do other huts' chests, nor a chest on the
  ground under its floor. A chest you place inside joins within a few seconds; one you take away leaves. Chests you
  place inside don't stop its upgrades. Like all your own pieces (1.6, "Levels and upgrades" below) they stay where
  they are, or the builder takes an empty one down and puts it back. The upgrade waits only for one where a new piece
  goes, or a full one that would have to come down, and its window names it.
- The builder looks in its own hut first, then the storehouse, then the camp, then any colony chest. Meals come from the
  storehouse first, then the camp, then the nearest chest. A worker whose hut chest is full takes the load to the
  storehouse, and to the camp only when the storehouse is full. Everything that counts the colony's chests counts it
  too: the lumberjack's Stop at, fires, Keep in stock, a ballista's ammunition.
- **Shift+E** opens four tabs.
  - **Hut** shows its level, its couriers, and how many chests its store has.
  - **Needs** is the colony's shopping list, one line per building short of something: "Farm: 20 Wood, Ulf is bringing
    it", "waiting for a courier", "only in the camp, which couriers don't take from", "no room in its chest" or "nobody
    has it". Under them is **Bring: 40 Iron, 10 Food (any)**, what nobody in the colony has.
  - **Keep in stock** is for its own chest, as on every hut.
  - **Stock** shows what all the colony's chests hold, most first, each with where most of it lies ("40 Wood (most in
    the Lumberjack's Hut)").
- When it's taken down and a courier is hired, its couriers first carry what the chests inside hold to the colony's
  other chests (a building short of it, else the camp, else the nearest with room). The window says "Emptying the store
  for its take-down: 40 Wood, 12 Stone… left", nothing new goes in meanwhile, and once it's empty a builder takes it
  down. **Cancel take down** opens the store again. Couriers don't carry gear and tools, and with no courier the window
  asks you to empty the chests yourself. Its own chest's things go to the camp by themselves, as with every hut.
- Hugin explains the storehouse the first time you place one (one placed already built in creative mode too).
- It hires couriers (1.5) like a Watchtower hires guards: one at levels 1–2, two at 3–4, three at 5 (Hire, Fire,
  Auto-hire). They carry for the whole colony, see [Settlers and jobs](Settlers-and-Jobs.md#courier). Its own chest is
  your drop-off: empty your bag into it after a trip, and couriers take what stacks to whoever needs it, or into the
  chests inside. Gear (weapons, armour, tools) stays where you put it.

## Mead Hall
- (1.6) Cost: 20 Wood (setting `Mead Hall.WoodCost`). One per colony (placing says so in red otherwise). Within the
  colony's area, as every hut.
- It's the colony's kitchen and table. It hires a cook (Hire, Fire, Auto-hire in its window), see
  [Settlers and jobs](Settlers-and-Jobs.md#cook). The cook works the cooking stations inside it, both the ones its
  design brings and any you put inside its walls (a cooking station over a fire; while it has no design yet, any within
  8 m of its chest).
- Its chest is the larder, and everything the cook roasts goes there. Settlers eat their breakfast at its table when its
  chest has their food.
- Its building grows with each level, bringing the stations of that level's age:
  - level 1: a hall (8 by 10 m since 1.7, 2 m longer, so the table and benches have room) with a fire pit and a
    cooking station over it;
  - level 2: the cauldron over its own fire, and the long table with its benches along the wall;
  - level 3: a kitchen behind on a stone course, with the hearth and its iron cooking station, the food preparation
    table, the butcher's table and (1.7) a spice rack behind the cauldron;
  - level 4: the stone oven, the pots and the mortar;
  - level 5: the rolling pins and a long oak table.

  The butcher's table, spice rack, pots, mortar and rolling pins raise the cauldron's level. The spice rack costs food,
  and its builder takes only what the colony's chests can spare (beyond what a Longhouse or the Chieftain's Camp keeps).
  The spice rack costs 5 Mushrooms, 2 Carrots, 3 Turnips, 3 Dandelions and 3 Thistles.

  A Mead Hall built before 1.7 gets the longer hall and the new layout at its next upgrade; one already at level 5 stays
  as built. That upgrade grows the hall 2 m out of its door, so leave that ground free. Its fire, cauldron and some of
  the cauldron's upgrades move. The builder brings their materials again before the old ones come down (10 Tin for the
  cauldron, for one) and gets them back as they do, so the upgrade asks for more than the cost table says. A shingle
  roof piece resting on a moved one comes down and goes up again, and the game gives back its Wood but not its Tar, so
  the builder may ask for a Tar or two more, and for a hoe in the colony's chests if the ground where the hall grows at
  its door isn't level. If you set up a spice rack by the cauldron yourself (the 1.6 guide said to), take it up before
  the upgrade: the builder waits for it if it stands where a new piece goes, and puts up its own anyway.
- Nothing burns on a cooking station inside a Mead Hall that has a cook. A piece that's done waits on the station, even
  at night or while the cook is away, until the cook takes it off. Without a cook, the stations burn food as the game's
  always do.
- The Kitchen tab (1.7) is your order for the cook. It lists every dish the stations inside the hall can make (cooking
  stations, the iron cooking station, the oven, the cauldron at its level, the food preparation table). Click a dish to
  see what it takes, and set with − / + how many to keep ready in the hall's chest (by 5, with Shift by a stack). The
  cook makes them one dish at a time, the one furthest from its amount first, and stops at the amount.
  - The dishes you keep are yours: settlers never eat them and couriers never move them. The one exception is a roast
    the cook also makes for breakfast (cooked meat, cooked deer meat). The settlers' hot meals come first, so while
    breakfast is short, that many of those roasts in the chest are the settlers'; the rest are yours.
  - The cook uses only what the colony's chests can spare, and never the settlers' last two days of food (setting
    `Cook.ReserveDays`). When food is short the row says "the colony's food is low: kept for the settlers".
  - A dish that waits says why: "needs Thistle", "needs the cauldron's fire", "needs a roof over the cauldron", "the
    hall's chest is full" (the cook makes nothing the chest has no room for). A dish with a rare ingredient (thistle,
    entrails, bloodbags and the like) says "uses …", so you know before you ask for it.
  - "For the colony" shows the settlers' hot meals ready and the food kept back for them.
- Feasts (1.7) come from hall level 3, with a food preparation table inside. The Kitchen tab's **Feasts…** page lists
  the feasts the table can make. Click one and **Lay a feast**: the cook starts at once, making the stews and other
  dishes the feast takes, from the colony's spare food (keeping the food set by for the settlers), and may use the
  dishes your Kitchen list keeps, making them again after. Whatever the cook can't make (a spice from the trader, food
  the colony hasn't got) shows all together, on the Feasts page and when you look at the cook. Then the feast goes on the
  hall's table (with no table in the hall it goes into the hall's chest). That evening the settlers gather at
  it and each takes one serving, which lifts their mood ("a feast", +10 for two days). The last two servings are always
  left for you. One feast at a time; **Cancel** takes back the ask before it's made.
- Hugin explains the Mead Hall the first time you place one.

## The colony's area
- The camp's circle (`Colony.ColonyRadius`, 50 m) and a circle round each finished Watchtower of the colony (1.1). Huts
  and field markers can stand anywhere in it, and a hut joins the colony whose area holds it: the camp's circle first,
  then the nearest tower's. While you place a hut, rings on the ground show every circle near you.
- On the minimap and the big map (1.10.0), a thin white line runs along the edge of each colony's land, round the
  camp and out round its Watchtowers. Once you've been to a colony, your map keeps its line while you're far away, until
  you leave the world. A tower taken down drops off the line about half a minute after you come near it.
- The camp's window says what makes the land (1.10.0), on its tab **The camp**: the camp's circle and how many Watchtowers add
  theirs, and that a Watchtower near the edge reaches further, up to the colony's outer limit.
- A hut already built upgrades where it stands, even when its next level reaches past the border or a server has made the
  area smaller since. It never grows into another colony's area.
- Where settlers live (their free time, the evening, doors, newcomers walking in, death messages) is still the camp's
  circle.

## Longhouse
- Cost: 20 Wood (setting `Longhouse.WoodCost`). Needs a Chieftain's Camp nearby. It has no job; it's where settlers
  live.
- The builder puts up its building, a hall round its fire with beds: 2 at level 1, 2 more each level (10 at
  level 5), on plank sleeping platforms along its walls, with an earth floor down the middle and a clear way to each.
  Each bed is a settler's home, and the colony shares them out by itself, nearest first. A bed that's knocked down
  frees its settler, who gets the next free one. While the Longhouse goes up a level its settlers wait for the new beds.
  Only the Longhouse's own beds are homes. A bed you place yourself, in a Longhouse or anywhere else, adds none, so for
  more homes raise a Longhouse a level or build another. If you take one of its beds down with the hammer, the builder
  leaves it out on purpose and doesn't put it back, and that Longhouse has one home fewer.
- **E** opens storage, like every hut's. **Shift+E** shows the beds and who sleeps in each.

## Hut windows
- **Shift+E** on a job hut opens its window (1.7.0: the camp's size and look). The hut's level is under the title. A
  Farm's window has three tabs: **Hut**, **Fields** and **Keep in stock**. A storehouse's has four: **Hut**, **Needs**,
  **Keep in stock** and **Stock**. A Mead Hall's has three: **Hut**, **Kitchen** (see the Mead Hall
  above) and **Keep in stock**. The other huts' (and the Longhouse's) have two: **Hut** and **Keep in stock**. The
  open tab is lit in gold.
- The Hut tab is four boxes, each with its buttons:
  - **Worker** (Guards on a Watchtower, Couriers on a storehouse, Beds on a Longhouse) shows who works there, what
    they're good at and their skill ("Astrid (good at foraging, Farming 12)"), with **Hire**, **Fire**, **Auto-hire**
    and **Recall**. Recall (0.20) brings them back to just outside their hut's door, wherever they are in the loaded
    world, and only works for players who may manage the colony.
  - **The job** holds the hut's list with **Trees…** and **Stop at** (a Lumberjack's Hut), **What to pick…** (a
    Forager's), **What to grow…** (a Farm), the builder's work with **Hand over** (a Builder's Hut), or **Role**,
    **Orders** and the post (a Watchtower). A storehouse's shows its store.
  - **Level** shows anything wrong first, in orange (no camp near it, the camp gone, not your colony), then what the
    level gives and what the next one needs (or why it can't happen yet), with **Upgrade**.
  - **The building** shows how it stands, with **Build** and **Take down**. Until a sign hangs by a door in your colony,
    it also says that a sign there gets the hut's mark (1.8.0).
  - A line under the boxes answers a click (a recall, a hand-over, a take-down's "Sure?").
- **Fields** is a table of each field's crop, size, how far and who works it, with **Assign** or **Leave**.

## Keep in stock
- (0.21, MineColonies' minimum stock.) Every hut, the Longhouse and the camp have a **Keep in stock** tab (on the camp,
  a part of its The camp tab, 1.5.1). It's a list of items, each with an amount, that the hut's chest keeps. The tab
  says "Keep in stock: 2 of 5", then gives a row per item with what the chest holds of what it keeps ("8 / 10", orange
  while short), **−** / **+** (by 5; with Shift by a whole stack) and **×** to take it off. **Add…** lists **Food
  (any)** (any food a settler eats) and every item the colony's chests hold that stacks; tick one to keep a whole stack
  of it. Weapons, armour and tools aren't on it (1.4.1), because a settler can't carry one without losing its quality,
  wear and maker, so move those by hand.
- Room on the list is 5 items per level on a job hut, 10 per level on the Longhouse, and 10 on the camp. A full list
  greys Add… and says "The list is full (5 at level 1)".
- Other settlers leave kept items alone. Breakfast, meals, feeding fires and builders take only what a chest holds
  beyond what it keeps. The building's own worker uses all of it (the farmer's and lumberjack's seeds, the builder's
  materials in their Builder's Hut), and the camp feeds newcomers from its food. A settler whose meal is due eats kept
  food only when there's no other food in the colony.
- A hut's chest holds what its own build still needs (1.5.1). While a hut has an open build order (being built,
  upgraded or repaired), what its chest holds of that order's materials is left for the builder building it. Other
  builders, couriers and settlers take only what's beyond it (and beyond its Keep in stock), so the materials you put in
  a hut's chest for its own next level stay there. The camp's and the storehouse's chests are the colony's stores and
  hold nothing back. **Set aside** an order (the camp's Work tab) and its hut holds nothing until you resume it. A
  builder short of something says where it's held: "(more Resin is held in the Lumberjack's Hut for its own build)".
- Settlers with free time bring what's missing. One of them takes it from a colony chest that can spare it and carries
  it over, up to 20 at a time, one settler per building and item. Hover: "(carrying 10 Raspberries to the Chieftain's
  Camp)". Setting `Colony.CarryToStock` (on). Once the colony's storehouse has a courier (1.5), couriers do it.
- **Couriers take the rest: on/off** (1.5) sits beside Add… on a hut's tab in a colony with a storehouse (not the
  camp's, a Builder's Hut's or the storehouse's own: couriers never take from the first two). On, couriers may take what
  the hut doesn't keep: a Lumberjack's, Forager's or Farm's surplus to the storehouse, and what other buildings are
  short of. Off, they leave its chest as you arranged it, and a storehouse being emptied puts nothing in it that it
  doesn't keep.
- Only players who may manage the colony change a list. A building that never had its list changed keeps nothing,
  except the camp (10 food, or since 1.10.0 the next newcomer's meal once that's more).
- (1.4.3) A Farm keeps the seeds its fields plant, whether or not they're on its list: one per plot of each field (a
  field of mixed crops shares its plots among them; a bush regrows, so none for it). Other settlers don't eat, burn,
  build with or carry off those, only what the chest holds beyond them. A field of seed carrots, seed turnips or seed
  onions is planted with a Carrot, a Turnip or an Onion, so its Farm keeps that many of them back from the colony's
  meals.

## Placing a hut
- While you place a hut, its building shows as a see-through outline, with a line under the crosshair:
  - **Green** means ready: the builder can start building straight away.
  - **Yellow** means the builder clears or flattens the site first. The line says what ("2 trees, 1 rock, flatten the
    ground (about 12 stone)") and which tools they need in the colony's chests (an axe, a pickaxe, a hoe), or you can
    clear it yourself. A tree or rock that needs a better Builder's Hut than the colony has gets a second line: "1 tree
    needs a level 2 Builder's Hut (or clear it yourself)". The ground in front of each door counts too: they level it and
    clear what grows or lies there (bushes, small trees, stumps, rocks, logs), never items or anyone's building.
  - **Red** means the hut can't go here. Red huts can't be placed. The reasons are another building or another hut's
    site in the way; a rock nothing can break (a cliff, or a boulder no pickaxe breaks) where it goes; a grave or a
    crate from a ship standing there (it goes once it's emptied); a spot outside the colony area (the camp's circle and
    its Watchtowers'); someone else's colony (you need to be on its owner's ward there); inside someone else's ward; a
    place where building isn't allowed; below the water line; too steep (the ground varies more than 4 m); or raised higher than the design's
    posts reach.
- Leave room to grow. The colour only checks the hut as it is when placed, and most huts get bigger as they level up,
  mostly to one side (a Longhouse only grows backwards). A grey line under it says which way and how far, seen from
  where you stand, for example "By level 5 it grows about 13 m toward you: leave room there"; turn the hut and the line
  turns with it. If another building stands there, the upgrade stops later with "Another building is in the way". The
  same goes the other way: a new hut placed right behind a Longhouse can block that Longhouse's next level.
- **Page Up / Page Down** raise or lower the hut 25 cm at a time, up to 2 m (settings `Placing.RaiseKey` and
  `Placing.LowerKey`). A raised hut stands on its design's posts; a design without posts can't be raised. The line
  under the crosshair says so while you place one, with your own keys (1.7).
- A hut starts with its floor resting on the ground as it is, a hand's width up, so on flat ground the builder digs
  nothing, and a hut placed where another stood sits as high as that one did (1.7.0; before, each hut placed again on
  the same spot sat a little lower).
- While you hold the hammer, unfinished buildings within 50 m show the pieces still to come as a light outline.

## Blueprints
- Each hut's building comes from a blueprint (PlanBuild's `.blueprint` text format). Since 1.4 the mod ships a Viking
  building for each hut and level (and the camp), made with our design tool; before 1.4 they were plain placeholders.
- To use your own design, go to a test world (a world whose name starts with `VCTest`, for example `VCTestDesigns`)
  with `devcommands` on, place the hut's chest, and build the building around it. Look at the chest and type
  `vc_blueprint save builder_hut` in the console (or `lumberjack_hut`, `forager_hut`, `farm`, `longhouse`,
  `watchtower`, `storehouse`; add a level, `vc_blueprint save builder_hut 2`, for levels 2-5). It is saved to
  `BepInEx/config/VikingColonies/blueprints/` and used for new huts and upgrades of that kind. The command also lists
  pieces that barely hold.
- Your saved designs are yours. An update replaces only the mod's file (its own designs are inside it) and never writes
  to that folder, and the mod never deletes anything there. They live on your computer. On a server, a hut is built from
  the designs on the computer of the player whose game runs it when its building or upgrade is ordered (for a new hut,
  the player who placed it), and your hut window's upgrade line shows your own designs' cost. For everyone to get your
  designs, give the others a copy of the folder. A design the mod can't use is left as it is, and the mod's own is used
  instead. Keep a copy of the folder for designs you care about.
- Saving again keeps the design before (since 1.6). Saving with the same name and level uses the new design, and the
  one saved before stays beside it as a copy. The first copy is `builder_hut.blueprint.bak`, the next
  `builder_hut.blueprint.bak2`, then `.bak3` …, so the highest number is the newest (the console names it too). To go
  back to a copy, move the new `builder_hut.blueprint` out of the folder first, then rename the copy to
  `builder_hut.blueprint`. Saving the very same building again keeps no copy. Copies are never deleted and never used as
  designs; delete them yourself when you don't want them.

## Levels and upgrades
- Huts have levels 1–5, following the game's eras: 1 Meadows; 2 Black Forest and Swamp; 3 Mountains and Plains;
  4 Mistlands; 5 Ashlands. A hut's window (Shift+E) shows its level.
- Each level has its own design: `<hut>.blueprint` for level 1 and `<hut>_2.blueprint` … `<hut>_5.blueprint`. Save yours
  with `vc_blueprint save <hut> <level>`; a tip: in a test world, `vc_build upgrade` puts up the next level at once, so
  you can start a new level's design from the one before. Since 1.4 the mod's own designs are Viking buildings made for
  each trade, looking their age (thatch and logs, a stone plinth, darkwood shingles, grausten), built from what that age
  gives and never from a trader's wares. A level can only be built when you can supply what its design uses. A level
  opens with the first era of its band: level 2 is built from core wood, fine wood and a little bronze, so a colony
  reaches level 2 in the Black Forest age and its workers use bronze axes on birch and oak (no iron needed). Saving a
  design that uses nothing from its level's first era gives a gentle warning.
- "Upgrade to level N" in the hut's window orders the upgrade. It says what the upgrade needs, or why it can't happen
  yet (the building isn't finished, the Builder's Hut is too low, the bigger building can't go there).
- The builder keeps the pieces that are the same in both designs, takes the old ones down from the top (their materials
  drop and they bring them back to their hut) and builds the new ones. The ground stays where the hut has it (they raise
  it a little when the new design's floors would otherwise not rest on it). They change nothing before they have a new
  piece's materials: without them they wait ("Needs …") and the hut stays as it is. The hut keeps working at its old
  level until they are done. You can cancel until they have changed the first piece.
- Your own pieces stay (1.6). What you built yourself in or on a hut (a bench, a chest of your own, a torch on a wall,
  an item stand, a rug) doesn't stop its upgrade. Each piece stays where you put it, or, when the part it rests on or
  hangs from is replaced, the builder takes it down just before that part comes down and puts the very same piece back
  in its place once the old parts are gone and the new level's pieces there stand. It stays yours, and nothing drops: it
  keeps its own materials, and a sign keeps its text, a portal its name, a torch, fire or smelter its fuel. The window
  says so before you order it ("The builder takes down 2 of your pieces and puts them back after"). The upgrade waits,
  and the window says which piece and what to do, only when:
  - a new piece goes right where yours stands ("Your Bench is where the new level's Wood wall goes: move it");
  - a piece that would come down holds something: a chest with things in it, an item stand or armour stand with
    something on it, a smelter, kiln or fermenter still at work or with something in it, a cooking station with food
    on it, a beehive with honey ("Empty your Chest first …", "Take what hangs on your Item stand off first …");
  - it is a ward or a map table with a map, which would lose what it keeps ("… move it first");
  - it is a bed someone sleeps in;
  - nothing of the new level would hold it there ("Nothing of the new level would hold your Wall torch there: move it").

  A piece that can't go back (something else stands in its place now) is tried three times, then left out, its materials
  on the ground where it stood. If you fill one or sleep in it after ordering, the builder leaves the part under it until
  you empty or move it, and the window names it. Once one of your pieces is down, the upgrade can't be cancelled, so it
  can't be lost. Pieces you add while an upgrade or a repair runs aren't checked: if one stands where a new piece goes,
  the builder waits for it ("in the way").
- Once a building or an upgrade is finished, the ground under its roof becomes trodden earth, as the hoe's path makes
  it, so no grass grows up through an earth floor or a low floor. A building finished before this gets it once too.
- A hut built before 1.4 is rebuilt at its next upgrade. This came in with 1.4. The builder takes its old building down piece by piece
  (the materials go back to their hut) and puts up the new design, clearing the doorways first so nobody is walled in.
  A bed you set as your spawn is left standing. On sloping ground a bigger new building may need the ground evened out
  round it; if a site can't be reached, the hut's window says so.
- Huts built before 1.4.3: at their next upgrade the builder takes their back and left walls down and puts them up
  again turned round, plain side out, and a Longhouse's beds move up onto its new sleeping platforms. It costs a little
  wood, once.
- A builder builds and upgrades huts up to their own Builder's Hut's level. Their own hut can always go one level higher
  (up to the camp's level, like every hut), so upgrade the Builder's Hut first.

### What a level gives
- In a **Lumberjack's Hut** the lumberjack works 10 m further out per level (40 m at level 1, 80 m at level 5;
  `Lumberjack.RadiusPerLevel`), and may use better axes: up to flint (1), iron (2), black metal or Jotun Bane (3 and 4,
  the same tier), Berserkir (5). They take the best allowed axe in the colony's chests as their own (1.8.0; see Settlers and Jobs,
  Tools). Their Trees list fells the kinds that axe can fell.
- A **Builder's Hut** lets the builder use axes and pickaxes up to the same ladder (pickaxes: antler, iron, black
  metal). For a tree or rock that needs a better tool than their level allows, they say which Builder's Hut level it
  takes, or you can clear it yourself. A level-1 builder uses only a flint axe and an antler pickaxe, so keep one in a
  chest; birch and oak on their sites wait for a level-2 Builder's Hut (they work on other sites meanwhile).
- For both huts, the window's level box says when the next level allows a better axe, and about how much faster it
  chops (1.8.0), from the same numbers the settler works by.
- A **Longhouse** gets two more beds per level.
- In a **Forager's Hut** the forager works 10 m further out per level (40 m at level 1, 80 m at level 5).
- A **Farm** works one more field per level (1 at level 1, 5 at level 5).
- A **Watchtower** has one guard at levels 1–2, two at 3–4, three at 5 (1.2). They keep watch, and its circle of the
  colony's area reaches 5 m further per level (25 m at level 1, 45 m at level 5).
- Every hut's chest has a row more per level (`Storage.RowsPerLevel`); it never shrinks.
- The hut's window shows what its level gives. A hut gets its new level's perks when the upgrade is finished.

## Creative mode (1.5)

For laying out a village fast, trying huts and levels, or a relaxed building world, the way MineColonies' creative mode
works. Valheim has no creative mode of its own, so ours follows the game's two ways of building for free:

- A world with No build cost turns it on. Set it in the world's settings (world modifiers) when you make or edit the
  world, or use the Hammer preset. Then creative is on for everyone who may manage a colony in that world.
- Debug mode turns it on for you alone. Type `devcommands` in the F5 console, then `debugmode`, then press **B** for free
  building (on a server, only an admin may use debug mode).
- Setting `Creative.CreativeMode` (Auto): **Off** turns creative off everywhere, whatever the world or debug mode (on a
  server, the server's).

In creative:

- When you place a colony building, it can go up already built. The line under the crosshair says "Creative: goes up
  at once at level 3"; **=** and **-** (settings `Creative.LevelUpKey` / `LevelDownKey`) change the level, down to "the
  builder builds it". A hut goes up to the camp's level; a Chieftain's Camp to any level, its fire and seats with it.
- Beside each colony building's window there is a Creative panel:
  - **Build now** finishes what the builder is building there at once, **Upgrade now** takes it a level up at once (no
    Builder's Hut needed, as high as the camp's level allows; not while the next level's site is red, as for the
    builder: it says what's in the way), and **Repair now** puts back every broken piece. Things lying on the site go
    into the Builder's Hut's chest (or stay where they lie if it's full), and a leftover chest drops what it holds.
  - On a Builder's Hut, **Supply what's needed** (debug mode, where materials still count; not in a No build cost
    world, where the builders need nothing) puts what the colony's orders still need into its chest, for its builders to
    fetch, so you can watch them build without gathering.
  - On the camp, **Finish all now** (every open order of the colony, two a second; not a hut being taken down),
    **Camp level +1 / −1** (no trophies needed; lowering changes the colony's area, settlers and the huts' limit, and
    takes nothing built away), **Add a settler / Add 5 settlers** (up to what its level allows, no beds or food needed),
    **Settlers eat** on or off, and the camp's Build now and Repair now.
  - Pointing at a button tells what it does, in the panel's "What it does" box at its foot. The window's title says
    "Creative".
- In a No build cost world, builders build for free. They still walk and put the pieces up one by one, but need no
  materials and no tools, and the site is cleared and flattened at once. Nothing asks for materials there: the Work
  orders, the storehouse's Needs, its couriers and the upgrade line leave builders' materials out. With only debug mode's
  B, builders need materials as always (your cheat isn't the colony's).
- **Settlers eat: off** spares that colony its meals only while the world has No build cost; turn the world's setting
  off and they eat again. Raids and the rest are the world's own settings.
- Only players who may manage the colony see the buttons, and the building checks every request: in a world without No
  build cost, a player who isn't an admin gets "Creative mode isn't on for you here".
- On a server, an admin's request goes through the game of a player near the building (usually the first who came). Only
  the server and your own game know you're an admin, so when a friend's game runs the building it can't tell, and says
  so. Try again when they're away from it, or use a No build cost world.

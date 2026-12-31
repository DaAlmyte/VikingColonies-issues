# Known issues

Problems in VikingColonies we know about, the worst first: what's being done, and a way round them where there is one.

_Last updated 31 December 2026._

VikingColonies 1.10.0 · Works with Valheim 1.0.32 (tested in the game 31 December 2026).

Is your problem not here? [Report it](https://github.com/DaAlmyte/VikingColonies-issues/issues/new/choose), or press **Report a problem** in the Chieftain's Camp's window. Look at [Troubleshooting](Troubleshooting.md) first: it explains the things that work that way on purpose.

## Open

- **A settler running for shelter can stop for about 3 seconds beside their hut**: they catch on something in the hut's
  yard, such as the Forager's Hut's beehive or the Farm's fence, then go in by the door. They get out of it without help.
- **A settler inside a field you've fenced can walk into the fence instead of using its gate**: it happens with the gate
  shut, when they want something inside a hut, such as their bed or a chest. They give up after a while and try again.
  A fix is written and waits for its tests in the game.
- **An item you crafted can come back as a plain one**: it happens when it's the only one of its kind in a colony chest,
  and a settler takes it and puts it back. It's rare. Keep crafted items you care about out of the colony's chests.

## Recently fixed

- **Recall can leave a settler where they are when they're far away from you**: fixed in 1.10.0: update the mod.
- **A guard can fight with a Butcher knife, which does nothing to monsters**: fixed in 1.10.0: update the mod. Guards
  leave Butcher knives in the chest.
- **On a server, what you build or put in a chest near many settlers can be gone after you log out**: fixed in 1.9.3:
  update the mod, everyone who plays there. A camp you already have is fixed too.
- **A settler can keep jumping or walking against a Farm's wall instead of going round to its door**: fixed in 1.9.2:
  update the mod.
- **A settler standing right up against a wall in a building outside the colony can stay there all night instead of
  going home to bed**: fixed in 1.9.2: update the mod.
- **1.9.0 doesn't start on the Xbox app's Valheim (PC Game Pass)**: fixed in 1.9.1: update the mod. A player on Game
  Pass has tried it and it works there. ([#3](https://github.com/DaAlmyte/VikingColonies-issues/issues/3))
- **A settler can get stuck against the corner of a hut's workbench near the Chieftain's Camp**: fixed in 1.9.1: update
  the mod. A settler already stuck there is moved out.
- **Settlers chop a little weaker on uneven ground**: fixed in 1.9.1: update the mod.
- **A courier sometimes ends up outside the storehouse's back wall**: fixed in 1.8.1: update the mod. Couriers and
  workers go round by the door to reach a chest behind a wall.
- **A settler can step onto a lit fire while meeting for a chat**: fixed in 1.8.0: update the mod. Settlers who meet for a
  chat or a sparring match no longer pick a spot beside a lit fire.
- **A Troll can catch a settler at their hut's door**: fixed in 1.7.1: update the mod. From a Troll, settlers go in only
  when they'll be through the door well before it reaches them, and otherwise keep running.
- **Hugin the raven can stand in a settler's way by a door**: fixed in 1.7.1: update the mod. Hugin keeps out of
  settlers' way by the doors.
- **Now and then a worker can't find the way to their hut's door and stays outside at night**: fixed in 1.7.1: update
  the mod.
- **Settlers left behind when you move your Chieftain's Camp stay where they were**: fixed in 1.7.0: update the mod. They
  walk to your new camp, and you can send a settler away.
- **A settler can take a long way round a hut just after its door was used**: fixed in 1.7.0: update the mod.
- **The Farm's own beehive at levels 4 and 5 makes no honey**: fixed in 1.7.0: update the mod. The hive stands in the open,
  and a Farm you already have moves its hive when the world loads.
- **If every settler dies before the first Longhouse stands, no new ones come**: fixed in 1.6.1: update the mod. The
  morning after, new settlers walk in to start again.
- **A ring of campfires can build up round the Chieftain's Camp**: fixed in 1.6.1: update the mod. The extra fires
  are taken down by themselves.
- **With a terrain mod like Tunnelheim, levelled ground can say "A rock nothing can break"**: fixed in 1.6.1: update
  the mod. Such ground counts as ground, and the builder pays stone only for ground that rises.
- **Guards kill an animal you're taming inside the colony**: fixed in 1.6.1: update the mod. An animal you're taming
  is left alone until it bites someone.
- **A hut built from your own design can leave a few pieces out**: fixed in 1.6.1: update the mod. The builder puts
  a piece up only after what holds it.
- **Settlers running from monsters can all head for the same hut**: fixed in 1.6.1: update the mod. They spread over
  the colony's huts.
- **On a colony's first day, every settler talks about the same newcomer**: fixed in 1.6.1: update the mod.
- **At breakfast, settlers crowd together at the chest**: fixed in 1.6.1: update the mod. Each takes a place of their
  own by the chest.
- **A hut you've just placed can be broken by an animal before its builder starts**: fixed in 1.6.1: update the mod.
- **The Town Hall and the huts were in the hammer's Furniture tab, not Misc**: fixed in 1.5.1: update the mod. The
  colony's buildings, now with the Chieftain's Camp (the Town Hall's new name), are in the Misc tab.
- **A settler sitting on a bench or lying in a bed that the builder takes down could sink under the ground**: fixed
  in 1.5.1: update the mod. A settler who sank before the update walks again once you leave the area and come back.
- **A builder can take another hut's materials from its chest**: fixed in 1.5.1: update the mod. What a hut's own
  build still needs stays in its chest for that build's builder.
- **With StarLevelSystem, settlers with stars can get too big for doors**: fixed in 1.5.1: update the mod. Settlers
  keep their own size whatever another mod sets (their stars and the health that comes with them stay).
- **The builder sometimes walks round the outside of a hut to reach its chest**: fixed in 1.5.1: update the mod. The
  builder walks straight to the chest's open side.
- **A young colony could lose settlers to Necks and Greylings**: fixed in 1.5.0: update the mod. Settlers now stand up
  to weak animals: a Neck, a Greyling or a Boar that goes for a settler is fought off with what's in their hands.
- **MyLittleUI: the Town Hall's hover says Rename, and Shift+E doesn't open its window**: fixed in 1.4.2: update the mod. ([#1](https://github.com/DaAlmyte/VikingColonies-issues/issues/1))
- **Guards may not gather when you sound the alarm from inside the Town Hall**: fixed in 1.4.3: update the
  mod. Each guard now takes the nearest open spot round the alarm that they can walk to.
- **Food put in after settlers went hungry was only eaten the next day**: fixed in 1.4.2: update the mod. A hungry
  settler now looks for food again every half minute.
- **Debug mode's K key, and the console's killall, killenemies and killtame, killed settlers too**: fixed in 1.4.2:
  update the mod.
- **A settler could climb onto a hut's roof when its door was blocked**: fixed in 1.4.2: update the mod.

## Fixed in 1.4.1

- Settlers no longer hide from Necks again and again: only the settler one is after runs, and the rest work on.
- Settlers no longer bump into each other or into you: they pass through.
- Settlers' speech no longer shows at odd places on the screen when they are just out of view.
- A big boulder reaching into a hut's or the Town Hall camp's lot from beside it is now broken up, like one standing
  on it.

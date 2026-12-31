# VikingColonies: bug reports, feedback and the player guide

VikingColonies is a MineColonies-style colony mod for Valheim. Found a Chieftain's Camp, welcome settlers, house them in
Longhouses and give them jobs. They build your village piece by piece, fell and replant trees, farm, forage, carry
goods to the colony's storehouse, eat, sleep, shelter from raids and mend what monsters break, while you go adventuring.

You can get it on Thunderstore ([thunderstore.io/c/valheim/p/DaAlmyte/VikingColonies](https://thunderstore.io/c/valheim/p/DaAlmyte/VikingColonies/)), on Hexium ([valheim.hexium.gg/mods/DaAlmyte/VikingColonies](https://valheim.hexium.gg/mods/DaAlmyte/VikingColonies)) or on Nexus Mods ([nexusmods.com/valheim/mods/4531](https://www.nexusmods.com/valheim/mods/4531)),
or search for VikingColonies in r2modman. It needs BepInEx and Jötunn, which the mod manager installs for you.

This page is for reporting bugs, giving feedback and sharing ideas. The mod's code is at
[DaAlmyte/VikingColonies-source](https://github.com/DaAlmyte/VikingColonies-source).

On [the VikingColonies Discord](https://discord.gg/yCzDUPQA3D) you can see what's coming before it's out, vote on what
gets built next and get help.

## Found a bug?

The quickest way (1.4 and later) is to stand near the settler or building with the trouble, open the Chieftain's Camp's
window (Shift+E) and press **Report a problem**. A small window opens with the report and two ways to send it: the bug form on
GitHub (the versions filled in and the report copied: click the form's last box, press Ctrl+V and say what happened)
or our Discord. Nothing is sent until you press Submit or post it. Have a look at the [known issues](guide/Known-Issues.md) first.

Or by hand:

1. Stand near the settler or building with the trouble.
2. Open the console with **F5**. It needs the `-console` launch option: in Steam, right-click Valheim › Properties ›
   Launch options. Then type `vc_bugreport` and press Enter. No cheats needed.
3. It writes `BepInEx/VikingColonies-bugreport.txt` in your mod manager profile (r2modman: Settings › Browse profile
   folder).
4. [Open a bug report](../../issues/new?template=bug_report.yml) and attach that file, with `BepInEx/LogOutput.log`
   from the same folder. The game writes your Steam ID into that log, so you can delete it before attaching.

The more you tell us about what you did just before it happened, the faster it gets fixed.

## Feedback and ideas

Love something, miss something, or something felt like a chore? [Tell us](../../issues/new?template=feedback.yml).
Every idea is read.

A line that reads wrong in your language? [Tell us how you'd say
it](../../issues/new?template=translation_fix.yml). The mod's words in every language are in
[translations/](translations/README.md).

## What's coming

The [roadmap](ROADMAP.md) lists the next update, the ones after it and ideas for later. It changes by itself when the
plan does, and it's in #roadmap on the Discord too.

## Player guide

- [Getting started](guide/Getting-Started.md) takes you through the install and your first colony.
- [Buildings](guide/Buildings.md) covers every building, placing huts, levels and upgrades.
- [Settlers and jobs](guide/Settlers-and-Jobs.md) explains how settlers live, work, eat, sleep and feel.
- [Work areas](guide/Work-areas.md) shows how to mark a garden for a forager, a wood for a lumberjack, or ground nobody works.
- [Settings](guide/Settings.md) lists every option and what it does.
- [Tables](guide/Tables.md) shows how to add rows to the colony's data tables, such as which boss opens which land.
- [Multiplayer](guide/Multiplayer.md) is about servers and playing with friends.
- [Troubleshooting](guide/Troubleshooting.md) answers common questions and covers other mods and removing the mod.

## Before you remove the mod

Without VikingColonies, the Chieftain's Camp's and huts' chests (and what's in them), the settlers and their cairns disappear
from your world. They come back if you install it again. To keep those items for good, take them out of the colony's
chests first. The buildings the builder put up are ordinary Valheim pieces and stay.

## Multiplayer

The server and every player need VikingColonies and Jotunn, with the same first two numbers of VikingColonies'
version. Crossplay works for PC players who have the mod (they join with the join code), but on a crossplay server
the game doesn't turn away a player without the mod, so make sure everyone has it. Without crossplay, join by the
server's address (Join IP). There is more in the [Multiplayer guide](guide/Multiplayer.md).

## Licence

The mod is free to play, to share unchanged (in a modpack, with friends) and to make add-ons and compatibility patches
for. Publishing its code or a changed copy needs DaAlmyte's OK first: see the
[code's licence](https://github.com/DaAlmyte/VikingColonies-source/blob/main/LICENSE). Versions up to 1.4.1 were MIT.
The player guide and the forms on this page are MIT (see LICENSE).

VikingColonies is a fan-made mod and isn't made by or affiliated with Iron Gate.

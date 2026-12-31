# VikingColonies in your language

Since 1.10.0 the mod speaks English, German, Spanish, Russian, Ukrainian and Simplified Chinese. It follows the language your
Valheim is set to, and any other language gets English. The files here are the mod's own words, one per language, as
the latest version has them:

| File | Language |
|---|---|
| `English.json` | English |
| `German.json` | Deutsch |
| `Spanish.json` | Español |
| `Russian.json` | Русский |
| `Ukrainian.json` | Українська |
| `Chinese.json` | 简体中文 |

The five translations are new. If a line reads wrong, sounds odd or doesn't fit its box, we'd like to hear about it.

## Fix a line

The quickest way is the [Translation fix](https://github.com/DaAlmyte/VikingColonies-issues/issues/new?template=translation_fix.yml) form: the language, the
line as the game shows it (a picture helps) and how you would say it. You can also post it on
[Discord](https://discord.gg/yCzDUPQA3D). Fixes go into the next release for everyone.

If you'd rather not wait, you can change the line in your own game today with a file of your own:

1. Open your profile's folder (r2modman: Settings, Browse profile folder) and make the folder
   `BepInEx/config/VikingColonies/Translations`.
2. In it, make a file named after your language as Valheim names it in English (`German.json`, `Russian.json`), saved
   as UTF-8.
3. Copy the lines you want to change from that language's file here and write your words after the colon:

   ```json
   {
     "vc_tab_people": "Leute"
   }
   ```

4. Start the game. Your lines take the place of the mod's own, and updates never touch your file.

Keep every `{0}`, `{1}` and `<color=...>` of the line in yours, in any order: the game fills them in. A line that loses
one is left out and the mod's own shows instead, so the game never shows a wrong number.

## A language that isn't here

Copy `English.json`, name it after your language as Valheim names it in English (`French.json`, `Polish.json`) and
put it in the folder above. Every line you translate shows in the game; every line you leave out stays English. The
game's log (`BepInEx/LogOutput.log`) says how many of your lines the mod took and which it left out and why.

A whole language you'd like everyone to have is welcome. Send it with the Translation fix form or on Discord.

## Lines with a count

Some keys come in a family for counted words, such as `vc_people_count` and `vc_people_count_one` (one settler). German and
Spanish use `_one` for 1 and the plain key for the rest. Russian and Ukrainian add `_few` (2, 3, 4, 22...), and Chinese has the
plain key only. In your own file, give the plain key and any of the others your language needs.

The guide's [Settings page](../guide/Settings.md#your-own-words) has the setting that picks the language.

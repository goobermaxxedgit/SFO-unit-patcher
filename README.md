# SFO patch maker

Makes units from other mods fit SFO Grimhammer in Total War: WARHAMMER III, without editing any tables by hand.

**[Open the tool](https://goobermaxxedgit.github.io/SFO-unit-patcher/)** in Chrome or Edge. There is nothing to install. Your files stay on your own computer and nothing is uploaded.

![A unit open in the tool](pictures/units.png)

## What it does

- Give units SFO-style limits from buildings
- Choose which buildings and factions can recruit them
- Change price, stats, traits, abilities and auto resolve values, with an SFO unit beside them to compare
- See every change you have made, and undo it
- Check your patches after a mod updates
- Merge several patches into one

Your changes are saved as a small patch of their own. The original mods are never changed.

## How to start

1. Open the tool and press **Help** in the top right corner.
2. Read "Make your first patch".

You need the SFO Grimhammer mod, the unit mod you want to change, and any patches you already use for it.

**To use it offline:** press **Code**, then **Download ZIP**, unpack it and open `index.html`.

## Read this before you change a unit

Some SFO units and SFO submods use a **shared limit**, where several units count towards the same number. This version of the tool cannot see those limits and shows the units as "No cap". An update is being tested.

- **Does the unit already have an SFO patch or submod?** Then "No cap" may be wrong, so do not add a cap to it. Cathay, Vampire Counts, Chaos Dwarfs and Skaven units are the most likely ones.
- **"Copy its buildings and caps" replaces the unit's own buildings.** Be careful with custom factions, landmarks and units with their own way of recruiting. Look at the list of buildings before you save.
- **Open everything the unit uses:** the mod, every submod and patch for it, and `db.pack` from the game's `data` folder. Without `db.pack`, the tool can tick "Recruits it" for buildings that should only raise the limit.
- **Keep a copy of your old patch** and test in a new campaign.

If something goes wrong in game, take your patch out first and see if the problem is gone. Please do not ask the authors of the original mods to fix problems that come from a patch you made here.

Thanks to DoubleFishes for finding this.

## Good to know

- Close the game before you replace a patch.
- Test big changes in a new campaign. Old saves may not load.
- If the tool says a pack "uses a newer layout", the game's data format has changed and the tool needs an update.
- Found a bug? Open an issue here. Say which mods you had open and what the message said.

## For AI assistants

[GUIDE FOR CLAUDE.md](GUIDE%20FOR%20CLAUDE.md) explains how SFO patches work behind the scenes. You do not need it to use the tool.

## Credits

The table layouts come from [RPFM schemas](https://github.com/Frodo45127/rpfm-schemas) by Frodo45127. Compressed files are read with [fzstd](https://github.com/101arrowz/fzstd) by Arjun Barrett. Both are under the MIT License, see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

Made with help from Claude, an AI model by Anthropic.

Unofficial fan tool, not made or supported by the SFO team, Creative Assembly or Games Workshop. If you share a patch, credit the authors of the mods it changes.

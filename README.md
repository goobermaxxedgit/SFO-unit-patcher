# SFO patch maker

Makes units from other mods fit SFO Grimhammer in Total War: WARHAMMER III, without editing any tables by hand.

**[Open the tool](https://goobermaxxedgit.github.io/SFO-unit-patcher/)** in Chrome or Edge. There is nothing to install. Your files stay on your own computer and nothing is uploaded.

![A unit open in the tool](pictures/units.png)

> **Update your older patches.** Until 29 December 2026, a building you unticked under "Recruits it" could still recruit the unit in game. This is fixed. If you unticked a building, open your patch together with its mods and save it again. "Update check" tells you if a patch needs it.

## What it does

- Give units SFO-style limits from buildings
- See limits that several units share, and let a unit join one of SFO's
- Choose which buildings and factions can recruit them
- Change price, stats, traits, abilities and auto resolve values, with an SFO unit beside them to compare
- See every change you have made, and undo it
- Check your patches after a mod updates
- Merge several patches into one

Your changes are saved as a small patch of their own. The original mods are never changed.

## How to start

1. Open the tool and press **Help** in the top right corner.
2. Read "Make your first patch".

You need the SFO Grimhammer mod, the unit mod you want to change, any patches you already use for it, and the game's `db.pack`.

**To use it offline:** press **Code**, then **Download ZIP**, unpack it and open `index.html`.

## Read this before you change a unit

- **Open everything the unit uses:** the mod, every submod and patch for it, and `db.pack` from the game's `data` folder. If a pack is missing, the tool cannot see what is in it, and your patch may cancel its work.
- **"Shared limit" means the unit is already limited.** Several units count towards the same number. Do not give such a unit a cap of its own, because it then has to fit within both.
- **Look at the red text before you save.** It tells you if a building stops recruiting the unit. Be extra careful with custom factions, landmarks and units with their own way of recruiting.
- **Keep a copy of your old patch** and test in a new campaign.

If something goes wrong in game, take your patch out first and see if the problem is gone. Please do not ask the authors of the original mods to fix problems that come from a patch you made here.

Thanks to DoubleFishes for finding that earlier versions could not see shared limits.

## Good to know

- Close the game before you replace a patch.
- Test big changes in a new campaign. Old saves may not load.
- If the tool says a pack "uses a newer layout", the game's data format has changed and the tool needs an update.
- Found a bug? Open an issue here. Say which mods you had open and what the message said.

## For AI assistants

[GUIDE FOR CLAUDE.md](GUIDE%20FOR%20CLAUDE.md) explains how SFO patches work behind the scenes. You do not need it to use the tool.

## Make your own version

You are welcome to copy, change and share this tool under the [MIT License](LICENSE). Press **Fork** at the top of this page to get your own copy. Please keep the licence texts, including the ones in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

## Credits

The table layouts come from [RPFM schemas](https://github.com/Frodo45127/rpfm-schemas) by Frodo45127. Compressed files are read with [fzstd](https://github.com/101arrowz/fzstd) by Arjun Barrett. Both are under the MIT License, see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

Made with help from Claude, an AI model by Anthropic.

Unofficial fan tool, not made or supported by the SFO team, Creative Assembly or Games Workshop. If you share a patch, credit the authors of the mods it changes.

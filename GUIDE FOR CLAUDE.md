# Guide for Claude: making SFO patches for unit mods

This file is for an AI assistant helping someone make unit mods for Total War: WARHAMMER III fit SFO Grimhammer. It holds what was learned while building `SFO patch maker.html`. Most of it was read from mod files, and some was confirmed in game. The difference is marked where it matters. Mods and the game change, so check facts against the user's own files.

## Start here

1. Ask the user what they want: one unit fixed, one mod, or a check of all their mods. Also ask for their balance rules (see "Balance").
2. For one or a few units, suggest `SFO patch maker.html`. It does limits, buildings, faction locks, prices, stats, auto resolve values, traits, abilities and unit removal, with undo. Its Help button explains it.
3. Use scripts for work across many mods, or for things the tool cannot do.
4. Never change the original mods or the game folder. Always save a separate patch pack.

**Files to ask for**
- The full `sfo_grimhammer_3_main.pack`
- The unit mods and every patch the user already has for them
- Optional game files from `Total War WARHAMMER III\data`: `db.pack`, `local_en.pack`

Workshop mods are in `Steam\steamapps\workshop\content\1142710\<number>`.

If the user has no way to share large files, note that only the `db\` and `text\` entries of a pack are needed. Copying just those makes the file far smaller.

## Reading and writing packs

- `SFO patch maker.html` is a complete reference: it contains the table layouts (`SCHEMA`), a pack reader (`readPack`), a table reader and writer (`decode`, `encode`) and a pack writer (`makePack`). Read it before writing your own.
- Packs are `PFH5`. Tables are at `db\<table>\<file name>`. Texts are `.loc` files.
- Entries can be compressed with zstd or LZ4. Both occur in SFO patches.
- Table layouts have a version number. If a version is unknown, stop. Get the current layout from RPFM's schema instead of guessing.
- Check every table you read: all bytes must be used up exactly.

**How overriding works**
- A row with the same key in another pack overrides the original row.
- A table file with the same path and file name replaces the whole file. That is how rows can be removed.
- Packs earlier in the load order win, so patch names start with `!!!!!`.
- Do not judge the winner by table file name alone. Patches with SFO values were seen to win in game where the file names suggested otherwise. Check the user's load order (`used_mods.txt` in the game folder) and ask for a screenshot.
- Always copy a row from the highest-priority patch, not from the original mod. Otherwise the patch cancels earlier fixes.

## Limits from buildings (confirmed in game)

1. `main_units_tables`: set `campaign_cap` to 0.
2. `unit_sets_tables`: add an own set.
3. `unit_set_to_unit_junctions_tables`: put the unit in the set.
4. `effects_tables`: add an own effect. Copy the other columns from an existing SFO cap effect.
5. `effect_bonus_value_ids_unit_sets_tables`: link effect and set with `unit_cap`.
6. `building_effects_junction_tables`: one row per building, scope `faction_to_faction_own_unseen`, value = how much it adds.
7. A `.loc` line `effects_description_<effect>`, for example `Unit name capacity: %+n`.

- An upgraded building replaces the lower level's bonus. Every level needs its own value.
- With cap 0 and no building that raises it, the unit can never be recruited.
- The capacity line on a building shows for every owner. It does not prove that the unit can be recruited.

## Shared limits (confirmed in game)

SFO and the base game also limit units in a second way. The unit keeps `campaign_cap` -1, so it looks uncapped. **Always check both ways before you call a unit uncapped.**

- `unit_allowances_tables`: the list, the faction set it counts for and a starting number (`point_cap`). An empty faction set seems to mean everyone.
- `unit_lists_tables` and `unit_to_unit_list_junctions_tables`: which units are in the list. They all count towards one number.
- `effect_bonus_value_unit_list_junctions_tables`: effects that raise it, with `unit_allowance_point_cap_mod`. Buildings give them through `building_effects_junction_tables`.
- `faction_set_items_tables`: which factions a set covers. Rows with `remove` are exceptions.

**Rules**
- SFO uses this for all its limited Cathay units, Stormfiends and others. The base game uses it for Vampire Counts, Chaos Dwarfs and Nagash. Many submods add their own lists.
- Do not add a normal cap to such a unit. It would have to fit within both.
- To let a unit join a list: one row in `unit_to_unit_list_junctions_tables`, and `campaign_cap` -1.
- A list counts only for its faction set. The same unit can be limited for one faction and free for another.
- Old submods can point at an SFO limit that no building raises any more. The unit then shows 0/0 or a strange number such as 0/100.

**SFO's race sets (read from the tables)**
- Units with a building limit are often in the sets `cap` and `cap_<race>`, for example `cap_emp`. SFO's faction traits add 100 to `cap`, and most take 100 away from the race's own set. For its own race the two cancel out. Units of other races, such as allied recruits, get 100.
- Some races have no -100, for example Cathay and the Vampire Counts. A unit of theirs in `cap` gets 100 extra. Chaos and Nurgle get far more.
- So check the sum for the unit's own race. In `cap` but not in a set with -100: the limit does almost nothing. In the race set but not in `cap`: 100 is missing, and the unit cannot be recruited.

## Recruitment and faction locks

- `building_units_allowed_tables`: which buildings offer the unit.
- `units_to_groupings_military_permissions_tables`: which race groups may use it. A unit with no permission cannot be recruited by anyone.
- `units_to_exclusive_faction_permissions_tables`: permission for a single faction.

**To lock a unit to one faction (confirmed in game):** add the exclusive row, and remove the unit from the race groups by replacing the mod's table file without those rows. Leave the faction column in `building_units_allowed_tables` empty.

**Did not work**
- Naming the faction in `building_units_allowed_tables`: the unit disappeared for that faction too.
- Removing the race permission with `twad_key_deletes_tables`: other factions kept the unit.
- Removing a mod's row in `building_units_allowed_tables` with `twad_key_deletes_tables`: the building kept recruiting the unit.

**To take away a mod's row, write that mod's table file again without it** (same path and file name, in a pack that loads first). Confirmed in game for permissions and for recruitment buildings. Keep every other row in the file. Different units can share the same `key` in different files, so match on key and unit.
- Deleting building entries and adding new ones: the unit went missing. Correct the existing entries with the same keys instead.

Also check that the mod's military groups exist in SFO. Some mods use groups that SFO does not have.

## Stats

- `main_units`: price, upkeep, soldiers, cap. `land_units`: health, armour, attack, defence, leadership, charge, ammunition.
- `melee_weapons`, `missile_weapons`, `projectiles`, `projectiles_explosions`: damage, reload, range, blast.
- Contact effects: `contact_phase` on melee weapons, `contact_stat_effect` on projectiles.
- Traits: `unit_attributes_to_groups_junctions`. Abilities: `land_units_to_unit_abilites_junctions` (this spelling is the game's own).
- **Shared rows:** several units often use the same weapon, projectile, land unit or trait group. Count the users first. If a row is shared, or belongs to SFO or the base game, make a copy with a new key and point only this unit at the copy.
- Changing `num_men` for cavalry also needs `num_mounts` in `land_units`.
- Health per model can include a part from the model's own entry, so `bonus_hit_points` is not always the full number shown.

## Auto resolve

- `main_units` has two fixed values per unit: `melee_cp` and `missile_cp`. In SFO their sum is almost always half of `recruitment_cost` (median 0.50 across about 1,300 units, regiments of renown included).
- Many mods use the full price, and some use far less. The values do not follow when a price changes, so set them in the same step.
- Keep the unit's own split between melee and missile. The patch maker has a filter that finds values that are off, and a button that fixes them.
- Be careful with summons and scripted units: their prices are often placeholders. A high value on a strictly limited unit or a cheap regiment of renown can be on purpose.
- Abilities can add to it: `additional_melee_cp` and `additional_missile_cp` in `unit_special_abilities`. Difficulty, general level, spells and settlement battles have modifiers in `autoresolver_modifier_group_to_modifiers`.
- The formula is not in the tables. What modders write about it comes from testing, much of it in Warhammer II, so do not present it as fact.

## Balance

Ask for the user's rules before changing anything. The rules used in the original project were:
- Modest changes. Do not make units identical to SFO's. Keep what makes them special.
- Do not weaken unique, legendary or strictly limited units. A unit limited to one must be worth recruiting.
- Limits on all tier 4 and higher units. Tier 3 only where it makes sense.
- Regiments of renown may be special or cheap.

**How to compare**
- Compare with SFO units of the same role, a similar price and the same buildings, for the same faction.
- Compare whole units: soldiers x health, and soldiers x damage / attack interval. With fewer soldiers, each one must be stronger to be equal.
- For missile units, include projectiles per shot, blast, reload, range and ammunition.
- Speed, flying, auras, regeneration and abilities are hard to put in numbers. Say that the estimate is rough.
- Read the unit's abilities before writing that it lacks something.

**Work in this order**
1. List proposals with reasons and numbers before and after.
2. Let the user choose. Do not change anything they have not approved.
3. Back up the old pack, then apply.
4. Log every changed value so it can be undone.

## The change record

Packs saved by the tool hold their log in `notes.rpfm_reserved`, as `SFO_PATCH_MAKER:` followed by JSON. If a script changes such a pack, add an entry to `log`, or the tool cannot undo that change. Read `recipeNote` and `logView` in the tool for the format.

## Checks before handing over a pack

- Read the pack back and compare it with the old one. Only the intended rows may differ.
- Every key a row points to must exist: weapons, effects, buildings, abilities.
- A change of numbers only must not touch recruitment, permission or cap tables.
- Every limited unit has a building that raises its cap, a building that recruits it, and a permission.
- No unit has both a cap of its own and a shared limit for the same factions, unless its author wanted that.
- The unit's own recruitment buildings are still there, above all for custom factions and landmarks.
- Open the pack in the patch maker, look at "Update check" and try undoing the changes.

## Testing in game

- Close the game before replacing packs. Check date and size of the pack in the folder the game really uses.
- Test with a new campaign. A crash while loading an old save is often the save and not the patch.
- Two units can have the same name. Compare soldiers, price and speed before deciding that a change failed.
- Do not say that something works until the user has seen it in game.

**Scripts:** a mod script that checks `cm:is_new_game()` after a delay can be skipped, because an early save makes it false. This stopped a faction's start setup in one mod. The fix was to run it at the first tick.

## Sharing

Do not include SFO's or other authors' files in a download. If a patch contains files copied from a mod, ask the author and give credit. List the needed mods as required items on the Workshop page.

# MineTweaker handlers

## Durability

* Change tool durability
* Warning: Not guaranteed to work, especially for modded tools

```
mods.vanilla.Durability(tool, durability);
```

Example:
```
mods.vanilla.Durability.set(<minecraft:wooden_pickaxe>, 2);
```

## Harvest Level

* For items this changes or adds the harvest level for a certain tool type. Setting the harvest level negative removes the capability for it to harvest blocks of that tool type.
* For blocks it changes the harvest tool type and level. Supports metadata.
* item: item or block to set the harvest level for
* tool: which tool type can be used to harvest the block or the tool acts as. Vanilla types are "pickaxe", "axe" and "shovel"
* level: harvest level.

Caveats:
* Not guaranteed to work, especially for modded tools and blocks
* Vanilla basic tools (pickaxe, axe, shovel) are hardcoded to their tool type. You can change the level, but not change the type or add a type. This can also apply to modded tools based on those, use `/mt handextra` to detect if this is the case.
* You cannot change if a block is harvestable with an empty hand or not.

```
mods.vanilla.HarvestLevel.set(item, tool, level);
```

Example:
```
mods.vanilla.HarvestLevel.set(<SextiarySector:ShippingBox>, "pickaxe", 0);
mods.vanilla.HarvestLevel.set(<DCsAppleMilk:defeatedcrow.chalcedonyKnife>, "pickaxe", 5);
```

# MineTweaker console commands

`/minetweaker handextra`

Dump extra information about the held item, useful for the vanilla MineTweaker commands.

# Vanilla console commands

`/blockstats [range]`

Dump block statistics around player in a certain range to the logs folder. The format is a `;` separated csv file.

`/loadorder`

Dump mod load order to chat and the logs folder. The format of the file in the logs folder is a `;` separated csv file and contains extra information (eg dependencies). `[v0.2]`

# MineTweaker handlers

## Block Property [`v0.3`]

* Change block properties: hardness, blast resistance, emitted light level (0-15) and light opacity (0-255)
* Warning: Not guaranteed to work, especially for modded blocks
* Property values beyond the fist are optional but must be given in order. You can use `null` to forgo changing a value (including the first).
* For `lightOpacity` 0 means fully transparent for light, 255 is fully opaque

```
mods.vanilla.BlockProperty.set(block, hardness, resistance, lightLevel, lightOpacity);
mods.vanilla.BlockProperty.resistance(block, resistance);
mods.vanilla.BlockProperty.lightLevel(block, lightLevel, lightOpacity);
mods.vanilla.BlockProperty.lightOpacity(block, lightOpacity);

```

Example:
```
mods.vanilla.BlockProperty.set(<minecraft:obsidian>, 1.0, 5.0, null, 0.0);
mods.vanilla.BlockProperty.lightLevel(<minecraft:stone>, null, 0.0);
```

## Durability

* Change tool durability
* Warning: Not guaranteed to work, especially for modded tools

```
mods.vanilla.Durability.set(tool, durability);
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

Dump extra information about the held item or block, useful for the vanilla MineTweaker commands.

# Vanilla console commands

`/blockstats [range]`

Dump block statistics around player in a certain range to the logs folder. The format is a `;` separated csv file.

[v0.3] includes block hardness (H), blast resistance, emitted light level (LL) and light opacity (LO)

`/loadorder`

Dump mod load order to chat and the logs folder. The format of the file in the logs folder is a `;` separated csv file and contains extra information (eg dependencies). `[v0.2]`

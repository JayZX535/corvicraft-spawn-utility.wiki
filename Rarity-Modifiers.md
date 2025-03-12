Rarity modifiers are an advanced feature designed for use with modded spawns.  Please note that they are _not_ applied to CorviCraft's vanilla spawn overrides, and must be intentionally included by modded spawns in order to affect their chances.  All rarity modifiers are multiplied together to find the final rarity for an entry at the time of spawning.

Their intended implementation is to generate a number from 0.0 - 1.0 that can be used as a percentile chance of spawning an entity successfully or cancelling its spawn (traditionally with 1.0 representing 100% chance of allowing the spawn, and 0.0 representing 0%).  However, as some mods may utilize their own methods for handling rarity, it is worth referring to mod-specific documentation to see if there are differences.
# Base Rarity
Base rarity is a static value from 0.0-1.0 that can be used to set the overall chances of a given spawn entry.  It is particularly useful when it comes to limiting spawn chances for biomes which have few default entries, making them prone to overspawning (such as the desert and badlands).  It is assigned using the `base_rarity` field.  The following will set the base rarity of an entry to 0.85:
```
"base_rarity": 0.85
```
# Weather Rarity
Weather rarity allows for the assignment of different values for different forms of weather (clear, raining, and thundering).  By default, all rarities are assigned to 1.0 unless stated otherwise.  The following will set the weather rarity value to 1.0 when thundering, 0.5 when raining, and 0.25 when clear.
```
"weather": {
  "rain": 0.5,
  "clear": 0.25
}
```

# Moon Rarity
Moon rarity allows for the assignment of different values for different phases of the moon (full, waxing/waning gibbous, first/last quarter, waxing/waning crescent, and new).  By default, all rarities are assigned to 1.0 unless stated otherwise, however if some values have been assigned, the values _between_ them will be auto-calculated.  For example, if the full moon is assigned to 0.75 and the new moon is assigned to 0.25, the first and last quarters will be automatically assigned to 0.5, and the other values will be calculated from that.  So, assigning the following will actually automatically set up a gradient of values from 1.0 at the new moon to 0.5 at full.
```
"moon": {
  "full": 0.5
}
```
Any value can be manually overridden by defining it here, however.  The following would manually assign _all_ moon values:
```
"moon": {
  "full": 0.5,
  "waning_gibbous": 0.25,
  "last_quarter": 0.1,
  "waning_crescent": 0.05,
  "new": 0.0,
  "waxing_crescent": 0.05,
  "first_quarter": 0.1,
  "waxing_gibbous": 0.25
}
```
# Combined Example
Multiple rarity values can be combined to achieve a final rarity.  For example, this will create an entry with a maximum 0.5 rarity on a new moon during a thunderstorm, and minimum 0.0625 rarity on a full moon in clear weather.
```
"rarity_modifiers": {
  "base_rarity": 0.5,
  "moon": {
    "full": 0.5
  },
  "weather": {
    "clear": 0.25,
    "rain": 0.5
  }
}
```
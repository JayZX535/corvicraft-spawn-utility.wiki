This page covers user end configuration of the spawns JSON system, as set up in the `config` folder of your Minecraft installation.  To configure spawns for vanilla using CorviCraft Spawns, you will need the `corvicraftspawns` folder.  Other mods that rely on CorviCraft Spawns are each given their own folder, usually corresponding to their modid.

The spawns system is broken up into two parts: The `spawns.json` file, which is used to pair biomes with spawn sets, and the `spawn_sets` folder, which contains the spawn set files themselves.  For more information about each, read on below.
# Spawns.json
`spawns.json` is a file which defines lists of biomes that are then paired with a spawn set.  This allows a single set of spawn entries to be applied across multiple appropriate biomes.  For example, with Minecraft's default spawn rates, all biomes in the End should _only_ spawn endermen, and use the same rates for doing so.  As such, all four end biomes are assigned to the default spawn set `the_end`.
```
{
   "biomes": [
      "minecraft:end_barrens",
      "minecraft:end_midlands",
      "minecraft:end_highlands",
      "minecraft:small_end_islands",
      "minecraft:the_end"
   ],
   "spawn_set": "the_end"
}
```
Similarly, there are several default biomes which have no spawns other than monsters, which spawn in darkness underground or at night, and some ambient mobs.  As such, these biomes have by default been configured to use the `dark_only` spawn set.
```
{
   "biomes": [
      "minecraft:badlands",
      "minecraft:eroded_badlands",
      "minecraft:snowy_beach",
      "minecraft:stony_peaks",
      "minecraft:stony_shore",
      "minecraft:wooded_badlands"
   ],
   "spawn_set": "dark_only"
}
```
You can assign as many biomes as you want to a single spawn set. However, failing to provide a biome list will cause the entry to be skipped.  Assigning a biome to multiple sets will cause the last loaded set to take effect.
# Spawn Sets
Spawn sets contain the actual list of weighted entries which should spawn in a given biome.  This may be very small or very large.  For example, the aforementioned spawn set `the_end` contains only a single entry for endermen:
```
{
  "replace_existing": true,
  "spawns": [
    {
      "entity_type": "minecraft:enderman",
      "weight": 10,
      "pack_min": 4,
      "pack_max": 4,
      "spawn_category": 1,
      "rarity_modifiers": {
        "base_rarity": 1.0
      }
    }
  ]
}
```
It is important to note that the `replace_existing` field will cause any entries for entities whose spawns are controlled by the given mod to be removed before any new entries are added.  So, creating a spawn set with no spawn entries...
```
{
  "replace_existing": true,
  "spawns": []
}
```
...will remove all existing spawns for entities controlled by the given mod without adding any new ones, thereby rendering all biomes to which this set is applied completely empty.  Spawn configurations in the `corvicraftspawns` folder are used to control vanilla entities, so in this case, doing so would remove all vanilla mobs from this biome (provided vanilla spawn overriding is also enabled in the main config).  However, it would leave entries from other mods untouched.  This is intentional and used to minimize conflicts with other mods.

_In general_ it is only necessary to use the `replace_existing` field when you are setting up a mod to alter spawns from another source (such as using CorviCraft Spawns to alter vanilla spawns, or making an addon for another mod to add configuration for its spawn rates).  If you are just using CorviCraft Spawns as a dependency for entities from your _own_ mod to make their spawns configurable in the first place, `replace_existing` is somewhat of a moot point, as there will be no existing entries to replace in the first place.

`spawns`, meanwhile, contains a list of spawn entries that will be applied to any biomes to which this spawn set is assigned.  Spawn entries are discussed in more detail below.
# Spawn Entries
A basic spawn entry has five components: The type of the entity being spawned, the category to which the entry should be assigned, the weight of the spawn entry, the minimum attempted pack size, and the maximum attempted pack size.  Using our enderman example, this looks something like the following.
```
"entity_type": "minecraft:enderman",
"weight": 10,
"pack_min": 4,
"pack_max": 4,
"spawn_category": 1
```
Entity type is fairly straightforward, and is just the registered name as the entity.  This is whatever you would use to summon it via the `/summon` command.

Weight is a representation of the odds of this entry being rolled when a new mob spawn occurs in this category.  Note that this is _not_ a straight percent.  In the case above, endermen are the only entry in the monster pool, and therefore have 10 chances out of 10 total weight to spawn, meaning that 100% of spawns will be endermen.  If we were to add an entry for zombies with a weight of five, endermen would have a 66% chance (10 weight out of 15 total) of spawning, while zombies would have a 33% chance (5 weight out of 15 total).  _In general_ a higher weight means a greater percentage of spawns, but in cases where the total pool is limited, it can also lead to strange behavior.  This is why adding a mob to the desert may cause it to overspawn, for example.  Advanced tools (such as Rarity Modifiers) can help mitigate those cases, however, as they are not a default feature for vanilla spawns, they are discussed in a separate section.

`pack_min` and `pack_max` represent the minimum and maximum number of spawns that will be attempted for a given spawn attempt.  Please note that some of these spawns may fail, resulting in a lower number of spawns!  However, even if some attempts fail, the _maximum_ will never be exceeded.  So, our endermen will spawn _up to, but never more than_ four times for each attempt.

Lastly, the category of the spawn represents the cases in which the game attempts to spawn it.  For example, _creatures_ are spawned passively on chunk generation (usually), while _monsters_, _ambients_, and _water creatures_ spawn and despawn dynamically during game play depending on distance to the player.  _This is important, as spawning creatures that do not despawn in dynamically will almost always lead to overspawning_.  Please be aware of the rules for each spawn category before adding creatures to it.  In general, most cases will fall under _creature_ or _monster_.  Spawn categories and their numerical designations are as follows (with creature acting as default):
0. Creature
1. Monster
2. Ambient
3. Axolotl
4. Underground Water Creature
5. Water Creature
6. Water Ambient
7. Misc.
Looking back at our endermen entry, this tells us that they are being spawned into the world as monsters- which is appropriate, as endermen will despawn when too far from the player.

We will not be addressing rarity modifiers here. They will be discussed in their own section, as they are not applied to vanilla.
# Putting it all together
Now that we've discussed how to assemble a spawn entry, let's view it in context of a set.  What if we want to add packs of zombies to the end?  Well, we might try setting our `the_end` spawn set to something like this.
```
{
  "replace_existing": true,
  "spawns": [
    {
      "entity_type": "minecraft:enderman",
      "weight": 10,
      "pack_min": 4,
      "pack_max": 4,
      "spawn_category": 1,
      "rarity_modifiers": {
        "base_rarity": 1.0
      }
    },
    {
      "entity_type": "minecraft:zombie",
      "weight": 5,
      "pack_min": 1,
      "pack_max": 4,
      "spawn_category": 1,
      "rarity_modifiers": {
        "base_rarity": 1.0
      }
    }
  ]
}
```
This will spawn a pack of up to 4 endermen (with 4 spawns attempted) 66% of the time when a new monster spawns, and a pack of up to 4 zombies (with 1-4 spawns attempted) 33% of the time.  But what if we _only_ want zombies?
```
{
  "replace_existing": true,
  "spawns": [
    {
      "entity_type": "minecraft:zombie",
      "weight": 10,
      "pack_min": 4,
      "pack_max": 4,
      "spawn_category": 1,
      "rarity_modifiers": {
        "base_rarity": 1.0
      }
    }
  ]
}
```
Setting up the `the_end` file like this will spawn zombies 100% of the time, with no endermen.  Note that if `replace_existing` was set to false, vanilla's endermen spawn with a weight of 10 would also be preserved, resulting in 50% endermen and 50% zombies.
This page covers user-end usage of the spawns JSON system.  For a code-side setup tutorial on registering entity spawns, please refer to [TBD].
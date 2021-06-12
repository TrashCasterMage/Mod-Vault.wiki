# researches.json

researches.json is what I would consider to be the "meat" of Vault Research. Here, you'll define most of your researches, including what mods a research locks, what actions are restricted by the research, its name, and its cost.

This file contains two lists: MOD_RESEARCHES, and CUSTOM_RESEARCHES. An empty researches.json would look something like this:

```json
{
  "MOD_RESEARCHES": [
    
  ],
  "CUSTOM_RESEARCHES": [
    
  ]
}
```

From here, you'll want to start adding elements to the lists (in between the square brackets). MOD_RESEARCHES is the easiest — and probably most often used — list, so we'll start there.

## Mod Researches Entry

For this section, you're going to need a series of list elements that tell the research system what mods are locked behind the research, what kind of restrictions are placed on that mod, what the display name of the research is, and what the research's cost will be. Each element in the list should follow this format:
```json
{
  "modIds": [
    "modID",
    "anotherID"
  ],
  "restrictions": {
    "restricts": {
      "CRAFTABILITY": true,
      "ENTITY_HITTABILITY": false,
      "BLOCK_HITTABILITY": false,
      "USABILITY": false,
      "BLOCK_INTERACTABILITY": false,
      "DIMENSION_TRAVEL": false,
      "ENTITY_INTERACTABILITY": false,
      "EQUIP": false
    }
  },
  "name": "Research Name",
  "cost": 2
}
```

The modids should be replaced with the IDs of the mods you want to lock behind this research. So, for example, if you wanted to lock the mods Create and Quark behind this research, your entry would look like:
```json
{
  "modIds": [
    "create",
    "quark"
  ],
  "restrictions": {
    "restricts": {
      "CRAFTABILITY": true,
      "ENTITY_HITTABILITY": false,
      "BLOCK_HITTABILITY": false,
      "USABILITY": true,
      "BLOCK_INTERACTABILITY": false,
      "DIMENSION_TRAVEL": false,
      "ENTITY_INTERACTABILITY": false,
      "EQUIP": false
    }
  },
  "name": "Research Name",
  "cost": 2
}
```

Now, we look at the restrictions. If you want information on what exactly the different restrictions do, you can scroll to the bottom of the page, but their function should _mostly_ be apparent from their names. Each restriction requires either a "true" or a "false" value, as above, and will default to false if the entry is left blank. In other words, our above config could be rewritten as follows:
```json
{
  "modIds": [
    "create",
    "quark"
  ],
  "restrictions": {
    "restricts": {
      "CRAFTABILITY": true,
      "USABILITY": true
    }
  },
  "name": "Research Name",
  "cost": 2
}
```

Finally, we need to give our research a name and a cost. The name must match across _all_ of the config files, so make sure you remember it. Create and Quark certainly don't have a lot in common, but they do both improve automation in ways that feel more vanilla than many other mods. We'll give this research the name "Expanded Automation", and we'll cost it at 5 research points. Finally, this research looks like:
```json
{
  "modIds": [
    "create",
    "quark"
  ],
  "restrictions": {
    "restricts": {
      "CRAFTABILITY": true,
      "USABILITY": true
    }
  },
  "name": "Expanded Automation",
  "cost": 5
}
```

Our first research entry is done. For a lot of situations, you can probably copy and paste this entry, and then modify the modIds, name, and cost, except for the occasional situation where you need to mix-and-match restrictions. **Also, don't forget to put a comma after the } so you can continue the list.**

## Custom Researches Entry

Now that you have your mod researches done, you've found that you have some researches that require some extra fine-tuning. Or maybe you just want to lock access to the Nether behind a research. Either way, that's where custom researches come in. These, obviously, go in the "CUSTOM_RESEARCHES" list rather than the "MOD_RESEARCHES" list, and are quite a bit more complicated than mod researches. Here is what a completely empty custom researches entry looks like.
```json
{
  "itemRestrictions": {
        
  },
  "blockRestrictions": {
        
  },
  "entityRestrictions": {
        
  },
  "dimensionRestrictions": {
    
  },
  "name": "Custom Research Example",
  "cost": 100
}
```

Generally, it's pretty similar to mod researches, except rather than declaring entire mods, _you need to declare each individual thing you want to restrict._ You can, obviously, leave any of these empty if you don't have any restrictions of that type you want to put in your modpack. For the sake of brevity, below is a custom research entry with one item in each restrictions list.
```json
{
  "itemRestrictions": {
    "appliedenergistics2:molecular_assembler": {
      "restricts": {
        "CRAFTABILITY": true,
        "ENTITY_HITTABILITY": true,
        "BLOCK_HITTABILITY": true,
        "USABILITY": true,
        "EQUIP": true
      }
    }
  },
  "blockRestrictions": {
    "minecraft:furnace": {
      "restricts": {
        "BLOCK_HITTABILITY": true,
        "BLOCK_INTERACTABILITY": true
      }
    }
  },
  "entityRestrictions": {
    "minecraft:villager": {
      "restricts": {
        "ENTITY_HITTABILITY": true,
        "ENTITY_INTERACTABILITY": true
      }
    }
  },
  "dimensionRestrictions": {
    "minecraft:the_nether": {
      "restricts": {
        "DIMENSION_TRAVEL": true
      }
    }
  },
  "name": "Custom Research Example",
  "cost": 100
}
```
The above example shows all of the possible restrictions for each restrictions list. The name functions the same as it does in the mod researches list, as does the cost. Again, you can copy and reuse parts of this throughout your CUSTOM_RESEARCHES list where applicable.

## Restriction Types

The following are the different types of restrictions currently in Vault Research, and what they do:
* **CRAFTABILITY:** Stops the player from crafting the item, closing the screen and tossing the ingredients out into the world when they do so.
* **ENTITY_HITTABILITY:** Stops the player from damaging the entity. For entities, this includes with bow and arrow, or anything where the damage's "true source" is the player. If this restriction is used on items, it stops the player from damaging any entities with that item.
* **BLOCK_HITTABILITY:** For blocks, stops the player from hitting or breaking the block. For items, stops the player from hitting or breaking any blocks with that item.
* **USABILITY:** For items, stops the player from using (right-clicking) the item.
* **BLOCK_INTERACTABILITY:** For blocks, stops the player from interacting with (right-clicking on) the block. For items, stops the player from interacting with any blocks while using the item.
* **DIMENSION_TRAVEL:** For dimensions, stops the player from being able to travel to that dimension (WARNING: This is dangerous with the end due to the lava pool underneath the portal).
* **ENTITY_INTERACTABILITY:** For entities, stops the player from interacting with (right-clicking on) the entity. For items, stops the player from interacting with any entities while using the item.
* **EQUIP:** For items, stops the player from holding the item (in main or off-hand), and stops the player from equipping the item as armor.
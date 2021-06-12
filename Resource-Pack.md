# Resource Pack
Vault Research relies on the modpack maker using some sort of resource pack loader, such as [Openloader.](https://www.curseforge.com/minecraft/mc-mods/open-loader) This allows the modpack maker to use custom textures for their research icons, and also to modify the language used in the mod away from "Research" and potentially towards something more flavorful for their pack.

**This page assumes you know how to make resource packs already, and mostly just tells you where files go in the pack.**

## Textures

You can use resource packs to add your own custom research icons. These appear in the rectangles/stars in the research menu. Each texture should be a **16x16 png file** whose name exactly matches that of the "texture" entry of the research it corresponds to (in researches_gui_styles.json). So, if your "texture" entry is "pizza", then your png should be "pizza.png". These textures should go in the following path in the resource pack:

```assets/vault_research/textures/gui/research_icons/```

## Language

You can also use resource packs to modify the language used by the mod. Your lang files should go in ```assets/vault_research/lang/```. The default en_us lang file is below:

```
{
  "itemGroup.vault_research": "Vault Research",
  "item.vault_research.research_orb": "Research Orb",
  "item.vault_research.orb_frame": "Research Frame",
  "item.vault_research.research_shard": "Research Shard",
  "item.vault_research.research_essence": "Research Essence",
  "key.category.vault_research": "Vault Research",
  "key.vault_research.open_ability_tree": "Open Research Menu",
  "tooltip.requires_research": "Requires Research:",
  "overlay.requires_research.usage": "You need to research %s in order to use this item.",
  "overlay.requires_research.craft": "You need to research %s in order to craft this item.",
  "overlay.requires_research.hit_block": "You need to research %s in order to hit this block.",
  "overlay.requires_research.hit_entity": "You need to research %s in order to hit this entity.",
  "overlay.requires_research.interact_block": "You need to research %s in order to interact with this block.",
  "overlay.requires_research.interact_entity": "You need to research %s in order to interact with this entity.",
  "overlay.requires_research.dimension": "You need to research %s in order to travel to this dimension.",
  "overlay.requires_research.equip": "You need to research %s in order to equip this item.",
  "dialog.research.already_unlocked": "Researched",
  "dialog.research.unlock": "Research",
  "overlay.unspent_points.singular": " unspent research point",
  "overlay.unspent_points.plural": " unspent research points",
  "overlay.level.prefix": "",
  "screen.tabname.research": "Research"
  
}
```
Below is a list of each item in the lang file, and what it corresponds to.

* **"itemGroup.vault_research":** The name of the creative tab of the mod.

* **"item.vault_research.research_orb":** The name of the research orb item.

* **"item.vault_research.orb_frame":** The name of the orb frame item

* **"item.vault_research.research_shard":** The name of the research shard item.

* **"item.vault_research.research_essence":** The name of the research essence item.

* **"key.category.vault_research":** The name of the category in the keybindings menu.

* **"key.vault_research.open_ability_tree":** The name of the keybind for opening the research menu.

* **"tooltip.requires_research":** The text added to an item tooltip if you haven't unlocked that item.

* **"overlay.requires_research.usage":** The overlay text that pops up when you attempt to use an item that you haven't researched. **%s is the name of the research it requires.**

* **"overlay.requires_research.craft":** The overlay text that pops up when you attempt to craft an item that you haven't researched. **%s is the name of the research it requires.**

* **"overlay.requires_research.hit_block":** The overlay text that pops up when you attempt to hit/break a block that you haven't researched.

* **"overlay.requires_research.hit_entity":** The overlay text that pops up when you attempt to hit/damage an entity that you haven't researched.

* **"overlay.requires_research.interact_block":** The overlay text that pops up when you attempt to interact with/right click on a block that you haven't researched.

* **"overlay.requires_research.interact_entity":** The overlay text that pops up when you attempt to interact with/right click on an entity that you haven't researched.

* **"overlay.requires_research.dimension":** The overlay text that pops up when you attempt to travel to a dimension that you haven't researched.

* **"overlay.requires_research.equip":** The overlay text that pops up when you attempt to equip an item that you haven't researched.

* **"dialog.research.already_unlocked":** In the research menu, the text that appears on the research button when you've already unlocked that research.

* **"dialog.research.unlock":** In the research menu, the text that appears on the research button next to the research's cost when you've not yet unlocked that research.

* **"overlay.unspent_points.singular":** In the top right of the player's HUD and in the research menu, the text that appears to the right of the number of unspent research points the player has _when the player has exactly one unspent research point_.

* **"overlay.unspent_points.plural":** In the top right of the player's HUD and in the research menu, the text that appears to the right of the number of unspent research points the player has _when the player has more than one unspent research point_.

* **"overlay.level.prefix":** In the player's HUD, above the food bar, a level bar always displays that shows the player's current level. This text appears to the right of that number, and will center properly.

* **"screen.tabname.research":** In the top left of the research menu, underneath the flask research icon, the text that displays.
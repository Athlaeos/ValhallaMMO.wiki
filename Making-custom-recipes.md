**Do not edit the recipe files unless you know what you're doing!!**
<br><br><br>

Recipes are created and edited within `/val recipes`, this command alone is good enough for most of your needs.<br>
If you're in need of creating many similar recipes, use `/val recipes copy <oldrecipe> <newrecipe>`, this creates a copy of `<oldrecipe>` which is then named `<newrecipe>`. Of course, fill in any name you want.

To create a recipe from a command use `/val recipes new <recipetype> <name>`

After executing one of these commands, a menu opens in which you get to manage your recipe(s). The menu depends on the command and recipe type.

### The standard recipe management menu
Accessed with `/val recipes`<br><br>
![image](https://github.com/Athlaeos/ValhallaMMO/assets/35800803/427770a3-defe-441b-a423-f16404fe8642)

Each button represents a recipe type, with the exception of the Barrier button (red crossed out circle in top middle) which represents `disabled vanilla recipes`.<br><br>
Each of these recipes will open an overview showing all recipes of that type (or all vanilla recipes in the case of the disabled recipes button)<br><br>
`Crafting Table` = Shaped(or shapeless) crafting table recipes<br>
`Brewing Stand` = Brewing recipes<br>
`Smithing Table` = Smithing recipes<br>

`Furnace` = Furnace recipes<br>
`Blast Furnace` = Blasting recipes<br>
`Smoker` = Smoking recipes<br>
`Campfire` = (Soul) Campfire recipes<br>

`Anvil` = Immersive recipes (custom type)<br>
`Cauldron` = Cauldron recipes (custom type)<br>

### Crafting table recipes

**Current limitations:**<br>
Custom ingredients (especially those with custom model data) may not be displayed very accurately in the recipe book. A description is added to these recipes to try and make their ingredients clearer

![image](https://github.com/Athlaeos/ValhallaMMO/assets/35800803/1f19a657-6a55-4b48-8514-239c195f5719)<br>

A rather intimidating menu opens up for crafting table recipes

The center grid represents the shape of the actual recipes.<br>
If the recipe is shapeless, this shape does not matter.

Each button determines the properties of this recipe<br>
<details>
<summary>Buttons</summary>
`Yellow Lock` = Unlocked for everyone or not. Recipes that are not unlocked for everyone will need to be unlocked explicitly through perk rewards. Recipes that *are* unlocked for everyone will be accessible regardless of permissions <br>
`Name Tag` = Recipe display name. This is how the recipe displays its item name in the recipe book<br>
`Writable Book` = Recipe description. This is how the recipe displays its item lore in the recipe book. `%shape%` may be used as placeholder within this description to insert the shape of this recipe, which might communicate the recipe requirements better to the player<br>
`Grey cube with green outline` = Environmental block conditions. May be used to add condition requirements to recipes based on the surrounding area. For example, you may configure recipes to require an anvil nearby to be able to craft it<br>
`Redstone Lamp` = Hidden from recipe book on/off<br>
`Grey sword with purple "V"` = Require ValhallaMMO equipment. If enabled, any tool/armor used in the recipe must have ValhallaMMO properties, vanilla items will not be allowed<br>
`Anvil #1` = Select tinkering item. See Anvil #2 for context. Allows you to select which specific item you want this recipe to tinker<br>
`Anvil #2` = Tinkering recipe. Tinkering recipes will instead of crafting a new item, use an existing item used in the crafting grid as output before editing. If no specific item is selected, it will take the first item that is either a tool or a piece of armor<br>
`Small iron ingot with "!"` = Ingredient options. Here you select which item(s) are allowed to be used as recipe ingredients. You can use this to configure if a stick may be replaced with a Blaze rod or bamboo for example. **After selecting the option, you must drop it onto the ingredient you want to have this property**<br>
`Slimeball` = Shapeless on/off<br>
`Sledgehammer` = Tool requirement button. A "tool" in this context is an item that is required to craft the recipe. The tool button cycles through numbers which represent an item ID, and a matching type. If the button is set to require "1" for example, it expects an item with a tool ID of "1". -1 means no tool is required (default). If no specific item in the grid is appointed as the expected "tool", then the tool only has to be present in the player's inventory, otherwise the specific item in the grid must be said tool. Tools have their durability reduced by 1 for each recipe crafted with them, if they are damageable<br>
`Mouse cursor pointing to hammer` = Tool selection button. Drag-and-drop on the item in the grid to select it as the required tool. See description for "Sledgehammer" for context<br>
`Writable book in purple outline` = Dynamic item modifier button. Dynamic item modifiers are functions which edit an item's properties. This is the backbone of ValhallaMMO's custom item modification system
</details>

### Brewing recipes



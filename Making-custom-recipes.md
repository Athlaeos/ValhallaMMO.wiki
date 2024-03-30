**Do not edit the recipe files unless you know what you're doing!!**
<br><br><br>

Recipes are created and edited within `/val recipes`, this command alone is good enough for most of your needs.<br>

If you're in need of creating many similar recipes, use `/val recipes copy <oldrecipe> <newrecipe>`, this creates a copy of `<oldrecipe>` which is then named `<newrecipe>`. Of course, fill in any name you want.

To edit a recipe directly use `/val recipes edit <recipe>`

To create a recipe from a command use `/val recipes new <recipetype> <name>`<br>
Valid recipe types:
- blasting
- brewing
- campfire
- cauldron
- crafting_table
- furnace
- immersive
- smithing
- smoking


Every recipe type generally has two modes, `tinker` and `regular`. <br>
- `tinker` mode implies that the item used for recipe input is not consumed, but used to form the recipe output. This can be used to create recipes that only change an existing item's properties instead of creating a brand new item. <br>
- `regular` mode, as you'd expect, does not do this. It just creates a new pre-defined item. 

Every recipe type can also execute a number of item editing functions on the output item, called *Dynamic Item Modifiers*. <br>
These item functions are responsible for ValhallaMMO's skill-based stat scaling, on potions for Alchemy and on equipment for Smithing. <br>
See [Dynamic Item Modifiers]()
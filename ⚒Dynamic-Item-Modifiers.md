Dynamic item modifiers are powerful item editing functions that are able to edit an item's properties based on a player's own stats. They're used everywhere in the plugin and are responsible for making item scale with a player's skill and adding custom properties to items. <br>
Dynamic item modifiers may also be executed in a specific order, and can also be used to apply specific item conditions to recipes to limit which items may be used during crafting.

Modifiers may be applied on individual held items using `/val modify <modifier> <args> <player>`

## Modifiers
| ID | Description |
| --- | --- |
| `mining_speed` | Sets the Mining Power of the item. For reference: <br>`wooden tools = 2`<br>`stone tools = 4`<br>`iron tools = 6`<br>`diamond tools = 8`<br>`netherite tools = 9`<br>`golden tools = 12` |
| `mining_exceptions_add` | Sets the Mining Power of the item towards specific blocks |
| `mining_hardness_translation_add` | Makes the item mine one type of block as if it was made out of another type of block |
| `loot_table` | Adds a loot table to the item. <br>- If the item is a container, the loot table will populate the container when placed and opened. <br>- If the item is a block, the loot table will drop when the block is placed and broken. <br>- If the item is just a regular item, it will be rewarded to the player when right-clicked. In this case an additional property may be added in which the player may choose which loot drops they want |
| `dummy_helmet` | Marks the item as a dummy helmet. When placed on an armor stand, it will be turned into a DPS testing dummy |
| `cost_money` | Makes the recipe in which it is used require and consume an amount of money to craft. Requires Vault installed |
| `cost_experience` | Makes the recipe in which it is used require and consume an amount of experience orbs to craft |
| `counter_compare_item` | Compares the `counter value` tag on the item to the `counter limit` tag on the item. Cancels the recipe if the `counter value` exceeds `counter limit`. If the item does not have this tag, it defaults to `0` |
| `counter_compare_number` | Compares the `counter value` tag on the item to the given number. Cancels the recipe if the `counter value` exceeds the given number |
| `counter_compare_player` | Compares the `counter value` tag on the item to the player's counter limit stat. Cancels the recipe if the `counter value` exceeds that of the player's stat |
| `counter_increment` | Increases or decreases the `counter value` tag on the item, or adds it if it does not exist | 
| `counter_set_item_limit` | Sets the `counter limit` tag on the item | 
| `smithing_tags_add` | Adds the given smithing tags to the item. Smithing tags may be used for condition checks or to add lore flavor text to the item. Tags can have a level assigned, and if an item already has one of the given tags, its level is added to the given level |
| `smithing_tags_require` | Requires the item to have all or some of the given tags, otherwise the recipe is cancelled |
| `smithing_tags_forbid` | Requires the item to not have all or any of the given tags, otherwise the recipe is cancelled |
| `smithing_tags_remove` | Removes the given smithing tags from the item |
| `smithing_tags_clear` | Removes all smithing tags from the item |
| `enchant_randomly` | Randomly enchants an item given a level |
| `enchantments_clear` | Clears all enchantments from the item |
| `enchant_add_<enchantment> ` | Enchants an item with the given enchantment with a given level, potentially scaling with the player's Enchanting skill |
| `amount_add` | Increases or decreases the item's amount | 
| `amount_randomized` | Randomizes the item's amount |
| `amount_scale` | Scales the item's amount with the player's Smithing skill |
| `amount_set` | Sets the item's amount |
| `color_decimal` | Sets the color of the item according to a decimal value. Only works on colorable items like leather armor or potions |
| `color_rgb` | Sets the color of the item according to RGB values. Only works on colorable items like leather armor or potions |
| `custom_model_data` | Sets the item's custom model data |
| `custom_id` | Sets a custom `id` tag to the item, can be used with ingredient choices to require a very specific ingredient |
| `rename` | Renames an item. Within the GUI this can only be configured by using another renamed item to copy its name over |
| `sweeping_removal` | Nullifies all sweeping damage the item can do. Does not remove the sweeping effects, though, I don't think I can do that |
| `durability_randomize` | Randomly damages the item's durability |
| `repair_number` | Repairs the item by a set amount |
| `repair_scale` | Repairs the item by a given fraction |
| `durability_scale` | Scales the item's max durability with one of the player's skills |
| `durability_max_set` | Sets the item's default max durability |
| `equipment_type` | Sets the item's tagged equipment type, which overrides their hardcoded default value |
| `flag_<flag>` | Adds the given item flag to the item, see [Flags]() |
| `replace` | Replaces the item with another |
| `replace_keep_amount` | Replaces the item with another, but keeps the amount of the previous item |
| `material` | Changes the item's base type only |
| `unbreakable` | Makes the item unbreakable | 
| `weight_class` | Changes the weight class of the item, overriding its hardcoded default value. Affects the light/heavy weapons/armor skills |
| `replace_by_custom` | Replaces the item with one of the registered items in `/val items` |
| `signature` | Adds the player's signature to the item's lore |
| `smithing_neutral_quality_set` | Sets the item's neutral smithing quality. See [Smithing](https://github.com/Athlaeos/ValhallaMMO/wiki/Indepth-Skills:-Smithing) for more details |
| `smithing_quality_add` | Adds smithing quality to the item, or combines it with previous quality values if present |
| `smithing_quality_multiply` | Multiplies the existing smithing quality value of the item |
| `smithing_quality_randomize` | Randomizes the existing smithing quality value to a given range off the existing value |
| `smithing_quality_scale` | Applies a smithing quality value to the item scaling with the player's smithing skill |
| `smithing_quality_set` | Sets the item's smithing quality |
| `tool_id` | Sets the item's tool ID, which can be used to have recipes require the presence or usage of that tool to craft |
| `transform_netherite` | Changes the item's material to be that of netherite, and resets its default stats accordingly | 
| `transform_diamond` |  Changes the item's material to be that of diamond, and resets its default stats accordingly | 
| `transform_iron` |  Changes the item's material to be that of iron, and resets its default stats accordingly | 
| `transform_gold` |  Changes the item's material to be that of gold, and resets its default stats accordingly | 
| `transform_chainmail` |  Changes the item's material to be that of chainmail, and resets its default stats accordingly | 
| `transform_leather` |  Changes the item's material to be that of leather, and resets its default stats accordingly | 
| `requirement_add_<skill>` | Adds a skill level requirement to the item. If the level requirement is not met, the item's stats will be greatly diminished |
| `arrow_behavior_antigrav` | When applied on arrows, makes them antigravity | 
| `arrow_behavior_dragonball` | When applied on arrows, turns them into a dragon fireball when shot |
| `arrow_behavior_explosive` | When applied on arrows, makes them explode on hit | 
| `arrow_behavior_very_explosive` | When applied on arrows, makes them explode several times on hit | 
| `arrow_behavior_immunityvoid` | When applied on arrows, makes them remove immunity frames on hit | 
| `arrow_behavior_incendiary` | When applied on arrows, makes them light an area on fire on hit | 
| `arrow_behavior_largefireball` | When applied on arrows, turns them into a large fireball when shot | 
| `arrow_behavior_lightning` | When applied on arrows, makes them spawn lightning on hit | 
| `arrow_behavior_smallfireball` | When applied on arrows, turns them into a small fireball when shot | 
| `arrow_behavior_teleportation` | When applied on arrows, makes them teleport the shooter to the hit location | 
| `alchemy_tags_add` | Adds the given alchemy tags to the item. Alchemy tags may be used for condition checks or to add lore flavor text to the item |
| `alchemy_tags_require` | Requires the item to have all or some of the given tags, otherwise the recipe is cancelled |
| `alchemy_tags_forbid` | Requires the item to not have all or any of the given tags, otherwise the recipe is cancelled |
| `alchemy_tags_remove` | Removes the given alchemy tags from the item |
| `alchemy_tags_clear` | Removes all alchemy tags from the item |
| `potion_type_forbid_<type>` | Forbids a specific potion type from being used. Valid types are `thick`, `awkward`, `water`, `mundane` |
| `potion_type_require_<type>` | Requires a specific potion type to be used. Valid types are `thick`, `awkward`, `water`, `mundane` |
| `potion_type_set` | Sets the potion type of the potion |
| `transmutation_potion` | Converts the potion to Draught of Midas (See [Alchemy](https://github.com/Athlaeos/ValhallaMMO/wiki/Indepth-Skills:-Alchemy)) |
| `potion_amplifier_scale` | Scales the amplifier(s) of the potion's potion effects according to player skill |
| `potion_duration_scale` | Scales the duration(s) of the potion's potion effects according to player skill |
| `potion_effect_convert` | Converts the given potion effects found on the item into another potion effect |
| `chocolate_milk_from_milk` | Converts milk to chocolate milk |
| `reward_item` | Rewards the player with an item |
| `reward_money` | Rewards the player with an amount of money |
| `reward_vanilla_experience` | Rewards the player with an amount of experience orbs |
| `food_nullify_effects` | When applied to food, nullifies any potion effect it would normally give (e.g. Golden Apples, Rotten Flesh) |
| `food_type` | Changes the food class of the item, overriding its hardcoded value. See [Foods](https://github.com/Athlaeos/ValhallaMMO/wiki/Foods-%F0%9F%A5%AA) |
| `food_value` | Changes how many hunger points eating this food will restore |
| `food_saturation` | Changes how many saturation points eating this food will restore |
| `bait_power` | Adds a `bait power` tag to the item. When fishing this bait is consumed, and grants that catch fishing luck equal to the amount of bait power the item had (to be expanded upon in the future) |
| `armor_set` | Sets an `armor set` tag to the item. Armor sets are defined in `/val armorsets`. When wearing a full set of armor with matching armor set tags the player receives stat buffs according to what's defined with the armor set |
| `custom_durability_set` | Sets the custom max durability of the item (I don't think this needs to exist because a duplicate exists but here we are lol) |
| `custom_durability_remove` | Removes any custom durability from the item |


## Attributes
Each attribute adds the following modifiers. See [Attributes](https://github.com/Athlaeos/ValhallaMMO/wiki/%F0%9F%9B%A0Custom-Item-Attributes) for a list<br><br>
\<attribute\> should be the attribute IN LOWER CASE <<not like this<br>
| ID | Description |
| --- | --- |
| `attribute_add_<attribute>` | Adds the given attribute as default stat to the item.  |
| `attribute_remove_<attribute>` | Removes the given attribute from the item |
| `attribute_scale_<attribute>` | Scales the given attribute according to one of the player's skills. Default value remains unchanged, only the actualized stat changes |

## Potion Effects
Each potion effect adds the following modifiers. See [Potion Effects]() for a list<br><br>
\<effect\> should be the potion effect IN LOWER CASE <<not like this<br>
| ID | Description |
| --- | --- |
| `potion_effect_add_<effect>` | Adds the given potion effect as default effect to the item |
| `permanent_effect_add_<effect>` | Permanent potion effects are effects that are repeatedly applied on the player, making them virtually permanent as long as the player possesses the item. Only registered for vanilla potion effects, as most custom potion effects have an attribute stat doing the same thing |
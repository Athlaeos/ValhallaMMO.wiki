The plugin adds a whole lot of custom attributes for items. Here they're listed

For many of these stats it will be helpful to know what they do, which you can check out [Stats](https://github.com/Athlaeos/ValhallaMMO/wiki/Stats-%E2%9A%94) for more info

| ID | Type | Description |
| --- | --- | --- |
| `BOW_STRENGTH` | Scalar | Adds velocity to shot arrows. Works on bows and crossbows |
| `ARROW_DAMAGE` | Value | Sets the arrow's attack damage. For reference, a plain non-power bow shot arrow has a base damage of `1.5` |
| `AMMO_CONSUMPTION` | Negative Scalar | Reduces ammo consumption by the given amount |
| `ARROW_VELOCITY` | Scalar | Same as BOW_STRENGTH, except it's intended to be used on arrows. It works on bows as well, though |
| `ARROW_PIERCING` | Value | (Whole numbers only) Adds piercing to the shot projectile. Can be applied on bows as well |
| `KNOCKBACK` | Scalar | Affects attacker knockback |
| `STUN_CHANCE` | Chance | Grants you a chance to stun the target | 
| `BLEED_CHANCE` | Chance | Grants you a chance to inflict bleeding on target |
| `BLEED_DAMAGE` | Value | Affects bleeding tick damage of bleeds applied by you |
| `BLEED_DURATION` | Game Ticks | Affects bleeding duration of bleeds applied by you |
| `CRIT_CHANCE` | Chance | Grants you a chance to inflict a critical hit |
| `CRIT_DAMAGE` | Scalar | Affects the bonus damage of critical hits inflicted by you |
| `ARMOR_PENETRATION_FLAT` | Value | Grants you armor penetration |
| `LIGHT_ARMOR_PENETRATION_FLAT` | Value | Grants you light armor penetration |
| `HEAVY_ARMOR_PENETRATION_FLAT` | Value | Grants you heavy armor penetration |
| `ARMOR_PENETRATION_FRACTION` | Scalar | Grants you fractional armor penetration |
| `LIGHT_ARMOR_PENETRATION_FRACTION` | Scalar | Grants you fractional light armor penetration |
| `HEAVY_ARMOR_PENETRATION_FRACTION` | Scalar | Grants you fractional heavy armor penetration | 
| `LIGHT_ARMOR_DAMAGE` | Scalar | Affects your additional damage for each piece of light armor the enemy is wearing |
| `HEAVY_ARMOR_DAMAGE` | Scalar | Affects your additional damage for each piece of heavy armor the enemy is wearing |
| `IMMUNITY_BONUS_FRACTION` | Scalar | Multiplies your immunity frames after taking damage |
| `IMMUNITY_BONUS_FLAT` | Value | (Whole numbers only) Affects your immunity frames after taking damage |
| `IMMUNITY_REDUCTION` | Scalar | Multiplies the target's immunity frames after you damage them. This multiplication happens after any bonuses are applied |
| `DAMAGE_UNARMED` | Scalar | Affects your damage dealt while not holding any weapons |
| `DAMAGE_MELEE` | Scalar | Affects your damage dealt with melee attacks (not bows) |
| `DAMAGE_RANGED` | Scalar | Affects your damage dealt with ranged attacks (not melee) |
| `DAMAGE_ALL` | Scalar | Affects any damage you deal |
| `ATTACK_REACH` | Value | Affects your melee attack reach | 
| `VELOCITY_DAMAGE` | Scalar | Affects how much damage you deal depending on how fast you approach the target |
| `DISMOUNT_CHANCE` | Chance | Grants you a chance to forcefully remove the target from their mount (if any) |
| `DAMAGE_RESISTANCE` | Scalar | Affects how much damage of most types you take |
| `EXPLOSION_RESISTANCE| Scalar | Affects how much explosion damage you take |
| `FALL_DAMAGE_RESISTANCE` | Scalar | Affects how much fall damage you take |
| `FIRE_RESISTANCE` | Scalar | Affects how much fire damage you take |
| `MAGIC_RESISTANCE` | Scalar | Affects how much magic damage you take |
| `BLEED_RESISTANCE` | Scalar | Affects how much bleed damage you take |
| `STUN_RESISTANCE` | Scalar | Affects how long you are stunned for, should you be stunned |
| `POISON_RESISTANCE` | Scalar | Affects how much poison damage you take |
| `PROJECTILE_RESISTANCE` | Scalar | Affects how much projectile damage you take |
| `MELEE_RESISTANCE` | Scalar | Affects how much melee damage you take |
| `BLUDGEONING_RESISTANCE` | Scalar | Affects how much bludgeoning damage you take |
| `LIGHTNING_RESISTANCE` | Scalar | Affects how much lightning damage you take |
| `FREEZING_RESISTANCE` | Scalar | Affects how much freezing damage you take |
| `RADIANT_RESISTANCE` | Scalar | Affects how much radiant damage you take |
| `NECROTIC_RESISTANCE` | Scalar | Affects how much necrotic damage you take |
| `DODGE_CHANCE` | Chance | Grants you a chance to avoid damage completely | 
| `HEALING_BONUS` | Scalar | Multiplies your health regeneration |
| `FOOD_CONSUMPTION` | Scalar | When negative, decreases hunger loss. When positive, makes you hungrier |
| `COOLDOWN_REDUCTION` | Scalar | Affects the cooldowns of your active abilities (such as Parry, Tree Capitator, etc.` |
| `EXPLOSION_POWER` | Scalar | Affects the blast radius of your TNT |
| `CRAFTING_SPEED` | Scalar | Affects the speed at which you craft/cool when using `immersive` or `cauldron` type recipes. See [Making Custom Recipes](https://github.com/Athlaeos/ValhallaMMO/wiki/Making-custom-recipes) for more info |
| `ALCHEMY_QUALITY` | Value | Affects the quality of your brewed potions |
| `ALCHEMY_QUALITY_FRACTION` | Scalar | Multiplies your alchemy skill |
| `ENCHANTING_QUALITY` | Value | Affects the strength of your enchantments |
| `ENCHANTING_QUALITY_FRACTION` | Scalar | Multiplies your enchanting skill |
| `ANVIL_QUALITY_FLAT` | Value | Affects how capable you are at combining enchantments on the anvil. Uses the same scaling as enchanting |
| `ANVIL_QUALITY_FRACTION` | Scalar | Multiplies your anvil combining skill |
| `SMITHING_QUALITY` | Value | Affects the quality of your crafted equipment |
| `SMITHING_QUALITY_FRACTION` | Scalar | Multiplies your smithing skill |
| `BREWING_INGREDIENT_CONSUMPTION` | Negative Scalar | Reduces ingredient consumption while brewing |
| `BREWING_SPEED` | Scalar | Affects how quickly you brew potions |
| `POTION_CONSUMPTION` | Negative Scalar | Reduces drank/thrown potion consumption |
| `THROWING_VELOCITY` | Scalar | Multiplies projectile speed of thrown projectiles (such as ender pearls, snowballs, potions) |
| `MINING_RARE_DROPS` | Value | Grants additional luck while mining, which may affect rare drops. Only blocks that give Mining EXP will be affected |
| `MINING_DROPS` | Scalar | Affects how many items you get from mining blocks. Only blocks that give Mining EXP will be affected |
| `WOODCUTTING_RARE_DROPS` | Value | Grants additional luck while woodcutting, which may affect rare drops. Only blocks that give Woodcutting EXP will be affected |
| `WOODCUTTING_DROPS` | Scalar | Affects how many items you get from cutting logs. Only blocks that give Woodcutting EXP will be affected |
| `DIGGING_RARE_DROPS` | Value | Grants additional luck while digging, which may affect rare drops. Only blocks that give Digging EXP will be affected |
| `DIGGING_DROPS` | Scalar | Affects how many items you get from digging. Only blocks that give Digging EXP will be affected |
| `FARMING_RARE_DROPS` | Value | Grants additional luck while farming, which may affect rare drops. Only blocks that give Farming EXP will be affected |
| `FARMING_DROPS` | Scalar | Affects how many items you get from farming. Only blocks that give Farming EXP will be affected |
| `SKILL_EXP_GAIN` | Scalar | Multiplies all your skill EXP, except for Power |
| `VANILLA_EXP_GAIN` | Scalar | Multiplies your exp orb values, granting you more or less vanilla exp |
| `DAMAGE_TAKEN` | Scalar | Affects how much damage you take. Behaves as a negative DAMAGE_RESISTANCE |
| `REFLECT_CHANCE` | Chance | Grants you a chance to reflect damage taken back to the attacker |
| `REFLECT_FRACTION` | Scalar | Affects how much of the damage you take is reflected back to the attacker, if REFLECT_CHANCE procs |
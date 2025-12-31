## Permanent Potion Effects

The name is somewhat outdated now, because these effects don't have to be permanent. 

Permanent potion effects are custom or vanilla potion effects that can trigger under certain conditions. They may be added to a player directly through perk rewards, or be added to items through item modifiers. 

If a player has multiple of the same permanent effects active with the same trigger types, they are added together by default. If a player for example has 4 pieces of armor each granting 5% crit chance while in the dark, they will get 20% crit chance while in the dark. In config.yml this may be changed so it instead takes the highest value of the effects. 

### Items
If you want to add a permanent effect to an item, you can do so through modifiers. `/val modify` is the more difficult approach because you just need to know the name of these modifiers. Using `/val items` is easier. <br>
Register the item that you want to modify in `/val items`, a menu will open and if you navigate to the last page (if you aren't there already) there's a `+` icon you can click with your item on your cursor. It will ask you the name under which to register your items. Say it in chat (message is not sent), and it is registered. Then you can click it and add some modifiers. 

If you want to add a vanilla permanent effect to your item, navigate to the "vanilla potion effects" category in the modifier selection menu. There you should see a bunch of modifiers that add these permanent effects. 

Selecting the modifier adds it to the item, and you can configure it here as well. There's a `duration`, a `amplifier`, and a `trigger condition` button. The duration and amplifier determine the duration and strength of the potion effect, just like in vanilla minecraft. The `trigger condition` determines *when* and *on who* this effect should be applied. 

A list of triggers are here: 

| Trigger Type | Description |
| --- | --- |
| constant | Triggers every 0.5 seconds, always |
| on_fire_damage | Triggers when taking fire damage |
| on_projectile_damage | Triggers when taking projectile damage |
| on_magic_damage | Triggers when taking magic (harming potions) damage |
| on_explosion_damage | Triggers when taking explosion damage |
| on_melee_damage | Triggers when taking melee damage |
| on_poison_damage | Triggers when taking poison damage |
| on_necrotic_damage | Triggers when taking necrotic (wither, unholy (hexblade)) damage |
| on_radiant_damage | Triggers when taking radiant (holy (hexblade)) damage |
| on_falling_damage | Triggers when taking fall damage |
| on_bleed_damage | Triggers when taking bleed damage |
| on_freezing_damage | Triggers when taking freezing (powdered snow) damage |
| on_lightning_damage | Triggers when taking lightning damage |
| on_bludgeoning_damage | Triggers when taking bludgeoning (morningstars and warhammers) damage |
| on_other_damage | Triggers when taking some other damage (can be cramming, suffocation, or undefined damage) |
| on_damaged | Triggers when taking damage of any kind |
| on_attack_inflict_enemy[type] | Triggers when you attack an enemy, and the enemy receives the effect. [type] is optional, but can be replaced with whatever damage type you want to exclusively trigger this effect on. (example on_attack_inflict_enemyfire only triggers on fire damage) |
| on_attacked_inflict_enemy[type] | Triggers when you're attacked, and the attacker receives the effect. [type] is optional, but can be replaced with whatever damage type you want to exclusively trigger this effect on. (example on_attacked_inflict_enemyfire only triggers on fire damage) |
| on_attack_inflict_self[type] | Triggers when you attack an enemy, and you receive the effect. [type] is optional, but can be replaced with whatever damage type you want to exclusively trigger this effect on. (example on_attack_inflict_selffire only triggers on fire damage) |
| on_attacked_inflict_self[type] | Triggers when you're attacked, and you receive the effect. [type] is optional, but can be replaced with whatever damage type you want to exclusively trigger this effect on. (example on_attacked_inflict_selffire only triggers on fire damage) |
| while_walking | Triggers every 0.5 seconds while not sneaking or sprinting |
| while_sprinting | Triggers every 0.5 seconds while sprinting |
| while_sneaking | Triggers every 0.5 seconds while sneaking |
| while_in_combat | Triggers every 0.5 seconds while in active combat |
| while_out_of_combat | Triggers every 0.5 seconds while out of combat |
| while_light | Triggers every 0.5 seconds while you're exposed to light (does not include outside during daytime) |
| while_day | Triggers every 0.5 seconds while it's day |
| while_dark | Triggers every 0.5 seconds while in absolute darkness (does not include outside during nighttime) |
| while_night | Triggers every 0.5 seconds while it's nighttime |
| while_night_or_dark | Triggers every 0.5 seconds while it's nighttime, or are in absolute darkness |
| while_night_or_light | Triggers every 0.5 seconds while it's nighttime, or are exposed to some light |
| while_day_or_dark | Triggers every 0.5 seconds while it's day, or are in absolute darkness |
| while_day_or_light | Triggers every 0.5 seconds while it's day, or are exposed to some light |
| while_light_and_outside | Triggers every 0.5 seconds while you're outside and it's light |
| while_light_and_sheltered | Triggers every 0.5 seconds while you're sheltered and it's light |
| while_day_and_outside | Triggers every 0.5 seconds while you're outside during the day |
| while_day_and_sheltered | Triggers every 0.5 seconds while you're sheltered during the day |
| while_dark_and_outside | Triggers every 0.5 seconds while you're outside and it's dark |
| while_dark_and_sheltered | Triggers every 0.5 seconds while you're sheltered and it's dark |
| while_night_and_outside | Triggers every 0.5 seconds while you're outside during nighttime |
| while_night_and_sheltered | Triggers every 0.5 seconds while you're sheltered during nighttime |
| while_night_or_dark_and_outside | Triggers every 0.5 seconds while you're outside in the dark or during nighttime |
| while_night_or_dark_and_sheltered | Triggers every 0.5 seconds while you're sheltered in the dark or during nighttime |
| while_night_or_light_and_outside | Triggers every 0.5 seconds while you're outside in some light or during nighttime |
| while_night_or_light_and_sheltered | Triggers every 0.5 seconds while you're sheltered in some light or during nighttime |
| while_day_or_dark_and_outside | Triggers every 0.5 seconds while you're outside in the dark or during daytime |
| while_day_or_dark_and_sheltered | Triggers every 0.5 seconds while you're sheltered in the dark or during daytime |
| while_day_or_light_and_outside | Triggers every 0.5 seconds while you're outside in some light or during daytime |
| while_day_or_light_and_sheltered | Triggers every 0.5 seconds while you're sheltered in some light or during daytime |
| while_in_water | Triggers every 0.5 seconds while you're in water |
| while_not_in_water | Triggers every 0.5 seconds while you're not touching water |
| on_health_reached_<percentage>_<healed/harmed/both> | Triggers when your health has passed the <percentage>, either from healing, taking damage, or both. on_health_reached_0.3_harmed for example triggers when you take damage from above 30% health to below 30% health |
| while_health_threshold_<above/below>_<percentage> | Triggers while your health is above/below the <percentage>. while_health_threshold_above_0.3 for example triggers while you have above 30% health |
| while_moon_phase_<phase> | Triggers while the moon is at a certain phase |
| on_eat_<foodclass> | Triggers when food of a certain food class has been eaten |
| while_in_world_<world> | Triggers while in the given world |
| while_not_in_world_<world> | Triggers while not in the given world |
| while_mounted | Triggers while mounting an entity |
| while_unmounted | Triggers while not mounting an entity |
| while_flying | Triggers while flying/gliding |
| while_not_flying | Triggers while not flying/gliding |
| while_blocking | Triggers while blocking | 
| while_not_blocking | Triggers while not blocking |
| on_parry_inflict_enemy | Triggers onto the enemy whenever you parry their attack | 
| on_parried_inflict_enemy | Triggers onto the enemy whenever they parry your attack |
| on_parry_inflict_self | Triggers onto yourself whenever you parry an enemy attack | 
| on_parried_inflict_self | Triggers onto yourself whenever they parry your attack |
| on_crit_inflict_enemy | Triggers onto the enemy whenever you critical hit them | 
| on_critted_inflict_enemy | I think you get it |
| on_crit_inflict_self |  | 
| on_critted_inflict_self |  |
| on_bleed_inflict_enemy | Triggers onto the enemy whenever you inflict them with bleeding | 
| on_bled_inflict_enemy |  |
| on_bleed_inflict_self |  | 
| on_bled_inflict_self |  |
| on_bleed_inflict_enemy | Triggers onto the enemy whenever you inflict them with bleeding | 
| on_bled_inflict_enemy | etc. |
| on_bleed_inflict_self |  | 
| on_bled_inflict_self |  |
| on_stun_inflict_enemy | Triggers onto the enemy whenever you inflict them with a stun | 
| on_stunned_inflict_enemy | etc. |
| on_stun_inflict_self |  | 
| on_stunned_inflict_self |  |
| on_collect_exp | Triggers whenever you absorb an exp orb |
| on_block_break_<blocks> | Triggers whenever you break one of the given blocks. Example on_block_break_GRASS_BLOCK/STONE/COBBLESTONE |
| on_block_place_<blocks> | Triggers whenever you place one of the given blocks. Example on_block_break_GRASS_BLOCK/STONE/COBBLESTONE |
| while_potion_affected_<any/all>_<effects> | Triggers while you're affected by one or all of the given effects. Can be custom effects. Example while_potion_affected_any/POISON/REGENERATION/NIGHT_VISION/CRIT_CHANCE |
| while_potion_unaffected_<any/all>_<effects> | Triggers while you're NOT affected by one or all of the given effects. Can be custom effects. Example while_potion_affected_any/POISON/REGENERATION/NIGHT_VISION/CRIT_CHANCE |
| on_potion_affected_<effects> | Triggers whenever you're inflicted by one of the given effects. Can be custom effects. Example on_potion_affected_POISON/REGENERATION/NIGHT_VISION/CRIT_CHANCE |
| while_swimming | Triggers while swimming |
| while_not_swimming | Triggers while not swimming |
| while_touching_water | Triggers when you're in water or outside while it's raining |
| while_not_touching_water | Triggers when you're not in water and not outside when it's raining |
| on_kill_<entities> | Triggers whenever you kill any of the given entity types, or on every kill if undefined |
| while_on_fire | Triggers while on fire |
| while_not_on_fire | Triggers while not on fire |
| while_raining | Triggers while outside during the rain | 
| while_not_raining | Triggers while not outside during the rain |
| while_on_blocks_<blocks> | Triggers while having one of the given blocks under you (example while_on_blocks_DIRT/MYCELIUM/STONE) |
| while_not_on_blocks_<blocks> | Triggers while not having one of the given blocks under you |
| while_in_biomes_<biomes> | Triggers while being in one of the given biomes (example while_in_biomes_BEACH/BADLANDS/DESERT) |
| while_not_in_biomes_<biomes> | Triggers while not being in one of the given biomes |

(Got any suggestions for additional triggers? Let me know!)


This same configuration applies to custom potion effects as well, but you should be in the "custom potion effects" category for those. 

With this mechanic you can, for example, make a nature-themed suit of armor that photosynthesizes light into regeneration. 

### Players
To add these effects on a player directly is a little more challenging. This can only be done through perk rewards (or API, but you probably won't be using that)

You use *perk rewards* for these. As the name implies, these perk rewards are used to grant rewards to (typically) perks. Perks are the individual icons in each skill tree in `/skills` that you can unlock and get some buffs or benefits. Each of these skill trees is defined in their respective skill progression file. For example `skills/smithing_progression.yml`. 

The perk rewards that you can use to distribute or remove permanent effects are<br>
- `permanent_effects_add` <br>
- `permanent_effects_remove` <br>
- `permanent_effects_clear`

For the *add* and *remove* perk rewards you need to pass them a list of formatted bits of text representing the permanent buffs. <br>
Lists are passed through like this<br>
```
perk_rewards:
  permanent_effects_add: 
    - "effect 1"
    - "effect 2"
    - "effect 3"
```

The spacing is important for YML, each indentation must be 2 spaces (TABs don't count). 

The format of each effect goes as follows: <br>
`effect:amplifier:duration:trigger`<br>

For example<br>
`LIFE_STEAL:0.01:100:while_in_combat` 

This grants the player 1% Life Steal for 5 seconds while in combat. The duration is 5 seconds because each second in Minecraft is 20 ticks, so 100 ticks is 5 seconds. 

These perk rewards may also be executed by races or classes in the plugin ValhallaRaces, which you can use to get some interesting race or class effects.

With this mechanic you can, for example, make a player race that turns the player into a vampire of sorts. The player lights on fire (using the "FIRE" effect) while exposed to daylight, and weakens (using the "WEAKNESS" effect) when hit by radiant damage. They could also get increased speed and damage while it's nighttime or dark. 

## Player-readable stats
| Stat | Type | Default | Description |
| --- | --- | --- | --- |
| Weightless Armor | Value | `0.0` | Reduces damage from physical sources, not affected by Light/Heavy Armor skills. See [Armor](https://github.com/Athlaeos/ValhallaMMO/wiki/Mechanics-%E2%9A%99#damage-) |
| Light Armor | Value | `0.0` | Reduces damage from physical sources, affected by Light Armor skill alone. See [Armor](https://github.com/Athlaeos/ValhallaMMO/wiki/Mechanics-%E2%9A%99#damage-) | 
| Heavy Armor | Value | `0.0` | Reduces damage from physical sources, affected by Heavy Armor skill alone. See [Armor](https://github.com/Athlaeos/ValhallaMMO/wiki/Mechanics-%E2%9A%99#damage-) | 
| Toughness | Value | `0.0` | Reduces damage from physical sources by 0.15 damage per point | 
| Armor Penetration | Value | `0.0` | Offensive stat, your attacks deal damage as if your opponent has reduced armor. e.g. `5.0` Armor Penetration would reduce `10.0` Armor to `5.0` Armor |
| Armor Penetration (%) | Scalar | `0.0` | Offensive stat, your attacks deal damage as if your opponent has reduced armor. e.g. `0.5`(50%) Armor Penetration would reduce `20.0` Armor to `10.0` Armor |
| Light Armor Penetration | Value | `0.0` | Offensive stat, identical to Armor Penetration except it only works against Light Armor |
| Light Armor Penetration (%) | Scalar | `0.0` | Offensive stat, identical to Armor Penetration (%) except it only works against Light Armor |
| Heavy Armor Penetration | Value | `0.0` | Offensive stat, identical to Armor Penetration except it only works against Heavy Armor |
| Heavy Armor Penetration (%) | Scalar | `0.0` | Offensive stat, identical to Armor Penetration (%) except it only works against Heavy Armor |
|  |  |  |  |
| Health | Value | `0.0` | Additional max HP |
| Health Multiplier | Scalar | `1.0` | Additional multiplier on max HP (after health stat added) |
| Movement Speed | Scalar | `1.0` | Your movement speed |
| Knockback Resistance | Scalar | `0.0` | Knockback taken from attacks |
| Attack Damage Bonus | Value | `1.0` | Your default melee attack damage (even including fists) |
| Attack Speed | Scalar | `1.0` | Your melee attack speed |
| Luck | Value | `0.0` | Increases your luck, which influences loot drops and RNG mechanics. See [Luck](https://github.com/Athlaeos/ValhallaMMO/wiki/Mechanics-%E2%9A%99#luck-) | 
| Block Reach | Value | `5.0` | (1.20.5+) Your block interaction reach |
| Step Height | Value | `0.5` | (1.20.5+) Your maximum step height | 
| Scale | Scalar | `1.0` | (1.20.5+) Your physical size |
| Gravity | Scalar | `1.0` | (1.20.5+) How badly gravity affects you |
| Safe Falling Distance | Value | `3.0` | (1.20.5+) How far you'd need to fall to start taking fall damage |
| Fall Damage Multiplier | Scalar | `1.0` | (1.20.5+) Virtually identical to Fall Damage Resistance except it doesn't affect kinetic damage from elytra collisions. Affects fall damage you take |
|  |  |  |  |
| Damage Dealt | Scalar | `1.0` | Damage multiplier, both melee and ranged |
| Melee Damage Dealt | Scalar | `1.0` | Melee damage multiplier |
| Ranged Damage Dealt | Scalar | `1.0` | Ranged damage multiplier | 
| Unarmed Damage Dealt | Scalar | `1.0` | Damage multiplier when not wielding any weapon |
| Thrust Damage | Scalar | `0.0` | Damage multiplier based on velocity. `0.3`(30%) thrust damage will grant roughly 30% extra damage if the damager moves towards the target at sprint-jumping speed, and twice as much at twice the velocity |
| Light Armor Damage | Scalar | `0.0` | Damage multiplier for each piece of light armor the target is wearing |
| Heavy Armor Damage | Scalar | `0.0` | Damage multiplier for each piece of heavy armor the target is wearing |
| Fire Damage Bonus | Value | `0.0` | Extra points of fire damage dealt |
| Explosion Damage Bonus | Value | `0.0` | Extra points of explosion damage dealt |
| Poison Damage Bonus | Value | `0.0` | Extra points of poison damage dealt |
| Magic Damage Bonus | Value | `0.0` | Extra points of magic damage dealt |
| Lightning Damage Bonus | Value | `0.0` | Extra points of lightning damage dealt |
| Freezing Damage Bonus | Value | `0.0` | Extra points of freezing damage dealt |
| Radiant Damage Bonus | Value | `0.0` | Extra points of radiant damage dealt |
| Necrotic Damage Bonus | Value | `0.0` | Extra points of necrotic damage dealt |
| Bludgeoning Damage Bonus | Value | `0.0` | Extra points of bludgeoning damage dealt |
| Fire Damage Dealt | Scalar | `1.0` | Fire damage multiplier |
| Explosion Damage Dealt | Scalar | `1.0` | Explosion damage multiplier |
| Poison Damage Dealt | Scalar | `1.0` | Poison damage multiplier |
| Magic Damage Dealt | Scalar | `1.0` | Magic damage multiplier |
| Lightning Damage Dealt | Scalar | `1.0` | Lightning damage multiplier |
| Freezing Damage Dealt | Scalar | `1.0` | Freezing damage multiplier |
| Radiant Damage Dealt | Scalar | `1.0` | Radiant damage multiplier |
| Necrotic Damage Dealt | Scalar | `1.0` | Necrotic damage multiplier |
| Bludgeoning Damage Dealt | Scalar | `1.0` | Bludgeoning damage multiplier |
|  |  |  |  |
| Power Attack Damage | Scalar | `1.5` | Damage multiplier when melee-attacking while falling (also known as Vanilla Crit) |
| Power Attack Radius | Value | `0.0` | Radius in which power attack damage is spread to surrounding entities |
| Power Attack Splash Damage | Scalar | `0.0` | Fraction of power attack damage dealt to surrounding entities in the radius |
| Attack Reach | Value | `3.0` | Melee attack reach |
| Attack Reach Multiplier | Scalar | `1.0` | Melee attack reach multiplier |
| Ranged Inaccuracy | Value | `10.0` | Ranged inaccuracy value while shooting, each point of inaccuracy is roughly 2.7 degrees of spread | 
| Ranged Velocity | Scalar | `1.0` | Velocity multiplier on shot projectiles |
| Knockback | Scalar | `1.0` | Knockback multiplier on attacks |
| Immunity Frames | Value | `10.0` | Immunity frames received after taking damage |
| Immunity Frame Multiplier | Scalar | `1.0` | Immunity frame multiplier after taking damage |
| Bleed Chance | Chance | `0%` | 🍀 (Affected by luck!) Chance to inflict bleeding. See [Bleeding](https://github.com/Athlaeos/ValhallaMMO/wiki/Mechanics-%E2%9A%99#bleeding-) |
| Bleed Damage | Value | `2.0` | Bleed damage per tick of bleeding |
| Bleed Duration | Game Ticks | `80` (2s) | Duration of bleeding |
| Dodge Chance | Chance | `0%` | Chance to avoid melee or ranged damage completely |
| Reflect Chance | Chance | `0%` | 🍀 Chance to reflect damage back to the attacker |
| Reflect Damage | Scalar | `0.0` | Fraction of damage reflected to the attacker if Reflect Chance procs |
| Dismount Chance | Chance | `0%` | 🍀 Chance to forcefully dismount the victim if they are riding something |
| Stun Chance | Chance | `0%` | 🍀 Chance to stun the victim entity. A stunned entity cannot be stunned again for 5 seconds afterwards | 
| Stun Duration | Game Ticks | `20` (1s) | Duration of stuns | 
| Crossbow Magazine | Value | `3` | Amount of times a crossbow can be instantly loaded up should "ammo preservation chance" proc many times in a row, afterwards it needs to be reloaded once manually |
| Shield Disarming | Game Ticks | `0` (0s) | Shield disabling duration after hitting |
| Life Steal | Scalar | `0.0` | The fraction of damage dealt converted to healing for the attacker | 
|  |  |  |  |
| Parry Active Duration | Game Ticks | `0` (0s) | Duration after activating "parry" for which the defender can successfully parry an attack. See [Light Weapons](https://github.com/Athlaeos/ValhallaMMO/wiki/Skills-&-Leveling-%F0%9F%94%BA#light-weapons-) | 
| Parry Vulnerable Duration | Game Ticks | `0` (0s) | Duration after activating "parry" for which the defender will be vulnerable to enemy attacks. Parry active duration takes priority over vulnerable duration. |
| Parry Enemy Debuff Duration | Game Ticks | `0` (0s) | The duration the attacking party will be debuffed for if parry deflects one of their melee attacks |
| Parry Self Debuff Duration | Game Ticks | `0` (0s) | The duration the defending party will be debuffed for if the enemy hits them during the Parry Vulnerable Duration while Parry Active Duration is expired |
| Parry Damage Reduction | Scalar | `1.0` | The damage multiplier taken when a defending party successfully parries an attack | 
| Parry Cooldown | Game Ticks | `-1` (N/A) | The cooldown of an attempted/failed parry | 
| Parry Success Cooldown Reduction | Game Ticks | `0` (0s) | How much a defending party's parry cooldown will be reduced if they successfully parry an attack | 
|  |  |  |  |
All (or most) of ValhallaMMO's mechanics laid out. If there's any missing you'd like to know about, let me know!

### Damage 💥
Damage taken is defined by the following formula
```
damageTaken * (1 - typeResistance) * (1 - trueResistance)
```
Where typeResistance is whatever your total resistance stat is versus the specific damage type, and trueResistance being your generic damage resistance stat. <br><br>
If this damage happens to be physical, the following multiplier is applied again: 
```
resistedDamage * max(0.1, (15 / (15 + armor)) - (toughness * 0.15))
```
Physical damage are all reduced by armor, but some sources may be more effective against armor than others. <br>
If a source has, for example, 50% armor efficiency that means you'll be taking damage from that source as if you were wearing half as much armor. <br><br>
Physical damage sources are:
- Projectile
- Falling blocks (anvil)
- Bludgeoning (at 70% armor efficiency) ❗ Custom damage type
- Melee Attacks
- Sweeping Attacks
- Explosions (at 70% armor efficiency)
- Contact (cacti)
- Falling
- Lava (at 50% armor efficiency)

In simpler terms, every 15 armor the player has increases their *effective* HP by 100%.

Effective HP being the amount of raw damage you can take before death. <br>
If you have 10 hearts of health and have 10 armor, that means you can take 20 hearts of health in damage before dying. 20 armor would make that 30 health, 30 armor 40 health, etc. Each 15 armor is an extra HP bar worth of damage you can take.

Damage is further reduced by toughness, a flat 0.15 damage reduction for each point of toughness you have. That means that with 10 armor toughness, 4 damage is reduced to 2.5. That makes armor toughness especially effective against low damage hits, but rather ineffective against high damage hits. 

Armor cannot reduce damage taken to below 10% of the original damage taken, so there is an armor cap of 150 armor (ignoring toughness)

The damage you take after all those calculations is then further reduced by your aforementioned resistances. 

***

### Damage Types 🔥

**Radiant**<br>
Deals 2x damage against undead, and 1.5x damage against nether mobs, but 0x damage against everything else. 

**Necrotic**<br>
Deals 1x damage against everything BUT undead, and 50% less damage against nether mobs. 


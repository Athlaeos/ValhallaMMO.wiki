Classic is similar to Lite, sharing most of the same perks and recipes, but with a few tweaks.

## Download

### Download [valhallammo_classic.json here](https://github.com/user-attachments/files/17091245/valhallammo_classic.json)<br>

Installation:<br>
1. Server must be off.
2. Insert the following entries into your `smithing.yml` file
<details>
<summary>Smithing.yml</summary>

```
tag_lore:  # DON'T add this file directly, but add the entries below to the tag_lore list
  '8': <lang.smithing-tag-upgrade-slots> 
  '9': <lang.smithing-upgrade-extra-upgrades> 
# 10-20 are occupied by upgrades
  '21': <lang.smithing-upgrade-deepslate-mining> 
# 22-50 are also occupied by upgrades
# 101, 102, and 103 are by default occupied by upgrade slots 1, 2, and 3 respectively. Avoid using.

tag_error_disallowed: # same deal with this
  '8': <lang.smithing-tag-disallowed-upgrade-slots>
  '9': <lang.smithing-upgrade-disallowed-extra-upgrades>
  '10': <lang.smithing-upgrade-disallowed-mining-speed>
  '11': <lang.smithing-upgrade-disallowed-mining-drops>
  '12': <lang.smithing-upgrade-disallowed-mining-luck>
  '13': <lang.smithing-upgrade-disallowed-attack-damage>
  '14': <lang.smithing-upgrade-disallowed-crit-chance>
  '15': <lang.smithing-upgrade-disallowed-attack-speed>
  '16': <lang.smithing-upgrade-disallowed-attack-reach>
  '17': <lang.smithing-upgrade-disallowed-bleed-chance>
  '18': <lang.smithing-upgrade-disallowed-armor-penetration>
  '19': <lang.smithing-upgrade-disallowed-immunity-reduction>
  '20': <lang.smithing-upgrade-disallowed-dismount-chance>
  '22': <lang.smithing-upgrade-disallowed-durability>
  '23': <lang.smithing-upgrade-disallowed-entity-drops>
  '24': <lang.smithing-upgrade-disallowed-lifesteal>
  '25': <lang.smithing-upgrade-disallowed-shield-disarming>
  '26': <lang.smithing-upgrade-disallowed-ammo-consumption>
  '27': <lang.smithing-upgrade-disallowed-stun-chance>
  '28': <lang.smithing-upgrade-disallowed-immunity>
  '29': <lang.smithing-upgrade-disallowed-healing-bonus>
  '30': <lang.smithing-upgrade-disallowed-cooldown-reduction>
  '31': <lang.smithing-upgrade-disallowed-dodge-chance>
  '32': <lang.smithing-upgrade-disallowed-skill-exp>
  '33': <lang.smithing-upgrade-disallowed-vanilla-exp>
  '34': <lang.smithing-upgrade-disallowed-knockback-resistance>
  '35': <lang.smithing-upgrade-disallowed-bleeding-resistance>
  '36': <lang.smithing-upgrade-disallowed-crit-resistance>
  '37': <lang.smithing-upgrade-disallowed-stun-resistance>
  '38': <lang.smithing-upgrade-disallowed-sneak-speed>
  '39': <lang.smithing-upgrade-disallowed-sprint-speed>
  '40': <lang.smithing-upgrade-disallowed-jumps-bonus>
  '41': <lang.smithing-upgrade-disallowed-jump-height>
  '42': <lang.smithing-upgrade-disallowed-fire-damage-multiplier>
  '43': <lang.smithing-upgrade-disallowed-magic-damage-multiplier>
  '44': <lang.smithing-upgrade-disallowed-poison-damage-multiplier>
  '45': <lang.smithing-upgrade-disallowed-radiant-damage-multiplier>
  '46': <lang.smithing-upgrade-disallowed-necrotic-damage-multiplier>
  '47': <lang.smithing-upgrade-disallowed-damage-multiplier>
  '48': <lang.smithing-upgrade-disallowed-smithing-quality>
  '49': <lang.smithing-upgrade-disallowed-alchemy-quality>
  '50': <lang.smithing-upgrade-disallowed-enchanting-quality>
  '100': <lang.smithing-upgrade-disallowed-upgrade-1>
  '101': <lang.smithing-upgrade-disallowed-upgrade-2>
  '102': <lang.smithing-upgrade-disallowed-upgrade-3>

tag_error_required: # and this
  '8': <lang.smithing-tag-insufficient-upgrade-slots>
```

</details>

3. Now you can turn the server on!
4. Download the file above and place it somewhere in your ValhallaMMO directory
5. Ingame, execute the command `/val import valhallammo_classic`
6. Enjoy your content!

## Crafting

First, you'll notice you can no longer craft iron, gold, and diamond gear with plain materials. Your materials will need some extra work before you can work them, and you'll need an anvil!

For iron and gold, first heat your ingots. A furnace, Blast Furnace, or Campfire will work:<br>
![image](https://github.com/user-attachments/assets/0d177eee-b00b-4b54-a4b6-c19ebf5e9cb7)

For diamonds, you'll need to make them unstable first. This is done with ender pearls:<br>
![image](https://github.com/user-attachments/assets/ffb6a1fe-95f8-4e7f-98b7-60ed12960f60)

Then when you put them in a crafting table, you should see a message pop up saying you need an anvil:<br>
![img](https://github.com/user-attachments/assets/883a5b28-125b-4cee-8c76-f286ae010610)

So, make an anvil first (recipe hasn't changed) and put it within 5 blocks of your crafting table:<br>
![image](https://github.com/user-attachments/assets/8e4a8155-19ce-4cdc-bb69-af2e600fc30d)

Now you can craft iron, gold, and diamond gear! It should look something like this:<br>
![image](https://github.com/user-attachments/assets/e62e4140-190e-4f06-b802-f9ea72ff0f2f)

You can now also craft copper gear! Copper serves as an intermediary between stone and iron. <br>
As iron tools are a bit harder to get now, copper tools allow you to mine the same things iron tools allow you to!<br>
![image](https://github.com/user-attachments/assets/854eab52-a7af-479e-8a07-53a3d57e20a0)

You'll notice it has a couple of tooltips. <br>
**Masterful** refers to the quality of the item. This hasn't changed from Lite. Masterful means it's crafted excellently, and far exceeds vanilla expectations.<br>
**Upgrades: 3** refers to the amount of upgrades you can apply on the item. Learn more at the upgrades section.<br>
**Unfit** is applied on any armor you craft, and it means your armor doesn't fit your body all that well yet. You can make it fit better by applying some extra material to the item, like so: <br>
![image](https://github.com/user-attachments/assets/bcde4c74-bce7-44e0-a3f1-b32f18ff5b3c)<br>
This doubles its armor value and grants you more Smithing experience, so it's worth doing!<br>

**Untempered** can only occur on Iron, Gold, Diamond, and Copper equipment. Metallic tools when just crafted will be rather soft and weak. To make them stronger, you have to temper them first. <br>
This is done by first heating the item:<br>
![image](https://github.com/user-attachments/assets/13ceeb7d-77e9-4cde-b237-0c9b1849250a)<br>
And then clicking (or dropping) the item on a water-filled cauldron to cool it:<br>
![image](https://github.com/user-attachments/assets/4bbc99b9-5405-4648-b913-3062ecad7185)<br>
This process doubles the durability on the item, grants you more Smithing experience, and also increases the mining speed on tools! 

Weapons (and tools, technically), except those made of stone or wood, will also get the **Blunt** tooltip, which means the item must be sharpened for it to get the most out of its damage.<br>
This is done by holding right click with the item in hand on a **grindstone**, like so:<br>
![image](https://github.com/user-attachments/assets/d4f2fb97-c2e2-4d70-9c55-769e9ca89cd4)<br>
When sparks fly off the grindstone, your weapon will be sharpened and it will do a lot more damage. This also grants some Smithing experience. 

Sorry, that was a lot of information just now. Don't worry though, here's more<br>

## Upgrades

Each piece of equipment from the starts gets 3 upgrade slots, which you can fill however you want from a pretty decent selection of upgrades.<br>
First, you can add more upgrade slots to the item with the following recipes, up to 6 per item. <br>
![image](https://github.com/user-attachments/assets/08984e7d-8a2f-4386-b067-ea48a8b6d1d6)
![image](https://github.com/user-attachments/assets/221aecd4-02a8-4456-82fe-df4797254850)
![image](https://github.com/user-attachments/assets/5eab206e-3952-4c7a-b64f-d8f2eaaed918)

I'll make the upgrades as compact as I can, bare with me here.<br>
Most upgrades can be applied up to 5 times, they do stack!
<details>
<summary>All the upgrades</summary>

### Anything
![image](https://github.com/user-attachments/assets/f2530268-fbd7-4feb-ab11-b28a1cc5e17f)<br>
**Durable** adds +5% (effective) durability to **all** your equipped items. (anything)

***

### Tools
![image](https://github.com/user-attachments/assets/fc7d219e-dc2a-4480-8b86-398964980d42)<br>
**Energized** adds +1 Mining Power to the item, making it mine blocks faster. For reference, Wood has 2, Iron has 6, Gold has 12. 

![image](https://github.com/user-attachments/assets/54ca7c18-b74b-4a1f-a1d6-d181bc69d72e)<br>
**Extractor** adds +10% Block Drops to the item. 

![image](https://github.com/user-attachments/assets/52a9eedb-bfd7-4ea5-8ddc-92114ba19b21)<br>
**Prospector** adds +1 Mining Luck to the item. Luck currently has no effect on blocks unless your admin has configured a custom loot table for it. 

![image](https://github.com/user-attachments/assets/4403f5f0-7d24-477e-b5ff-7c3b1d91d869)<br>
**Depth Affinity** allows your pickaxe to mine deepslate at the same speed as stone. (pickaxes only)

***

### Weapons

![image](https://github.com/user-attachments/assets/6a2c1185-7e8f-41d6-92b5-86fef0cf1bf2)<br>
**Bleeding** adds +5% bleeding chance to the item. 

![image](https://github.com/user-attachments/assets/2fdad2fa-36fd-4500-ab4a-8280f8b7fd08)<br>
**Penetrating** adds +5% armor penetration to the item. 

![image](https://github.com/user-attachments/assets/31447724-f744-4b58-9fd1-6a7f66ad8ad1)<br>
**Vulnerability** adds +10% immunity reduction to the item. Immunity reduction reduces the time an enemy is immune to damage after striking. 

![image](https://github.com/user-attachments/assets/26d22b3f-4674-4330-a18d-5adb6d854ff1)<br>
**Ejecting** adds +100% dismounting chance to the item. Dismounting chance forces any mounted enemies (like riding horses or spiders) to dismount. 

![image](https://github.com/user-attachments/assets/a50eb4be-3293-4f82-88ec-7d21009866f9)<br>
**Poaching** adds +20% mob drops to the item. 

![image](https://github.com/user-attachments/assets/5ea047bf-72d4-49ff-8409-21139a84ae7a)<br>
**Sharper** adds +5% damage dealt to the item. 

![image](https://github.com/user-attachments/assets/96233a45-e4b4-4b91-85d0-488d4a5781b0)<br>
**Critical** adds +5% critical strike chance to the item. 

![image](https://github.com/user-attachments/assets/efbb49a1-d8f7-4775-8d70-f19a56e0cf0e)<br>
**Vampiric** adds +3% life steal to the item. Life steal converts damage dealt to personal healing. 

![image](https://github.com/user-attachments/assets/a51cfc68-e9e1-4555-8b4b-03a2f34ec694)<br>
**Disarming** adds +1 second of shield disarming to the item. 

![image](https://github.com/user-attachments/assets/13a1d043-e9d6-4f81-ba2e-81fcb3fe6b3c)<br>
**Concussive** adds +5% stun chance to the item. It's worth noting that any enemy stunned will for a couple of seconds be immune to consecutive stuns. 

![image](https://github.com/user-attachments/assets/7a0b7e96-74a7-45be-92c7-4bfd1530c831)<br>
**Elongated** adds +0.25 blocks of attack reach to the item. (melee weapons only)

![image](https://github.com/user-attachments/assets/7192cbd5-cf15-4fad-bc11-9746384db07c)<br>
**Utilized** adds -10% ammo consumption to the item. (bows and crossbows only)

***

### Armor

![image](https://github.com/user-attachments/assets/ab1586ef-ea28-41f8-a2b1-238282544a30)<br>
**Immunized** adds +1 immunity to the item. Immunity refers to the amount of game ticks you are immune to damage for after taking damage. Since 20 ticks = 1 second, each 1 immunity grants you 0.05s of extra immunity. (armors)

![image](https://github.com/user-attachments/assets/e6ff5d18-bd85-478d-afad-fb1bbe1b7d69)<br>
**Rejuvenating** adds +5% healing to the item. (armors)

![image](https://github.com/user-attachments/assets/97f3587a-a679-4d57-9bd1-3e2ddb9d77f0)<br>
**Ambition** adds +5% cooldown reduction to the item. Cooldowns reduction affects abilities like Parry, Rage, Drilling, Tree Capitator, etc. (armors)

![image](https://github.com/user-attachments/assets/ddcc4323-c16e-4287-a71a-8e52c8a1b036)<br>
**Dodging** adds +2% dodge chance to the item. Dodges nullify any attack damage taken. (armors)

![image](https://github.com/user-attachments/assets/ffce8d22-829a-4a78-9ad3-0c58a4e64cf4)<br>
**Apprentice** adds +5% skill EXP to the item, *but also increases damage taken by 10%*. (armors)

![image](https://github.com/user-attachments/assets/130fc367-b0d5-4c29-9513-30d3904f23aa)<br>
**Sapping** adds +5% enchanting orb gain to the item, *but also increases damage taken by 5%*. (armors)

![image](https://github.com/user-attachments/assets/dac9e67c-5715-42ca-b4b0-a31a91b6c096)<br>
**Stability** adds +10% knockback resistance to the item. (armors)

![image](https://github.com/user-attachments/assets/6922fb8a-a3fb-49a2-83c2-84e70db4eefe)<br>
**Salvation** adds +10% bleeding resistance to the item. (armors)

![image](https://github.com/user-attachments/assets/1b716ada-27e9-42c0-bdfe-963bdd466a03)<br>
**Awareness** adds +10% crit damage resistance to the item, causing critical hits to deal reduced damage to you. (armors)

![image](https://github.com/user-attachments/assets/6ce962db-6c7b-4afd-a8f0-803878361f25)<br>
**Temperance** adds +10% stun resistance to the item, reducing the durations of stuns. (armors)

![image](https://github.com/user-attachments/assets/eca0038f-fe4c-41f5-8e3f-a01064bc5649)<br>
**Stealthiness** adds +10% stealth speed to the item. (leggings only)

![image](https://github.com/user-attachments/assets/31c02428-5801-48f9-9e46-4d11ff85f3a8)<br>
**Athleticism** adds +10% sprint speed to the item. (leggings only)

![image](https://github.com/user-attachments/assets/8ee195c3-b59e-4efc-9acc-d6acb8f00a51)<br>
**Multi-jumping** adds +1 mid-air jump to the item. Can be applied up to 3 times. (boots only)

![image](https://github.com/user-attachments/assets/a00246ad-0035-4ebd-b5ce-b79b6ded9ac7)<br>
**Leaping** adds +50% jump height to the item. (boots only)

![image](https://github.com/user-attachments/assets/c7308e09-e47e-49d7-a343-b7143898a6fe)<br>
**Inferno** adds +20% fire damage to the item. (chestplates only)

![image](https://github.com/user-attachments/assets/fa7cda09-aee2-4b00-a3c1-2c4777d0c8bd)<br>
**Arcanism** adds +10% magic damage to the item. (chestplates only)

![image](https://github.com/user-attachments/assets/d17feb98-1757-4922-b11c-b95086692649)<br>
**Toxicity** adds +20% poison damage to the item. (chestplates only)

![image](https://github.com/user-attachments/assets/0e1b6f80-b5d2-4277-8bcc-a60c453c971b)<br>
**Divinity** adds +20% radiant damage to the item. (chestplates only)

![image](https://github.com/user-attachments/assets/98f57ab0-a8a1-4ffc-abbe-b231f474d3d9)<br>
**Deadly** adds +20% necrotic damage to the item. (chestplates only)

![image](https://github.com/user-attachments/assets/2e87a4a7-52f7-4232-a903-c139c39f4575)<br>
**Fury** adds +5% damage to the item. (chestplates only)

![image](https://github.com/user-attachments/assets/6c7e50ec-bccb-4984-b6d5-184fc683a99c)<br>
**Blacksmith** adds +10 smithing skill to the item. (helmets only)

![image](https://github.com/user-attachments/assets/a8d82e7e-f88e-4f24-b1bc-e6f81681a6bb)<br>
**Enchanter** adds +10 enchanting skill to the item. (helmets only)

![image](https://github.com/user-attachments/assets/ecf80636-1cfc-489c-91db-626595dc6b05)<br>
**Alchemist** adds +10 alchemy skill to the item. (helmets only)

</details>
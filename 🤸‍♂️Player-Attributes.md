Players get a "profile" assigned for each enabled skill, which intends to store properties required for that skill. <br>
These can be seen as player attributes.

It may not be very necessary for you to know this, but there are *two* types of profiles as well: `persistent` and `skill profiles`. 
`persistent` profiles are the ones actually saved to storage, they'll most commonly just be saving things like experience gained and perks unlocked, but they may also be used to permanently give a player stats that will not necessarily need to be removed when that skill is reset. <br>
`skill profiles` are more or less temporary profiles. They're forgotten when the server stops, and they're recalculated when the server has started and the player has joined. <br>

This difference may not immediately mean a whole lot to you, but it essentially means you can do the following: <br>
- You can change the stats given by skills in their progression files without having to reset the player, since these stats are recalculated for them the next time they join.
- You can reward players with permanent stats independent from their skill progression, these will not go away unless you reset their permanent stats specifically.

## Profiles
<details>
<summary>Power</summary>

| Property | Description |
| --- | --- |
| `spendableSkillPoints` | The amount of skill points the player has gotten to spend |
| `spentSkillPoints` | The amount of skill points the player has spent, the amount the player actually has available will be `spendableSkillPoints - spentSkillPoints` |
| `spendablePrestigePoints` | The amount of prestige points the player has gotten to spend |
| `spentPrestigePoints` | Same deal with skill points, but for prestige points |
| `redeemableLevelTokens` | The amount of "wild card" level tokens the player can redeem to get levels in any skill |
| `redeemableExperience` | The amount of "wild card" experience tokens the player can redeem to get experience in any level |
| `itemCounterLimit` | Arbitrary stat that can be used to apply conditions to items. View [Dynamic Item Modifiers](https://github.com/Athlaeos/ValhallaMMO/wiki/%E2%9A%92Dynamic-Item-Modifiers) (ctrl+f on "counter") |
|  |  |
| `allSkillEXPMultiplier` | Allows more or less skill EXP gain for all skills |
| `healthBonus` | Max health |
| `healthMultiplier` | Multiplier on max health |
| `movementSpeedBonus` | Multiplier on movement speed |
| `sneakMovementSpeedBonus` | Multiplier on movement speed while sneaking |
| `sprintMovementSpeedBonus` | Multiplier on movement speed while sprinting |
| `knockbackResistanceBonus` | Resistance to enemy attack knockback |
| `armorBonus` | Natural armor (always applied without having to wear armor) |
| `armorlessArmor` | Natural armor specifically when not wearing any armor | 
| `armorMultiplierBonus` | Multiplier on armor |
| `toughnessBonus` | Natural toughness (always applied without having to wear armor) |
| `attackReachBonus` | Attack reach |
| `

</details>
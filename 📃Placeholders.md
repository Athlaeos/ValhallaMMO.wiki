ValhallaMMO features a lot of placeholders. Many of them are generated automatically, but since there's too many to list I'll instead note the rules in which they are generated.

## Profile Stats
Each stat in each profile is converted to a placeholder with the following format:<br>
`%<profiletype>_<stat>%`<br>
Where \<profiletype\> is usually the `name of the profile + "profile"` with all underscores removed, such as `smithingprofile` or `lightweaponsprofile`.<br>
\<stat\> is going to be one of the stats the profile possesses, in lowercase, listed [here](https://github.com/Athlaeos/ValhallaMMO/wiki/%F0%9F%A4%B8%E2%80%8D%E2%99%82%EF%B8%8FPlayer-Attributes). <br>
Alternatively, you can use `/<skill>` ingame (such as /smithing) to view a complete list of these same stats you can use
 
Each profile also has `%<profiletype>_next_level%` and `%<profiletype>_next_level_exp%`. 

## Total Stats
The `%stat_source_<stat>%` placeholder can be used to grab the *total* value of any stat. Stats are in lowercase but do *not* have their underscores removed. Usable stats are listed in [System Stats](https://github.com/Athlaeos/ValhallaMMO/wiki/%F0%9F%92%BBSystem-Stats)

## Rigid Placeholders
Predefined hardcoded placeholders.

- `%skillpoints%` Shows how many usable skill points the player has
- `%prestigepoints%` Shows how many usable prestige points the player has
- `%difficulty_regional%` Shows the calculated area difficulty, the level mobs will be when they spawn near you. Rounded to 1 decimal
- `%difficulty_regional_rounded%` Shows the calculated area difficulty, but rounded to a whole number
- `%party_name%` Shows your current party name
- `%party_description%` Shows your current party description
- `%party_current_exp%` Shows the amount of exp the party has towards the next level
- `%party_exp_next_level%` Shows the exp required to reach the next level
- `%party_exp_sharing_enabled%` Yes if exp sharing is enabled
- `%party_item_sharing_enabled%` Yes if item sharing is enabled
- `%party_leader%` The name of the party leader within the player's party
- `%party_level_numeric%` The level of the party (in arabic numerals)
- `%party_level_name%` The level of the party (its name)
- `%party_level_roman%` The level of the party (in roman numerals)
- `%party_member_capacity%` The max amount of players the party can have
- `%party_member_count%` The current amount of players the party has
- `%party_members%` The names of everyone in the party, separated by commas
- `%party_members_nearby%` The names of every party member within the "stronger together" buff radius
- `%party_members_online%` The names of every party member currently online
- `%party_open%` Yes if the party is open to the public
- `%party_rank%` The name of the rank of the player within their party
- `%recipe_unlocked_<recipe>%` Returns true if the given recipe is craftable by the player, or false otherwise
- `%perk_unlocked_<perk>%` Returns true if the given perk is unlocked by the player, or false otherwise

### Premium only
- `%custom_effect_#%` Where # represents a number from 1 to 10. Displays one of up to 10 custom potion effects currently active on the player.

## Leaderboard Placeholders
- `%leaderboard_<leaderboard>_<place>%` Shows the player entry in the given leaderboard, on the given place. For example `%leaderboard_smithing_3%` shows #3 in smithing. 
- `%leaderboard_<leaderboard>_placement%` Shows the observer's leaderboard entry in the given leaderboard. 

## PlaceholderAPI
Any of these placeholders can be converted to PlaceholderAPI format by using `%valhallammo_<placeholder>%`.<br>
Example: `%valhallammo_leaderboard_lightweapons_1%`





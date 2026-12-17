# Changelog

## Version 1.1.2

Valheim 1.0.32 compatability.

### Toggles

- <b>`Drop Materials`</b> - Updated method parameters.

## Version 1.1.1

Valheim 1.0.21 compatability.

### Presets

- <b>`Randomizer`</b> - Now defaults to showing player statistics.

### Toggles

- <b>`Boss Reveals`</b> - Updated ordering and names of revealed locations. Bosses end up on top and every name matches the in-game description. 
- <b>`No Build Stations`</b> - Reworked timing on global key additions to resolve cases where some keys wouldn't apply on spawn.
- <b>`Show Deaths`</b> - Compatability with 1.0.21, changes to the "GetStat" method.

### Secret Settings

- <b>`unlockPieces`</b> - Reworked timing on global key additions to resolve cases where some keys wouldn't apply on spawn.
- <b>`unlockRecipes`</b> - Reworked timing on global key additions to resolve cases where some keys wouldn't apply on spawn.

## Version 1.1.0

Valheim 1.0 update! 

### Presets

- <b>`Randomizer`</b> - New Preset, replacing <b>`Blazing`</b>. Recommended settings for playing Speedchoice Randomizer.

### Sliders

- <b>`Trophy Odds`</b> - Rewrite to support enemies added in Valheim 1.0. 

### Toggles

- <b>`Boss Reveals`</b> - Defeating Bonemass will now reveal the Forge of Potential. Defeating Fader will now reveal the Aesir Passage.
- <b>`Boss Skills`</b> - New level benchmarks, accounting for an additional forsaken.
- <b>`Lootless Bosses`</b> - Now includes the new forsaken. Updates trader inventory to correctly account for new boss keys and only boss keys.
- <b>`Cheat Death`</b> - Rewritten as the "save logout code" changed in 1.0. Same functionality: If one logs out shortly after dying, they'll log in where they died rather than their spawn point.
- <b>`Drop Materials`</b> - Materials removed from player's inventory updated to include 1.0 items as needed. 

### Secret Settings

- <b>`trophyOverride`</b> - Rewrite to support enemies added in Valheim 1.0. 

## Version 1.0.2

Fix issues with <b>`Instant Upgrades`</b>.

### Toggles

- <b>`Instant Upgrades`</b> - Resolves issues where Pickaxes could only upgrade to level 3. 

## Version 1.0.1

Fix issues with <b>`Instant Upgrades`</b>.

### Toggles

- <b>`Instant Upgrades`</b> - Resolves issues where items that could upgrade, but had a max level of two or three, were upgraded to level 4. 

## Version 1.0.0

Initial Release!

### Presets

- <b>`Speedchoice`</b> - Recommended Speedchoice settings. Faster gameplay, no grinding required, and Boss Reveals make the whole game completable in one sitting.
- <b>`Trailblazer`</b> - OatHorse's Trailblazer settings, without the trophy hunt aspect.
- <b>`Blazing`</b> - Accelerated version of a Reverse Boss playthrough. Defeat the bosses in order, and get rewarded in Skill Levels. However, the bosses have no drops. Thus no Forsaken Powers, or Moder's Tears for late game crafting.

### Sliders

- <b>`Boat Speed`</b> - Changes the speed at which ships sail.
- <b>`Time to Rest`</b> - Adjusts how long it takes to become rested.
- <b>`Trophy Odds`</b> - Adds an extra reroll for trophy drops to all enemies.

### Toggles

- <b>`Boss Reveals`</b> - Upon defeating a Forsaken, the next Forsaken's locations are revealed.
- <b>`Boss Skills`</b> - Upon defeating a Forsaken, all skills will be leveled up.
- <b>`Lootless Bosses`</b> - Forsaken do not drop items, including both their Trophies, and their "progressive" materials.
- <b>`Cheat Death`</b> - If one logs out shortly after dying, they'll log in where they died rather than their spawn point.
- <b>`Drop Materials`</b> - Materials, items used for crafting exclusively, are immediately removed from the inventory.
- <b>`Harmless Pieces`</b> - Player built structures, such as campfires or spikes, do no damage to creatures.
- <b>`Fast Crops`</b> - Crops grow quickly.
- <b>`Fast Fermenters`</b> - Fermenters brew quickly.
- <b>`Increased Exp`</b> - Increases Skill experience gains by 500%.
- <b>`Instant Upgrades`</b> - Instantly upgrades any upgradeable tool or armor.
- <b>`Structure Loot`</b> - Naturally occurring structures, such as houses, will drop into materials when deconstructed with a hammer in "No Build Cost".
- <b>`Where's my Portal?`</b> - Adds a portal pin to the map upon placing a portal.
- <b>`No Build Stations`</b> - Player built pieces can be constructed without the required nearby crafting stations. For instance a Portal can be built without a nearby Workbench.
- <b>`No Craft Cost`</b> - Items can be crafted without consuming or requiring the materials to do so.
- <b>`No Craft Levels`</b> - Items can be crafted without the prerequisite Crafting Station Level to do so.
- <b>`Show Deaths`</b> - Adds an UI element showing the number of Deaths.
- <b>`Show Logouts`</b> - Adds an UI element showing the number of Logouts.
- <b>`Show Timer`</b> - Adds an UI element showing how long there has been activity in the world. Starts on first input, and pauses when the game pauses.

### Secret Settings

These settings are not included in the UI. One can utilize them by changing the generated world\_speedchoice.json file. These are not recommended, but might be useful if looking for something specific like "Valheim without the ability to run or jump".

- <b>`alwaysRocky`</b> - Replaces every Stone with Stonerock, aka Rocky.
- <b>`runSpeed`</b> - Multiplies the player's run speed.
- <b>`jumpForce`</b> - Multiplies the player's jump force. Note due to how physics works, two times jump force is four times jump height. Specifically, Height = JumpForce^2 / 2g.
- <b>`sailForce`</b> - Multiplies the speed at which boats sail, stacks multiplicity with <b>`Boat Speed`</b>.
- <b>`restOverride`</b> - Overrides <b>`Time to Rest`</b>, causing the player to become rested after the given number of seconds.
- <b>`trophyOverride`</b> - Overrides <b>`Trophy Odds`</b>, adding an extra reroll for trophy drops equal to the given percent.
- <b>`unlockPieces`</b> - All build Pieces are immediately unlocked without acquiring the Materials.
- <b>`unlockRecipes`</b> - All crafting Recipes are immediately unlocked without acquiring the materials or Crafting Station levels.

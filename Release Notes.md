# 2.0.1
* Some Assembly Required's Institute Power Armor patch is no longer supported, as it causes crashes in conjunction with this mod, so the patch within Power Armor to the People now only modifies durability and armor rating to match the replacer mod
* The installer will now show whether the ESL or ESP version of T-65 and Classic Advanced Power Armor has been auto-detected, and the choice can be manually changed

# 2.0.0
**Important Note:** The plugins provided by Power Armor to the People changed with version 2.0.0. Major changes were made that resulted in many plugins being merged and renamed, so upon upgrading, you will see a message indicating that content is missing when you load your saved game. The installer will provide replacement versions of the only plugins that need to remain in your load order if you are upgrading. It is always a good idea to back up your save before upgrading, but I have meticulously gone through the plugins and tested for dozens of hours on an upgraded saved game to ensure that this does not cause problems. For more information, see the [Backwards Compatibility page](Backwards%20Compatibility).

## No More Hard Requirements
* Power Armor to the People no longer has any dependencies - it works with just the base game, providing power armored enemies and legendary power armor
* Far Harbor is now an optional patch to add its legendary effects instead of a requirement to use the legendary power armor feature
* The installer no longer has options for installing the various features of Power Armor to the People (Power Armored Enemies, Legendary Power Armor, Redistribute Power Armor) since there are no longer separate dependencies for the features - they are instead controlled through the in-game configuration

## New Power Armor Sets
* Horse Power Armor is now available as a rare possibility for raider mixed sets of power armor
* X02 Raider Power Armor is now supported, which replaces the Creation Club X-02 with a raider variant, through a configuration in the Mod Configuration Menu that provides the set to Raiders instead of the Gunners
* Captain Cosmos power armor (and the cosmic cannon) now have a chance to be legendary when purchased from a redemption machine, and there is a unique enemy wearing Captain Cosmos power armor in the TV studio
* Vault-Tec Power Armor is now available to a few Vault 81 guards, some Gunners in and around vaults, and occasionally for sale at Vault 81 (including a chance to have legendary effects)

## New Features
* Power armored enemies now have a configurable chance of having a legendary effect on one of the power armor pieces they are wearing - requires [F4SE](https://www.nexusmods.com/fallout4/mods/42147)
* Abandoned power armor has been reworked
   * T-51C power armor has been moved inside the National Guard Training Yard Armory and has a chance to be a full set
   * X-02 has been completely removed from the Red Rocket in the Glowing Sea
   * T-65 has been completely removed from the lake near The Castle
   * The bunker in the Glowing Sea added by the Hellfire X-03 mod now has a leveled Enclave set, providing either X-02, X-03, or Classic Advanced Power Armor depending on the player level and what mods are installed
   * The abandoned sets of Midwest Power Armor have been completely removed, along with the fetch quests that pointed to them
   * The abandoned pieces of Vault-Tec power armor have been removed and replaced with two specially placed pieces
   * One of the Captain Cosmos power armor sets has been completely removed
   * The original full sets can be restored permanently using a button in the Mod Configuration Menu
* Unique enemies have been added to the world for each of the unique variants of supported power armor sets (Chosen One Classic Advanced Power Armor, Commonwealth Knight Midwest Power Armor, and one of the Captain Cosmos sets), once the player is high enough level
* Most power armor sets are now rarely available for sale from the Atom Cats and Proctor Teagan at the Brotherhood of Steel
* Vault-Tec Power Armor and Institute Power Armor with legendary effects can rarely be found for sale
* Some of the Gunner power armor sets from the base game now use the wider variety available through Power Armor to the People

## More Power Armor Variety
* Rusty X-01, X-03, and T-65 are now a rare possibility for raider mixed sets of power armor
* Gunner T-45, T-51, T-60, and X-01 now have a Gunner paint job
* An optional patch adds all of the paint jobs from Gunners vs Minutemen (Creation Club) to Gunner T-45, T-51, T-60, and X-01 based on the lining level of the power armor
* An optional patch adds the Gunner paint jobs from Gunner Outfit Pack - Standalone to Gunner T-45, T-51, T-60, and X-01
* Gunner X-02 and X-03 are now painted with a modified version of the U.S. Army paint job if using the All Factions Paintjob patches
* Raider Excavator sets now have more variety: a Day of the Dead set with or without the raider enhancement, a red Raider set, and a black Raider set
* Excavator raider sets with mixed rusty pieces are now a common set for raiders

## New Patches
* A patch has been added for Gunner Outfit Pack Leveled List Integration to allow the new enemy types from both mods to show up

## Bug Fixes
* Fixed an issue where X-02 Tesla left arms were just called, "Tesla," if using the Some Assembly Required patch
* Removed the full set of Chosen One power armor from Libertalia that was available right from the start of the game
* Classic Advanced Power Armor is no longer for sale right from level 1
* Removed some power armor pieces from the Excavator raider mixed set to prevent clipping
* Use static naming rules for the R88 patch instead of injecting them since it's a brand new ruleset

## Balance Tweaks
* Raider Excavator armor sets can now have higher lining levels
* All of the levels at which power armor sets become available in the world and on enemies have been modified to better fit the progression of a new game and the encounter zone default levels
   * In general, the next set of power armor is available every 7 levels instead of every 10, and legendary power armor is available once each set can show up in the world instead of 10+ levels later
* Legendary power armor drops now work through a sliding set of tiers instead of either being the highest leveled piece or anything else
   * For example, at level 21, you have a high chance of getting power armor that is available at level 21 and a low chance of getting power armor that is available at level 14
* Power levels for each power armor set are now balanced including total defense, not just physical defense, resulting in some power armor sets moving to a different tier (e.g. X-03 is now in the same tier as X-01 instead of being top tier)
* BoS Star Paladins now have a higher lining level for their Ultracite power armor so they are the highest armored enemies in the game
* More synths are now able to wear Institute Power Armor

## Cosmetic Changes
* Power armored raiders are now called Raider Juggernauts, since Dreadnought was already taken by Raider Overhaul
* The Brotherhood of Steel is able to use X-02 right from level 1, giving the appearance that they brought some of the suits from D.C. after their fight with the Enclave
* Raider Excavator sets now use the black paint instead of the coal dust paint
* Removed full rusted sets from Raider power armor sets

## Decreased Number of Plugins
* The number of plugins that get installed has been drastically reduced by merging plugins and providing in-game configuration instead
* The Legendary Power Armor feature is now on by default, with sliders to control the chance of getting legendary power armor in the Mod Configuration Menu
* The Redistribute Power Armor feature is now on by default, with a button to permanently disable it in the Mod Configuration Menu
* The power armored enemies feature is no longer optional
* Power armor sets that may only be desirable if certain mods are present (e.g. rusty T-51 for raiders only if Consistent Power Armor Overhaul) are now available in the Mod Configuration Menu
   * Whether some of these settings should be applied is auto-detected by default, but the settings can be manually configured if desired 

## Behind-the-Scenes
* A new script injection framework has been added to allow for updates to how power armor is distributed internally, both for updates and through configuration
* An upgrade manager has been added to help with script refreshes in future versions

## Known Issues
* The installer cannot auto-detect some Creation Club content
* Normal enemies can occasionally have the names of power armored enemies without actually wearing power armor

# 1.2.0
## New Power Armor Sets
* Added support for Creation Club X-02 Power Armor (thanks to ImmortalAbsol)
* Added support for Creation Club Hellfire Power Armor (thanks to ImmortalAbsol)

## New Features

### More Power Armor for the Brotherhood of Steel
* Added painted T-65 to the Brotherhood of Steel
* Added patches for X-02 Power Armor - All Factions Paintjob that gives painted X-02 to the Brotherhood of Steel
* Added patches for X-03 Power Armor - All Factions Paintjob that gives painted X-03 to the Brotherhood of Steel
* Added an optional patch to add painted X-01 to the Brotherhood of Steel (requires Brotherhood Power Armor Overhaul or AWKCR)

### Mod Configuration Menu Support
* Added configuration values to change how frequently the Brotherhood of Steel will get the new power armor sets added by this mod, provided you are high enough level to see them
* Added a configuration value to change how frequently legendary power armor drops instead of legendary armor

## Balance Tweaks
* Adjusted default legendary drop rate to the following: 50% chance of a weapon, 40% chance of armor, 10% chance of power armor

# 1.1.0
## New Power Armor Sets
* Added support for Classic Advanced Power Armor (both ESP and ESL versions)
* Added support for ESP version of T-65
* Added support for Raider Power Armor Chop-Shop

# 1.0.0
* Initial release
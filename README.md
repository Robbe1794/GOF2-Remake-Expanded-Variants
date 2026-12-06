<h1 align="center">Expanded Equipment & Ship Variants</h1><p align="center">
  An expansion mod for Galaxy on Fire 2 Unity Remake
</p><p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>---

Overview

Expanded Equipment & Ship Variants introduces an expanded equipment and ship variant system to Galaxy on Fire 2 Unity Remake, adding greater variety to equipment selection, character progression, trading, and exploration while preserving the identity of the original game.

The mod covers all 151 equipment types and 59 player ships available in version 2026.12.02, including content introduced by the Unity Remake.

Each piece of equipment and ship features seven production tiers and a special Engineering Sample (ES) variant with randomized performance attributes.

Features

- Seven production tiers: From affordable Basic models to high-performance Ultra variants.
- Engineering Samples: Special variants with independently randomized performance attributes.
- Tier-based pricing: Different performance levels come with corresponding acquisition costs.
- Seamless shop integration: Variants are distributed through the existing shop inventory system.
- Blueprint crafting: Manufacture different equipment variants using existing blueprints.
- Multilingual support: Equipment descriptions follow the currently selected game language.
- Existing save compatibility: Experience the expanded variant system without starting a new game.

Variant System

Variant| Performance Multiplier| Price Multiplier| Fixed Surcharge| Spawn Chance
Basic| 80%| 75%| 0| 20%
Lite| 90%| 85%| 0| 15%
Standard| 100%| 100%| 0| 47%
ES| 88%–112%| 125%| +40| 3%
Plus| 105%| 135%| +15| 8%
Pro| 110%| 180%| +45| 4%
Max| 115%| 240%| +90| 2%
Ultra| 120%| 320%| +150| 1%

Variants are identified by a suffix appended to their original names. For example:

- "Nirai Impulse EX 1 - Basic"
- "Nirai Impulse EX 1 - ES"
- "Nirai Impulse EX 1 - Pro"
- "Nirai Impulse EX 1 - Ultra"

Items and ships without a variant suffix are Standard models, retaining their original performance and pricing.

Production Tiers

Variant| Description
Basic| An entry-level model offering reduced performance at a lower price.
Lite| A budget-friendly alternative with a smaller performance trade-off.
Standard| The original model with unchanged performance and pricing.
Plus| An enhanced model offering a modest performance improvement.
Pro| An advanced model designed for more demanding loadouts.
Max| A high-performance model for players seeking superior specifications.
Ultra| The flagship model, offering the highest performance, price, and rarity among production variants.

Engineering Samples (ES)

Engineering Samples are special variants outside the regular production hierarchy.

Each equipment type and ship has a pool of 25 ES attribute combinations. Applicable performance attributes are independently assigned integer percentage multipliers ranging from 88% to 112%, with a theoretical expected value of 100%.

Two Engineering Samples of the same model may have significantly different characteristics. One weapon may offer higher damage at the expense of firing speed, while another may compensate for lower damage with a faster rate of fire.

Parameter| Value
Individual attribute range| 88%–112%
Theoretical mean multiplier| 100%
Attribute combinations per model| 25
Price multiplier| 125%
Fixed surcharge| 40 credits
Spawn chance| 3%
Attribute persistence| Preserved in save files

Engineering Samples provide an alternative to conventional equipment upgrades, rewarding exploration and allowing players to discover unusual attribute combinations suited to their preferred playstyles.

Performance Scaling

Performance multipliers are applied according to the function of each attribute.

Equipment

Attribute| Scaling Method
Damage per shot| Multiplied by performance multiplier
EMP strength| Multiplied by performance multiplier
Projectile velocity| Multiplied by performance multiplier
Explosion radius| Multiplied by performance multiplier
Ionization efficiency| Multiplied by performance multiplier
Shield capacity| Multiplied by performance multiplier
Mining yield| Multiplied by performance multiplier
Effect duration| Multiplied by performance multiplier
Firing interval| Divided by performance multiplier
Recharge and charging time| Divided by performance multiplier
Cooldown duration| Divided by performance multiplier
Target lock-on time| Divided by performance multiplier
Khador Drive charging time| Divided by performance multiplier
Repair interval| Divided by performance multiplier
Applicable resource consumption| Divided by performance multiplier
Positive weapon modifier effects| Multiplied by performance multiplier
Negative weapon modifier effects| Penalty magnitude divided by performance multiplier

Individual attribute improvements can compound. For weapons affected by both damage and firing interval scaling, the resulting theoretical DPS increases quadratically with the performance multiplier.

For example, consider a weapon with an original firing interval of 400 ms:

Variant| Damage per Shot| Firing Interval| Theoretical DPS
Basic| 80%| 500 ms| 64%
Lite| 90%| 444 ms| 81%
Standard| 100%| 400 ms| 100%
Plus| 105%| 381 ms| 110.25%
Pro| 110%| 364 ms| 121%
Max| 115%| 348 ms| 132.25%
Ultra| 120%| 333 ms| 144%

Ships

Ship variants scale the following applicable attributes:

- Hull durability
- Cargo capacity
- Handling
- Built-in equipment performance

All variants retain the appearance, equipment slot configuration, and toggle-based abilities of their original ship models.

Integer attributes are rounded as required by the game, and probability-based attributes respect the original game limits.

Shops and Economy

Inventory Distribution

The mod preserves the original shop inventory generation system.

Once the game determines which equipment types and quantities are available, a variant is independently selected for each individual item. Ship dealers similarly select a variant for each ship already chosen for their inventory.

As a result, a station may offer several variants of the same equipment type at the same time.

The spawn chances listed in the variant table represent conditional probabilities after an item or ship has been selected for the shop inventory. Original inventory quantities and equipment selection rules remain unchanged.

Tutorial and essential story-related supplies follow the original game progression.

Pricing

The final price of each variant is calculated using the local Standard price, its price multiplier, and its fixed surcharge.

Final Price = Round(Local Standard Price × Price Multiplier) + Fixed Surcharge

For an item with a local Standard price of 1,000 credits:

Variant| Final Price (Credits)
Basic| 750
Lite| 850
Standard| 1,000
ES| 1,290
Plus| 1,365
Pro| 1,845
Max| 2,490
Ultra| 3,350

The same pricing system applies to bulk trade offers in Space Lounges, with fixed surcharges applied to each individual unit.

Blueprint Crafting

After crafting the Standard version of an equipment item using its original blueprint, players can manufacture additional variants through the Blueprints menu.

Material requirements are scaled according to the corresponding price multiplier and rounded accordingly.

Each craftable ES equipment type has a dedicated recipe that produces its associated attribute combination.

NPC Loot

NPC loot follows the original game drop mechanics. Equipment obtained through regular NPC loot drops remains Standard.

Installation

In-Game Installation

1. Download the latest mod ZIP file from the Releases section.
2. Launch Galaxy on Fire 2 Unity Remake.
3. Navigate to Add-ons → Mods → Import Mod.
4. Select the downloaded ZIP file without extracting it.
5. Enable Equipment & Ship Variants and grant permission to run its scripts.
6. Start a new game or load an existing save.

Manual Installation

1. Open the mod menu in the game.
2. Select Open Mod Folder.
3. Place the downloaded ZIP file inside the mod folder.
4. Refresh the mod list and enable the mod.
5. Grant permission to run its scripts.

Existing Saves

The mod supports existing save files.

Previously generated shop inventories will contain new variants once they are refreshed through normal gameplay.

To refresh a particular station's inventory sooner, visit three other stations whose inventories are not currently cached before returning to the original station.

Updating

Import the latest mod ZIP file, confirm replacement of the existing version, and grant permission to run the updated scripts.

You can then continue playing with your existing save.

Compatibility

Category| Details
Game| Galaxy on Fire 2 Unity Remake
Supported Game Version| 2026.12.02
Equipment Coverage| 151 equipment types
Ship Coverage| 59 player ships
Existing Saves| Supported
Blueprint Crafting| Supported
Multilingual Equipment Descriptions| Supported
Mod Scripts| Required

Design Philosophy

Equipment & Ship Variants is designed to expand the original game's equipment progression while preserving its distinctive ships, weapons, and equipment.

Lower-tier variants provide more affordable alternatives, higher-tier variants introduce additional goals for late-game progression, and Engineering Samples add an element of discovery to exploration, trading, and equipment collection.

Rather than replacing the original equipment system, the mod builds upon it, giving players more freedom to choose equipment according to their budget, combat style, and individual preferences.

License

This project is released into the public domain under The Unlicense.

You are free to use, copy, modify, distribute, integrate, or commercialize the original content of this mod for any purpose, without attribution or prior permission.

Forks, derivative works, alternative balancing configurations, and integration into other projects are welcome.

See the "LICENSE" file for details.

Credits

Special thanks to JoppieToppie and all contributors to the Galaxy on Fire 2 Unity Remake project for bringing new life to this classic space adventure and providing an open modding environment for the community.

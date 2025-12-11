Data Extracted from `DA_RoomConfig_ShuttleBay`.

This file controls all Shuttle Bay variants.

## Base Properties

* MinRooms: 1
* MaxRooms: 1
* ApplicableHeroAttributes: `ESTVHeroAttribute::Engineering`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/SpecialRooms/ShuttleBay/LevelInstance_Room_Special_ShuttleBay_[Level/Upgrade]_0#`
* Depth: 7

## Variants

RequiredAbilityToBuild:
* `Tech.Engineering.Shuttlebay`
* `Tech.Engineering.Shuttlebay.Level2`
* `Tech.Engineering.Shuttlebay.Level3`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 16 | 3 |  |  | True | Duranium:12;Tritanium:4 | 10 | 15 | True | 2 | True | 4 | 6 |
| STVSingleRoomConfigClass_1 | 16 | 3 | Duranium:70;Tritanium:40;BioneuralGelPack:3 | Duranium:53;Tritanium:30;BioneuralGelPack:2 | True | Duranium:18;Tritanium:10 | 13 | 15 | True | 1 | True | 4 | 7 |
| STVSingleRoomConfigClass_2 | 16 | 3 | Duranium:100;Tritanium:60;BioneuralGelPack:5 | Duranium:75;Tritanium:45;BioneuralGelPack:4 | True | Duranium:25;Tritanium:15 | 16 | 20 | True | 1 | True | 5 | 8 |
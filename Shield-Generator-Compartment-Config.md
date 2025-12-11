Data Extracted from `DA_RoomConfig_ShieldGeneratorCompartment`.

This file controls all Shield Generator Compartment variants.

## Base Properties

* MaxRooms: 8
* ApplicableHeroAttributes: `ESTVHeroAttribute::Security`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/ShieldGenerator/LevelInstance_Room_Custom_ShieldGenerator_[Level/Upgrade]_0#`
* Depth: 3

## Variants

RequiredAbilityToBuild:

* `Tech.Combat.ShieldGenerator.ShieldGeneratorLevel3`
* `Tech.Combat.ShieldGenerator.ShieldGenerator`
* `Tech.Combat.ShieldGenerator.ShieldGeneratorLevel2`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 2 | 1 | Duranium:60;Tritanium:30;BioneuralGelPack:3 | Duranium:75;Tritanium:30;BioneuralGelPack:3 | True | Duranium:15;Tritanium:8 | 7 | 9 | True | 2 | True | 2 | 2 |
| STVSingleRoomConfigClass_1 | 2 | 1 | Duranium:40;Tritanium:10;BioneuralGelPack:1 | Duranium:20;Tritanium:5;BioneuralGelPack:1 | True | Duranium:13 | 5 | 6 | True | 1 | True | 2 | 2 |
| STVSingleRoomConfigClass_2 | 2 | 1 | Duranium:50;Tritanium:20;BioneuralGelPack:2 | Duranium:45;Tritanium:15;BioneuralGelPack:2 | True | Duranium:13;Tritanium:5 | 6 | 6 | True | 1 | True | 2 | 2 |


Data Extracted from `DA_RoomConfig_PhaserControlRoom`.

This file controls all Phaser Control Room variants.

## Base Properties
* MaxRooms: 4
* ApplicableHeroAttributes: `ESTVHeroAttribute::Security`
* "HeroImpactDescriptionFormat: `Increases the fire rate of the Phaser Array.`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties
* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_EnlistedQuartersEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/PhaserControlRoom/LevelInstance_Room_Custom_PhaserControlRoom[VARIANT]`
* Depth: 4

## Variants

RequiredAbilityToBuild:
* `Tech.Combat.PhaserArray.PhaserControlRoomLevel3`
* `Tech.Combat.PhaserArray.PhaserControlRoom`
* `Tech.Combat.PhaserArray.PhaserControlRoomLevel2`

| Name | Subsystem Tag | Max Energy Modifier | Hit Point Change | Max Hit Point Change | Damage Modifier |
|- | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Combat.Subsystem.Weapon | 2 | 50 | 50 | 0 |
| STVSingleRoomConfigClass_1 | Combat.Subsystem.Weapon | 2 | 30 | 30 | 0 |
| STVSingleRoomConfigClass_2 | Combat.Subsystem.Weapon | 2 | 40 | 40 | 2 |

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | 1 | Duranium:50;Tritanium:42;BioneuralGelPack:5 | Duranium:70;Tritanium:49;BioneuralGelPack:3 | True | Duranium:13;Tritanium:11 | 8 | 10 | True | 3 | True | 3 | 5 |
| STVSingleRoomConfigClass_1 | 4 | 1 | Duranium:50;Tritanium:25 | Duranium:25;Tritanium:13 | True | Duranium:15 | 6 | 7 | True | 2 | True | 2 | 3 |
| STVSingleRoomConfigClass_2 | 4 | 1 | Duranium:40;Tritanium:30 | Duranium:45;Tritanium:28 | True | Duranium:10;Tritanium:8 | 7 | 7 | True | 2 | True | 2 | 4 |
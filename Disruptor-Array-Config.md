Data Extracted from `DA_RoomConfig_DisruptorArrayControlRoom`.

This file controls all Disruptor Array Control Room variants.

## Base Properties

* MaxRooms: 4
* ApplicableHeroAttributes: `ESTVHeroAttribute::Security`
* HeroImpactDescription: `Increases the fire rate of the Disruptor.`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/DisruptorArray/LevelInstance_Room_Custom_DisruptorArrayControlRoom_Base_01`
* Depth: 3
* 

## Variants

RequiredAbilityToBuild:
* `Tech.Combat.DisruptorArray.DisruptorArrayControlRoom`
* `Tech.Combat.DisruptorArray.DisruptorArrayControlRoomLevel3`
* `Tech.Combat.DisruptorArray.DisruptorArrayControlRoomLevel2`

| Name | Subsystem Tag | Max Energy Modifier | Hit Point Change | Max Hit Point Change | Damage Modifier |
|- | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Combat.Subsystem.Weapon | 2 | 20 | 20 | 0 |
| STVSingleRoomConfigClass_1 | Combat.Subsystem.Weapon | 2 | 30 | 30 | 0 |
| STVSingleRoomConfigClass_2 | Combat.Subsystem.Weapon | 2 | 25 | 25 | 0 |


| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | 1 | Duranium:70;Tritanium:20 | Duranium:35;Tritanium:10 | True | Duranium:18 | 6 | 11 | True | 2 | True | 3 | 3 |
| STVSingleRoomConfigClass_1 | 4 | 1 | Duranium:60;Tritanium:50;BioNeuralGelPack:4 | Duranium:88;Tritanium:53;BioNeuralGelPack:3 | True | Duranium:15;Tritanium:13 | 8 | 16 | True | 3 | True | 4 | 5 |
| STVSingleRoomConfigClass_2 | 4 | 1 | Duranium:45;Tritanium:35;BioneuralGelPack:2 | Duranium:58;Tritanium:28;BioneuralGelPack:1 | True | Duranium:11;Tritanium:9 | 7 | 11 | True | 2 | True | 3 | 4 |

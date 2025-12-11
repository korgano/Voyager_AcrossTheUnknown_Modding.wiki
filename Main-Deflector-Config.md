Data Extracted from `DA_RoomConfig_MainDeflector`.

This file controls all Main Deflector room variants.

## Base Properties

* MinRooms: 1
* MaxRooms: 1
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* SubsystemTag: `Combat.Subsystem.ShieldGen`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/SpecialRooms/MainDeflector/LevelInstance_Room_Special_MainDeflector_Level_01`
* Depth: 4

## Variants

RequiredAbilityToBuild:
* `Tech.Science.NavigationalDeflector.Level1`
* `Tech.Science.NavigationalDeflector.Level2`
* `Tech.Science.NavigationalDeflector.Level3`

| Name | Hull Damage Absorption |
| - | - |
| STVSingleRoomConfigClass_0 | 5 |
| STVSingleRoomConfigClass_1 | 10 |
| STVSingleRoomConfigClass_2 | 15 |

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 6 | 4 |  |  | True | Duranium:10;Tritanium:5 | 12 | 4 | True | 2 | True | 4 | 4 |
| STVSingleRoomConfigClass_1 | 6 | 4 | Duranium:60;Tritanium:30;BioneuralGelPack:2 | Duranium:45;Tritanium:23;BioneuralGelPack:2 | True | Duranium:15;Tritanium:8 | 14 | 15 | True | 2 | True | 4 | 4 |
| STVSingleRoomConfigClass_2 | 6 | 4 | Duranium:80;Tritanium:45;BioneuralGelPack:5 | Duranium:60;Tritanium:34;BioneuralGelPack:4 | True | Duranium:20;Tritanium:11 | 16 | 20 | True | 2 | True | 5 | 4 |
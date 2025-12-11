Data Extracted from `DA_RoomConfig_ObservationLougne`.

This file controls all Observation Lounge room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/ObservatoryLounge/LevelInstance_Room_Custom_ObservatoryLounge_[VARIANT]`
* Depth: 4

## Variants

RequiredAbilityToBuild:
* `Tech.Crew.ObservatoryLounge.ObservatoryLoungeLevel2`
* `Tech.Crew.ObservatoryLounge.ObservatoryLoungeLevel1`

| Name | Change Value | Happiness Value |
| - | - | - |
| STVSingleRoomConfigClass_0 | -50 | 9 |
| STVSingleRoomConfigClass_1 | -40 | 6 |

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 |  | Duranium:40;Tritanium:20 | Duranium:35;Tritanium:15 | True | Duranium:10;Tritanium:5 | 3 | 9 | True | 2 | True | 2 | 1 |
| STVSingleRoomConfigClass_1 | 4 |  | Duranium:30;Tritanium:10 | Duranium:15;Tritanium:5 | True | Duranium:8;Tritanium:3 | 2 | 9 | True | 2 | True | 2 | 1 |
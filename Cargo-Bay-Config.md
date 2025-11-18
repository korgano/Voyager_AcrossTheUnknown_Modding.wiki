Data Extracted from `DA_RoomConfig_CargoBay`.

This file controls all Cargo Bay room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/CargoBay/LevelInstance_Room_Custom_CargoBay_Level_01`
* Depth: 3

## Variants

RequiredAbilityToBuild:
* `Tech.Engineering.Storage.Compartment`
* `Tech.Engineering.Storage.Compartment.Level2`

| Name | Cargo Capacity Increase |
| - | - |
| STVSingleRoomConfigClass_0 | Deuterium:500;Food:500;Duranium:50;Tritanium:50 |
| STVSingleRoomConfigClass_1 | Deuterium:750;Food:750;Duranium:75;Tritanium:75 |

| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:20 | Duranium:10 | True | Duranium:5 | 2 | 5 | True | 1 | True | 1 |
| STVSingleRoomConfigClass_1 | Duranium:20;Tritanium:15 | Duranium:20;Tritanium:8 | True | Duranium:5;Tritanium:4 | 3 | 5 | True | 1 | True | 2 |
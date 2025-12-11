Data Extracted from `DA_RoomConfig_LargeBatteryCompartment`.

This file controls all Large Battery Compartment room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/LargeBatteryCompartment/LevelInstance_Room_Custom_LargeBatteryCompartment_Level_01`
* Depth: 1

## Variants

RequiredAbilityToBuild:
* `Tech.Science.BatteryCompartment.LargeBatteryCompartmentLevel1`
* `Tech.Science.BatteryCompartment.LargeBatteryCompartmentLevel2`
* `Tech.Science.BatteryCompartment.LargeBatteryCompartmentLevel3`

| Name | Capacity |
| - | - | 
| STVSingleRoomConfigClass_0 | 300 |
| STVSingleRoomConfigClass_1 | 450 |

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | bOverrideInitialRepairCost | InitialRepairCost | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| SingleRoomConfigClass_0 | 4 | 1 | Tritanium:60;Deuterium:400 | Tritanium:30;Deuterium:200 | True | Tritanium:15;Deuterium:100 |  |  | 4 | 20 | True | 5 | True | 5 | 2 |
| SingleRoomConfigClass_1 | 4 | 1 | Tritanium:100;Deuterium:600;BioneuralGelPack:4 | Tritanium:80;Deuterium:500;BioneuralGelPack:2 | True | Tritanium:25;Deuterium:150 |  |  | 4 | 20 | True | 5 | True | 5 | 2 |
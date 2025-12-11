Data Extracted from `DA_RoomConfig_LargeCargoBay`.

This file controls all Large Cargo Bay room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_CargoBayEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/CargoBay/LevelInstance_Room_Custom_LargeCargoBay_Upgrade_01`
* Depth: 3


## Variants

Modifiers:
| Name | Resource Capacity Increase |
| - | - |
| STVSingleRoomConfigClass_0 | Deuterium:3000;Food:3000;Duranium:300;Tritanium:300 |
| STVSingleRoomConfigClass_1 | Deuterium:4500;Food:4500;Duranium:450;Tritanium:450 |

RequiredAbilityToBuild:
* `Tech.Engineering.Storage.CargoBay`
* `Tech.Engineering.Storage.CargoBay.Level2`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | bOverrideInitialRepairCost | InitialRepairCost | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 6 | 2 | Duranium:70;Tritanium:35 | Duranium:35;Tritanium:18 | True | Duranium:18;Tritanium:9 |  |  | 8 | 20 | True | 5 | True | 5 | 4 |
| STVSingleRoomConfigClass_1 | 6 | 2 | Duranium:100;Tritanium:100;BioneuralGelPack:5 | Duranium:85;Tritanium:68;BioneuralGelPack:3 | True | Duranium:25;Tritanium:25 |  |  | 12 | 20 | True | 5 | True | 5 | 6 |
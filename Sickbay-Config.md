Data Extracted from `DA_RoomConfig_Sickbay`.

This file controls all Sickbay variants.

## Base Properties

* MinRooms: 1
* MaxRooms: 99
* ApplicableHeroAttributes: `ESTVHeroAttribute::Medicine`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_SickbayEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/ScienceLaboratory/LevelInstance_Room_Custom_ScienceLab_[Level/Upgrade]_0#`
* Depth: 3

## Variants

RequiredAbilityToBuild:
* `Tech.Crew.SickBay.SickBayLevel2`
* `Tech.Crew.SickBay.SickBayLevel1`
* `Tech.Crew.SickBay.SickBayLevel3`

| Name | Treatment Effectiveness Rate | Max Occupants |
| - | - | - |
| STVSingleRoomConfigClass_0 | 1.1 | 10 |
| STVSingleRoomConfigClass_0 | 1.0 | 5 |
| STVSingleRoomConfigClass_0 | 1.2 | 15 |

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | 1 | Duranium:50;Tritanium:40;Deuterium:400 | Duranium:45;Tritanium:30;Deuterium:300 | True | Duranium:13;Tritanium:10 | 11 | 10 | True | 3 | True | 3 | 4 |
| STVSingleRoomConfigClass_1 | 4 | 1 | Duranium:40;Tritanium:20;Deuterium:200 | Duranium:20;Tritanium:10;Deuterium:100 | True | Duranium:15 | 7 | 10 | True | 3 | True | 3 | 3 |
| STVSingleRoomConfigClass_2 | 4 | 1 | Duranium:60;Tritanium:60;Deuterium:600 | Duranium:75;Tritanium:60;Deuterium:600 | True | Duranium:15;Tritanium:15 | 15 | 15 | True | 4 | True | 4 | 5 |

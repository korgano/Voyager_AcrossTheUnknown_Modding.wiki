Data Extracted from `DA_RoomConfig_CrewQuarters`.

This file controls Crew Quarters room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_LifeSupportEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/CrewQuarters/LevelInstance_Room_Custom_CrewQuarters_Level_02_Upgrade_01`

## Variants

RequiredAbilityToBuild:
* `Tech.Crew.Quarters.CrewQuartersLevel2`
* `Tech.Crew.Quarters.CrewQuartersLevel1`

| Name | Crew Capacity | Excluded Personnel | Happiness |
| - | - | - | - |
| STVSingleRoomConfigClass_0 | 12 | Crew.Property.ExBorg | +1 |
| STVSingleRoomConfigClass_1 | 8 | Crew.Property.ExBorg | 0 |

| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:40;Tritanium:40 | Duranium:45;Tritanium:20 | True | Duranium:10;Tritanium:10 | 5 | 6 | True | 2 | True | 2 |
| STVSingleRoomConfigClass_1 | Duranium:50 | Duranium:25 | True | Duranium:13 | 4 | 6 | True | 2 | True | 2 |
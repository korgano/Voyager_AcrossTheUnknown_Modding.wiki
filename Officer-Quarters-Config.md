Data Extracted from `DA_RoomConfig_OfficersQuarter`.

This file controls all Officer Quarters room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties
* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_EnlistedQuartersEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/CrewQuarters/LevelInstance_Room_Custom_CrewQuarters_Level_03[VARIANT]`

## Variants

RequiredAbilityToBuild:
* `Tech.Crew.Quarters.OfficersQuartersLevel1`
* `Tech.Crew.Quarters.OfficersQuartersLevel2`

| Name | Crew Capacity | Excluded Personnel | Happiness |
| - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | Crew.Property.ExBorg | 2 |
| STVSingleRoomConfigClass_1 | 6 | Crew.Property.ExBorg | 3 |

| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:50;Tritanium:20 | Duranium:25;Tritanium:10 | True | Duranium:13;Tritanium:5 | 5 | 8 | True | 2 | True | 2 |
| STVSingleRoomConfigClass_1 | Duranium:40;Tritanium:60;BioneuralGelPack:4 | Duranium:45;Tritanium:40;BioneuralGelPack:2 | True | Duranium:10;Tritanium:15 | 6 | 8 | True | 2 | True | 2 |
Data Extracted from `DA_RoomConfig_BorgRegenerationAlcoves`.

This file controls all Borg Alcove room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_LifeSupportEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/BorgRegenerationAlcoves/LevelInstance_Room_Custom_BorgRegenerationAlcoves_Level_01`
* Happiness: -2
* Depth: 3



## Variants

RequiredAbilityToBuild:
* `Tech.Borg.BorgRegenerationAlcove.BorgRegenerationAlcove`
* `Tech.Borg.BorgRegenerationAlcove.BorgRegenerationAlcoveLevel2`

| Name | Crew Capacity | Allowed Crew |
| - | - | - |
| STVSingleRoomConfigClass_0 | 10 | Crew.Property.ExBorg |
| STVSingleRoomConfigClass_1 | 20 | Crew.Property.ExBorg |

| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:40;BorgNanites:2 | Duranium:20;BorgNanites:1 | True | Duranium:10 | 5 | 8 | True | 2 | True | 2 |
| STVSingleRoomConfigClass_1 | Duranium:30;Tritanium:30;BorgNanites:4 | Duranium:35;Tritanium:15;BorgNanites:3 | True | Duranium:8;Tritanium:8 | 7 | 8 | True | 2 | True | 2 |
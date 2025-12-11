Data Extracted from `DA_RoomConfig_ScienceLaboratory`.

This file controls all Science Laboratory variants.

## Base Properties

* MinRooms: 1
* MaxRooms: 99
* ApplicableHeroAttributes: `ESTVHeroAttribute::Science`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/ScienceLaboratory/LevelInstance_Room_Custom_ScienceLab_[Level/Upgrade]_0#`

## Variants

RequiredAbilityToBuild:
* `Tech.Science.ScienceLab.ScienceLabLevel1`
* `Tech.Science.ScienceLab.ScienceLabLevel2`
* `Tech.Science.ScienceLab.ScienceLabLevel3`

| Name | Granted Item | Granted Amount |
| - | - | - |
| STVSingleRoomConfigClass_0 | Items.Item.ResearchPoints | 10 |
| STVSingleRoomConfigClass_1 | Items.Item.ResearchPoints | 10 |
| STVSingleRoomConfigClass_2 | Items.Item.ResearchPoints | 10 |

| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:30;Tritanium:20 | Duranium:15;Tritanium:10 | True | Duranium:10 | 7 | 8 | True | 2 | True | 2 | 4 |
| STVSingleRoomConfigClass_1 | Duranium:25;Tritanium:25;BioneuralGelPack:1 | Duranium:28;Tritanium:23;BioneuralGelPack:1 | True | Duranium:6;Tritanium:6 | 9 | 8 | True | 2 | True | 2 | 5 |
| STVSingleRoomConfigClass_2 | Duranium:35;Tritanium:35;BioneuralGelPack:4 | Duranium:45;Tritanium:40;BioneuralGelPack:3 | True | Duranium:9;Tritanium:9 | 11 | 12 | True | 3 | True | 3 |
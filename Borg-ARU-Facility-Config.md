Data Extracted from `DA_RoomConfig_BorgARUFacility`.

This file controls all Borg ARU Facility room variants.

**NOTE:** It is not clear what this room controls. It may be Borg regeneration related.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/BorgARUFacility/LevelInstance_Room_Custom_BorgARUFacility_Upgrade_01`
* RequiredCrewMembersToOperate: 1

## Variants

| Name | Charge Per Cycle | Happiness |
| - | - | - |
| STVSingleRoomConfigClass_0 | 5 | -2 |
| STVSingleRoomConfigClass_1 | 10 | -2 |

RequiredAbilityToBuild:
* `Tech.Borg.BorgARU.BorgARUFacility`
* `Tech.Borg.BorgARU.BorgARUFacilityLevel2`

| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 3 | 2 | Duranium:120;Tritanium:60;BorgNanites:6 | Duranium:60;Tritanium:30;BorgNanites:3 | True | Duranium:30;Tritanium:15 | 15 | 20 | True | 4 | True | 5 |
| STVSingleRoomConfigClass_1 | 3 | 2 | Duranium:150;Tritanium:100;BorgNanites:9 | Duranium:135;Tritanium:80;BorgNanites:8 | True | Duranium:38;Tritanium:25 | 20 | 20 | True | 4 | True | 5 |
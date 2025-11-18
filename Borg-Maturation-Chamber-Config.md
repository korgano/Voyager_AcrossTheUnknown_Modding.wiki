Data Extracted from `DA_RoomConfig_BorgMaturationChamber`.

This file controls all Borg Maturation Chamber room variants.

## Base Properties

* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/BorgMaturationChamber/LevelInstance_Room_Custom_BorgMaturationChamber_Level_01`
* Happiness: -4

## Variants

RequiredAbilityToBuild:
* `Tech.Borg.BorgMaturationChamber.BorgMaturationChamber`
* `Tech.Borg.BorgMaturationChamber.BorgMaturationChamberLevel2`

| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 2 | 1 | Duranium:60;Tritanium:60;BorgNanites:8 | Duranium:30;Tritanium:30;BorgNanites:4 | True | Duranium:15;Tritanium:15 | 20 | 25 | True | 5 | True | 6 | 4 |
| STVSingleRoomConfigClass_1 | 2 | 1 | Duranium:80;Tritanium:80;BorgNanites:10 | Duranium:70;Tritanium:70;BorgNanites:9 | True | Duranium:20;Tritanium:20 | 30 | 25 | True | 5 | True | 6 | 5 |
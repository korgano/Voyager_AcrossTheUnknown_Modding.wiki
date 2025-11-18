Data Extracted from `DA_RoomConfig_EnegyDissipatorControlRoom`.

This file controls all Energy Dissipator Control Room variants.

## Base Properties

* MaxRooms: 3
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/EnergyDissipator/LevelInstance_Room_Custom_EnergyDissipatorControlRoom_Upgrade_01`
* Depth: 4

## Variants

RequiredAbilityToBuild:
* `Tech.Science.EnergyDissipater`
* `Tech.Science.EnergyDissipater.Level2`
* `Tech.Science.EnergyDissipater.Level3`

| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 5 | 2 | Duranium:180;Tritanium:50;BioneuralGelPack:10 | Tritanium:25;BioneuralGelPack:5 | True | Duranium:45;Tritanium:13 | 20 | 25 | True | 6 | True | 6 | 4 |
| STVSingleRoomConfigClass_1 | 5 | 2 | Duranium:40;Tritanium:60;BioneuralGelPack:4 | Tritanium:55;BioneuralGelPack:7 | True | Duranium:10;Tritanium:15 | 30 | 25 | True | 6 | True | 6 | 5 |
| STVSingleRoomConfigClass_2 | 5 | 2 | Duranium:40;Tritanium:80;BioneuralGelPack:4 | Tritanium:95;BioneuralGelPack:9 | True | Duranium:10;Tritanium:20 | 30 | 25 | True | 6 | True | 6 | 5 |
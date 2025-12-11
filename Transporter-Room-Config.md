Data Extracted from `DA_RoomConfig_TransporterRoom`.

This file controls all Transporter Room variants.

## Base Properties

* MinRooms: 1
* MaxRooms: 1
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/SpecialRooms/TransporterRoom/LevelInstance_Room_Special_TransporterRoom_[Level/Upgrade]_0#`

## Variants

| Name | AbilityTags |
| - | - |
| STVSingleRoomConfigClass_1 | Ability.TransporterRoom.Level2 |
| STVSingleRoomConfigClass_2 | Ability.TransporterRoom.Level2, Ability.TransporterRoom.Level3 |

RequiredAbilityToBuild:
* `Tech.Science.TransporterRoom.TransporterRoom`
* `Tech.Science.TransporterRoom.TransporterRoomLevel2`
* `Tech.Science.TransporterRoom.TransporterRoomLevel3`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | 1 |  |  | True | Duranium:14 | 0 | 4 | True | 2 | True | 0 |
| STVSingleRoomConfigClass_1 | 4 | 1 | Duranium:40;Tritanium:20 | Duranium:30;Tritanium:15 | True | Duranium:10;Tritanium:5 | 0 | 12 | True | 2 | True | 0 |
| STVSingleRoomConfigClass_2 | 4 | 1 | Duranium:60;Tritanium:40 | Duranium:45;Tritanium:30 | True | Duranium:15;Tritanium:10 | 0 | 15 | True | 2 | True | 0 |
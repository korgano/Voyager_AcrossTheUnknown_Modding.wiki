Data Extracted from `DA_RoomConfig_WasteDeassemblerRoom`.

This file controls all Waste Deassembler room variants.

## Base Properties

* MinRooms: 7
* MaxRooms: 7
* ApplicableHeroAttributes: `ESTVHeroAttribute::Science`
* HeroImpactDescriptionFormat: `Reduces production time`
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/WasteDeassembler/LevelInstance_Room_Custom_WasteDeAssembler_[Base/Upgrade]_01`
* Depth: 4

## Variants

| Name | Starter Recipe Tag | Starter Recipe Requirement |
| - | - | - |
| STVSingleRoomConfigClass_0 | Items.Item.Produce_Deuterium_WasteDeassemblerLevel2 | Items.ItemCategory.WasteDeassemblerLevel2 |
| STVSingleRoomConfigClass_2 | Items.Item.Produce_Deuterium_WasteDeassembler | Items.ItemCategory.WasteDeassembler |

RequiredAbilityToBuild:
* `Tech.Science.WasteDeAssembler.WasteDeAssemblerLevel2`
* `Tech.Science.WasteDeAssembler.WasteDeAssemblerLevel1`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 3 | 2 | Duranium:40;Tritanium:40;BioneuralGelPack:8 | Duranium:50;Tritanium:30;BioneuralGelPack:7 | True | Duranium:10;Tritanium:10 | 20 | 18 | True | 5 | True | 5 | 8 |
| STVSingleRoomConfigClass_2 | 3 | 2 | Duranium:60;Tritanium:20;BioneuralGelPack:6 | Duranium:30;Tritanium:10;BioneuralGelPack:3 | True | Duranium:15;Tritanium:5 | 14 | 18 | True | 5 | True | 5 | 6 |
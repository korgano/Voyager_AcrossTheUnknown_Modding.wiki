Data Extracted from `DA_RoomConfig_HydroponicsBay`.

This file controls all Hydroponics Bay room variants.

## Base Properties

* ApplicableHeroAttributes: `ESTVHeroAttribute::Science`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties
* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_HydroponicsEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/HydroponicsBay/LevelInstance_Room_Custom_HydroponicsBay_Level_0#`

## Variants

RequiredAbilityToBuild:
* `Tech.Science.Hydroponics.HydroponicsGardenLevel2`
* `Tech.Science.Hydroponics.HydroponicsGardenLevel3`
* `Tech.Science.Hydroponics.HydroponicsGarden`

| Name | Recipe Type | Starter Recipe Tag |
| - | - | - |
| STVSingleRoomConfigClass_0 | Items.ItemCategory.HydroponicsBayLevel2 | Items.Item.Produce_Food_HydroponicsBay_Level2 |
| STVSingleRoomConfigClass_1 | Items.ItemCategory.HydroponicsBayLevel3 | Items.Item.Produce_Food_HydroponicsBay_Level3 |
| STVSingleRoomConfigClass_2 | Items.ItemCategory.HydroponicsBay| Items.Item.Produce_Food_HydroponicsBay_Level1 |


| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:30;Tritanium:15 | Duranium:35;Tritanium:8 | True | Duranium:8;Tritanium:4 | 5 | 6 | True | 2 | True | 2 | 4 |
| STVSingleRoomConfigClass_1 | Duranium:50;Tritanium:30;BioneuralGelPack:3 | Duranium:60;Tritanium:23;BioneuralGelPack:2 | True | Duranium:13;Tritanium:8 | 6 | 9 | True | 2 | True | 2 | 4 |
| STVSingleRoomConfigClass_2 | Duranium:40 | Duranium:20 | True | Duranium:10 | 4 | 6 | True | 2 | True | 2 | 4 |

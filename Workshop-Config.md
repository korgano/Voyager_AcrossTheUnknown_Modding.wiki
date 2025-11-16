Data Extracted from `DA_RoomConfig_Workshop`.

This file controls all Workshop room variants.

## Base Properties

* ItemTag: `Items.Item.Craft_Torpedo`
* bCustomInteract: true
* CustomInteractText: Crafting
* MinRooms: 1
* MaxRooms: 1
* ApplicableHeroAttributes: ESTVHeroAttribute::Engineering
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* RequiredAbilityToBuild: `Tech.Engineering.Workshop`/`Tech.Engineering.Workshop.Level2`
* TechEfficiencyParam: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Workshop`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/SpecialRooms/Workshop/LevelInstance_Room_Special_Workshop_Level_01.LevelInstance_Room_Special_Workshop_Level_01`

## Variants

| Name | RequiredResourcesToBuild | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| STVSingleRoomConfigClass_0 |  | True | Duranium:10 | 3 | 12 | True | 2 | True | 3 |
| STVSingleRoomConfigClass_1 | Duranium:25;Tritanium:25 | True | Duranium:6;Tritanium:6 | 4 | 12 | True | 2 | True | 3 |

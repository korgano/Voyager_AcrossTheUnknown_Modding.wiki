Data Extracted from `DA_RoomConfig_BioLaboratory`.

This file controls all Bio Laboratory room variants.

## Base Properties

* bCanBeUpgraded: false
* MinRooms: 11
* MaxRooms: 11
* ApplicableHeroAttributes: `ESTVHeroAttribute::Medicine`
* HeroImpactDescriptionFormat: `Reduces production time`
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/BioLaboratory/LevelInstance_Room_Custom_BioLaboratory_Base_01`
* Depth: 3


## Variants

Modifiers:
| Name | Required Recipe Type | Starter Recipe Tag |
| - | - | - |
| STVSingleRoomConfigClass_0 | Items.ItemCategory.BioLab | Items.Item.Produce_BioNeuralGelPack |
| STVSingleRoomConfigClass_3 | Items.ItemCategory.BioLabLevel2 | Items.Item.Produce_BioNeuralGelPackLevel2 |
| STVSingleRoomConfigClass_4 | Items.ItemCategory.BioLabLevel3 | Items.Item.Produce_BioNeuralGelPackLevel3 |

Cargo Capacity Increase:
| Name | Resource Capacity Increase |
| - | - |
| STVSingleRoomConfigClass_0 | BioNeuralGelPack:25;BorgNanites:25 |
| STVSingleRoomConfigClass_3 | BioNeuralGelPack:50;BorgNanites:50 |
| STVSingleRoomConfigClass_4 | BioNeuralGelPack:75;BorgNanites:75 |

RequiredAbilityToBuild:
* `Tech.Science.BioLaboratory.Level1`
* `Tech.Science.BioLaboratory.Level2`
* `Tech.Science.BioLaboratory.Level3`

| Name | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | Duranium:60;Tritanium:20 | Duranium:30;Tritanium:10 | True | Duranium:20 | 8 | 8 | True | 2 | True | 2 |
| STVSingleRoomConfigClass_3 | Duranium:60;Tritanium:60;BioneuralGelPack:4 | Duranium:60;Tritanium:40;BioneuralGelPack:2 | True | Duranium:15;Tritanium:15 | 10 | 8 | True | 2 | True | 2 |
| STVSingleRoomConfigClass_4 | Duranium:100;Tritanium:100;BioneuralGelPack:6 | Duranium:110;Tritanium:90;BioneuralGelPack:5 | True | Duranium:25;Tritanium:25 | 12 | 12 | True | 3 | True | 3 |
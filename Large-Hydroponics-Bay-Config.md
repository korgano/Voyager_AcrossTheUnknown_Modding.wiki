Data Extracted from `DA_RoomConfig_LargeHydroponicsBay`.

This file controls all Large Hydroponics Bay room variants.

## Base Properties

* ApplicableHeroAttributes: `ESTVHeroAttribute::Science`
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_LifeSupportEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/LargeHydroponicsBay/LevelInstance_Room_Custom_LargeHydroponicsBay_Level_01`

## Variants

| Name | Recipe Type | Starter Recipe Tag |
| - | - | - |
| STVSingleRoomConfigClass_0 | Items.ItemCategory.HydroponicsBayLevel2 | Items.Item.Produce_Food_HydroponicsBay_Level2 |
| STVSingleRoomConfigClass_1 | Items.ItemCategory.HydroponicsBayLevel1 | Items.Item.Produce_Food_HydroponicsBay_Level1 |

RequiredAbilityToBuild:
* `Tech.Science.Hydroponics.HydroponicsBayLevel1`
* `Tech.Science.Hydroponics.HydroponicsBayLevel2`


Data Extracted from `DA_RoomConfig_MainEngineering`.

This file controls all Main Engineering room variants.

## Base Properties

* bCanBeDeactivated: false
* MinRooms: 1
* MaxRooms: 1
* ApplicableHeroAttributes: `ESTVHeroAttribute::Diplomacy`
* HeroImpactDescriptionFormat: `+{HeroImpact} to crew Morale each cycle`
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/SpecialRooms/MainEngineering/LevelInstance_Room_Special_MainEngineering_Level_01`


## Variants

| Name | Tag | Serving | Required Resource | Fed Crew per Resource | Happiness Change | Fed Crew Resource Amount |
| - | - | - | - | - | - | - |
| STVModifier_MessHallFoodOutput_0 | MessHall.Servings.Replicator | Premium Replicator Rations | Deuterium | 3 | 10 | 0 |
| STVModifier_MessHallFoodOutput_1 | MessHall.Servings.Organic | Normal Food Rations | Food | 3 | 0 | 0 |
| STVModifier_MessHallFoodOutput_2 | MessHall.Servings.Emergency | Emergency Rations | Food | -1 | 0 | 0 |
| STVModifier_MessHallFoodOutput_3 | MessHall.Servings.Organic.Double | Double Food Rations | Food | 3 | 8 | 2 |

RequiredAbilityToBuild:
* `Tech.Crew.MessHall.MessHallLevel2`
* `Tech.Crew.MessHall.MessHallLevel1`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | 1 | Duranium:25 | Duranium:19 | True | Duranium:6 | 2 | 4 | True | 2 | True | 3 | 3 |
| STVSingleRoomConfigClass_0 | 4 | 1 |  |  | True | Duranium:6 | 2 | 4 | True | 2 | True | 3 | 3 |

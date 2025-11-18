Data Extracted from `DA_RoomConfig_BatteryCompartment`.

This file controls all Battery Compartment room variants.

## Base Properties

* bCanBeUpgraded: false
* MinRooms: 11
* MaxRooms: 11
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_LifeSupportEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/Battery/LevelInstance_Room_Custom_BatteryCompartment_Level_01`
* Depth: 1
* RequiredCrewMembersToOperate: 1

## Variants

RequiredAbilityToBuild:
* `Tech.Science.BatteryCompartment.SmallBatteryCompartmentLevel1`
* `Tech.Science.BatteryCompartment.SmallBatteryCompartmentLevel2`

Energy Capacity:
* 50
* 75

| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| STVSingleRoomConfigClass_0 | 1 | 1 | Tritanium:15;Deuterium:100 | Tritanium:8;Deuterium:50 | True | Tritanium:4;Deuterium:25 | 8 | True | 2 | True | 2 |
| STVSingleRoomConfigClass_1 | 1 | 1 | Tritanium:25;Deuterium:150 | Tritanium:20;Deuterium:125 | True | Tritanium:6;Deuterium:38 | 8 | True | 2 | True | 2 |
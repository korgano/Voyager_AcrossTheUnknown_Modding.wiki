Data Extracted from `DA_RoomConfig_BorgCuttingBeamControlRoom`.

This file controls all Borg Cutting Beam Control Room variants.

## Base Properties

* MaxRooms: 4
* ApplicableHeroAttributes: ESTVHeroAttribute::Security
* HeroImpactDescription: Increases the fire rate of the Cutting Beam.
* BaseSuccessChance: 0.35
* LevelSuccessChanceAddition: 0.15

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_LifeSupportEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/BorgCuttingBeamControlRoom/LevelInstance_Room_Custom_BorgCuttingBeamControlRoom_Level_0`
* Happiness: -2
* MaxEnergyModifier: 2

## Variants

| Name | Subsystem Tag | Hit Points | Max Hit Points |
| - | - | - | - |
| STVSingleRoomConfigClass_0 | Combat.Subsystem.Weapons | 20 | 20 |
| STVSingleRoomConfigClass_1 | Combat.Subsystem.Weapons | 25 | 25 |
| STVSingleRoomConfigClass_2 | Combat.Subsystem.Weapons | 25 | 25 |

| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 4 | 1 | Duranium:80;BorgNanites:4 | Duranium:40;BorgNanites:2 | True | Duranium:20 | 10 | 14 | True | 3 | True | 4 | 5 |
| STVSingleRoomConfigClass_1 | 4 | 1 | Duranium:50;Tritanium:50;BorgNanites:6 | Duranium:65;Tritanium:25;BorgNanites:5 | True | Duranium:13;Tritanium:13 | 12 | 14 | True | 3 | True | 4 | 5 |
| STVSingleRoomConfigClass_2 | 4 | 1 | Duranium:75;Tritanium:75;BorgNanites:8 | Duranium:103;Tritanium:63;BorgNanites:9 | True | Duranium:19;Tritanium:19 | 14 | 20 | True | 4 | True | 5 | 5 |

Data Extracted from `DA_RoomConfig_BorgNeuroElectricFieldGenerator`.

This file controls all Borg Neuro Electric Field Generator room variants.

**NOTE:** This room seems to be a Borg specific medical facility.

## Base Properties

* MaxRooms: 99
* ApplicableHeroAttributes: ESTVHeroAttribute::Medicine
* BaseSuccessChance: 0.4
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* EnergyModifiersFromTech: `/Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_LifeSupportEnergyCost`
* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/CustomRooms/BorgNEFGenerator/LevelInstance_Room_Custom_BorgNEFGenerator_Level_01`
* Happiness: -2
* Depth: 3

## Variants

RequiredAbilityToBuild:
* `Tech.Borg.BorgNeuroElectricFieldGenerator.BorgNeuroElectricFieldGenerator`
* `Tech.Borg.BorgNeuroElectricFieldGenerator.BorgNeuroElectricFieldGeneratorLevel2`

| Name | Max Occupants | Treatment Effectivess Rate |
| - | - | - |
| STVSingleRoomConfigClass_0 | 20 | 0.5 |
| STVSingleRoomConfigClass_1 | 30 | 0.5 |

| Name | Extent_X | Extent_Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 2 | 2 | Duranium:100;Tritanium:40;BorgNanites:4 | Duranium:50;Tritanium:20;BorgNanites:2 | True | Duranium:25;Tritanium:10 | 12 | 15 | True | 3 | True | 4 | 3 |
| STVSingleRoomConfigClass_1 | 2 | 2 | Duranium:140;Tritanium:60;BorgNanites:6 | Duranium:120;Tritanium:50;BorgNanites:5 | True | Duranium:35;Tritanium:15 | 15 | 15 | True | 3 | True | 4 | 4 |
Data Extracted from `DA_RoomConfig_TorpedoLaunchBay`.

This file controls all Torpedo Launch Bay room variants.

## Base Properties

* MinRooms: 1
* MaxRooms: 1
* ApplicableHeroAttributes: `ESTVHeroAttribute::Security`
* BaseSuccessChance: 0.5
* LevelSuccessChanceAddition: 0.2

## Shared Properties

* Level/LevelDamaged: `/Game/STVoyager/ConstructionSideview/RoomInstances/SpecialRooms/TorpedoLaunchBay/LevelInstance_Room_Special_TorpedoLaunchBay_[Upgrade/Level]_0#`
* Depth: 3
* LinkedSubsystemData: `Combat.Subsystem.Weapons`

## Variants

RequiredAbilityToBuild:
* `Tech.Combat.TorpedoLaunchBay.TorpedoLaunchbay`
* `Tech.Combat.TorpedoLaunchBay.TorpedoLaunchbayLevel2`
* `Tech.Combat.TorpedoLaunchBay.TorpedoLaunchbayLevel3`

| Name | Extent.X | Extent.Y | RequiredResourcesToBuild | ResourcesReturnedAfterDeconstruct | bOverrideRepairResources | RequiredResourcesToRepair | EnergyCostWhenActive | CyclesToBuild | bSetDeconstructCyclesDirectly | CyclesToDeconstruct | bSetRepairCyclesDirectly | CyclesToRepair | RequiredCrewMembersToOperate |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| STVSingleRoomConfigClass_0 | 6 | 1 | Duranium:80;Tritanium:30 | Duranium:40;Tritanium:15 | True | Duranium:20 | 6 | 10 | True | 3 | True | 3 | 4 |
| STVSingleRoomConfigClass_3 | 6 | 1 | Duranium:50;Tritanium:40;BioneuralGelPack:2 | Duranium:65;Tritanium:35;BioneuralGelPack:1 | True | Duranium:13;Tritanium:10 | 7 | 10 | True | 3 | True | 3 | 5 |
| STVSingleRoomConfigClass_4 | 6 | 1 | Duranium:70;Tritanium:60;BioneuralGelPack:5 | Duranium:100;Tritanium:65;BioneuralGelPack:4 | True | Duranium:18;Tritanium:15 | 8 | 15 | True | 4 | True | 4 | 6 |


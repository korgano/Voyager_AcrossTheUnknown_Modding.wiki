This file controls the room spawning for the Voyager MSD/cutaway when the game starts.

Location:
- `Game\STVoyager\ConstructionSideview\ShipLayoutPresets`
- `\[ModName]\STVoyager\Content\STVoyager\ConstructionSideview\ShipLayoutPresets`

It is currently unclear if there could be other Voyager presets.

This page will be organized in the following manner: rooms for each deck, then a unified list of all rooms on the ship.

*NOTE:* It is unclear what the `Level` field controls.

## Coordinates

Each room is assigned `X` and `Y` coordinates. `Y` is the deck number, while `X` is measured from left to right from point to Voyager's stern.

## Deck 1

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 53 | 1 | ESTVRoomType::Bridge | 0 | ESTVRoomState::Active |

## Deck 2

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 44 | 2 | ESTVRoomType::ShieldGeneratorCompartment | 0 | ESTVRoomState::Damaged |
| 50 | 2 | ESTVRoomType::LifeSupport | 0 | ESTVRoomState::InActive |
| 55 | 2 | ESTVRoomType::MessHall | 0 | ESTVRoomState::Damaged |
| 46 | 2 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 48 | 2 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 52 | 2 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |

## Deck 3

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 48 | 3 | ESTVRoomType::BatteryCompartment | 0 | ESTVRoomState::Damaged |
| 49 | 3 | ESTVRoomType::BatteryCompartment | 0 | ESTVRoomState::Damaged |
| 50 | 3 | ESTVRoomType::LifeSupport | 1 | ESTVRoomState::Damaged |
| 44 | 3 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 52 | 3 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 55 | 3 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 58 | 3 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |

## Deck 4

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 47 | 4 | ESTVRoomType::Holodeck | 0 | ESTVRoomState::Damaged |
| 50 | 4 | ESTVRoomType::LifeSupport | 2 | ESTVRoomState::Damaged |
| 43 | 4 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 52 | 4 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 54 | 4 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 56 | 4 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 59 | 4 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |
| 63 | 4 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |

## Deck 5

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 43 | 5 | ESTVRoomType::Sickbay | 0 | ESTVRoomState::Damaged |
| 50 | 5 | ESTVRoomType::LifeSupport | 3 | ESTVRoomState::InActive |
| 52 | 5 | ESTVRoomType::ScienceLaboratory | 0 | ESTVRoomState::Damaged |
| 66 | 5 | ESTVRoomType::PhaserArray | 0 | ESTVRoomState::Damaged |
| 40 | 5 | ESTVRoomType::EngineeringOffices | 0 | ESTVRoomState::Damaged |
| 35 | 5 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 37 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 55 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 58 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 61 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 64 | 5 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 71 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |

## Deck 6

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 50 | 6 | ESTVRoomType::LifeSupport | 4 | ESTVRoomState::Damaged |
| 32 | 6 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 34 | 6 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 36 | 6 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 38 | 6 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 41 | 6 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 44 | 6 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |

## Deck 7

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 50 | 7 | ESTVRoomType::LifeSupport | 5 | ESTVRoomState::Damaged |
| 32 | 7 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |
| 36 | 7 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 38 | 7 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 41 | 7 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 43 | 7 | ESTVRoomType::RuinedRoom | 10 | ESTVRoomState::None |
| 47 | 7 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 52 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 55 | 7 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 59 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 62 | 7 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 64 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 67 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |

## Deck 8

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 50 | 8 | ESTVRoomType::LifeSupport | 6 | ESTVRoomState::Damaged |
| 32 | 8 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 34 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 37 | 8 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 41 | 8 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 44 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 47 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 52 | 8 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 56 | 8 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 58 | 8 | ESTVRoomType::RuinedRoom | 10 | ESTVRoomState::None |
| 62 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 65 | 8 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 68 | 8 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |

## Deck 9

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 11 | 9 | ESTVRoomType::Shuttlebay | 0 | ESTVRoomState::Damaged |
| 59 | 9 | ESTVRoomType::AeroshuttleBay | 0 | ESTVRoomState::Active |

## Deck 10

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 27 | 10 | ESTVRoomType::MainEngineering | 0 | ESTVRoomState::Active |
| 34 | 10 | ESTVRoomType::AstrometricsLaboratory | 0 | ESTVRoomState::InActive |
| 44 | 10 | ESTVRoomType::TorpedoLaunchBay | 0 | ESTVRoomState::Damaged |
| 42 | 10 | ESTVRoomType::TurboShaft | 2 | ESTVRoomState::Active |
| 41 | 10 | ESTVRoomType::SpareWarpCore | 0 | ESTVRoomState::Active |

## Deck 11

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 34 | 11 | ESTVRoomType::Workshop | 0 | ESTVRoomState::Damaged |
| 37 | 11 | ESTVRoomType::TransporterRoom | 0 | ESTVRoomState::Damaged |
| 43 | 11 | ESTVRoomType::MainDeflector | 0 | ESTVRoomState::Active |

## Deck 12

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 34 | 12 | ESTVRoomType::LifeSupport | 7 | ESTVRoomState::Damaged |
| 35 | 12 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 39 | 12 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |

## Deck 13

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 34 | 13 | ESTVRoomType::LifeSupport | 8 | ESTVRoomState::Damaged |
| 35 | 13 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 37 | 13 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 39 | 13 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |

## Deck 14

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 34 | 14 | ESTVRoomType::LifeSupport | 9 | ESTVRoomState::Damaged |
| 35 | 14 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 38 | 14 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |

## Deck 15

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 34 | 15 | ESTVRoomType::LifeSupport | 10 | ESTVRoomState::Damaged |
| 35 | 15 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 37 | 15 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |

## All Rooms

| X | Y | Type | Level | DefaultState |
| -- | -- | -- | --- | --- |
| 53 | 1 | ESTVRoomType::Bridge | 0 | ESTVRoomState::Active |
| 44 | 2 | ESTVRoomType::ShieldGeneratorCompartment | 0 | ESTVRoomState::Damaged |
| 50 | 2 | ESTVRoomType::LifeSupport | 0 | ESTVRoomState::InActive |
| 55 | 2 | ESTVRoomType::MessHall | 0 | ESTVRoomState::Damaged |
| 48 | 3 | ESTVRoomType::BatteryCompartment | 0 | ESTVRoomState::Damaged |
| 49 | 3 | ESTVRoomType::BatteryCompartment | 0 | ESTVRoomState::Damaged |
| 50 | 3 | ESTVRoomType::LifeSupport | 1 | ESTVRoomState::Damaged |
| 47 | 4 | ESTVRoomType::Holodeck | 0 | ESTVRoomState::Damaged |
| 50 | 4 | ESTVRoomType::LifeSupport | 2 | ESTVRoomState::Damaged |
| 43 | 5 | ESTVRoomType::Sickbay | 0 | ESTVRoomState::Damaged |
| 50 | 5 | ESTVRoomType::LifeSupport | 3 | ESTVRoomState::InActive |
| 52 | 5 | ESTVRoomType::ScienceLaboratory | 0 | ESTVRoomState::Damaged |
| 66 | 5 | ESTVRoomType::PhaserArray | 0 | ESTVRoomState::Damaged |
| 40 | 5 | ESTVRoomType::EngineeringOffices | 0 | ESTVRoomState::Damaged |
| 50 | 6 | ESTVRoomType::LifeSupport | 4 | ESTVRoomState::Damaged |
| 50 | 7 | ESTVRoomType::LifeSupport | 5 | ESTVRoomState::Damaged |
| 50 | 8 | ESTVRoomType::LifeSupport | 6 | ESTVRoomState::Damaged |
| 11 | 9 | ESTVRoomType::Shuttlebay | 0 | ESTVRoomState::Damaged |
| 59 | 9 | ESTVRoomType::AeroshuttleBay | 0 | ESTVRoomState::Active |
| 27 | 10 | ESTVRoomType::MainEngineering | 0 | ESTVRoomState::Active |
| 34 | 10 | ESTVRoomType::AstrometricsLaboratory | 0 | ESTVRoomState::InActive |
| 44 | 10 | ESTVRoomType::TorpedoLaunchBay | 0 | ESTVRoomState::Damaged |
| 34 | 11 | ESTVRoomType::Workshop | 0 | ESTVRoomState::Damaged |
| 37 | 11 | ESTVRoomType::TransporterRoom | 0 | ESTVRoomState::Damaged |
| 43 | 11 | ESTVRoomType::MainDeflector | 0 | ESTVRoomState::Active |
| 34 | 12 | ESTVRoomType::LifeSupport | 7 | ESTVRoomState::Damaged |
| 34 | 13 | ESTVRoomType::LifeSupport | 8 | ESTVRoomState::Damaged |
| 34 | 14 | ESTVRoomType::LifeSupport | 9 | ESTVRoomState::Damaged |
| 34 | 15 | ESTVRoomType::LifeSupport | 10 | ESTVRoomState::Damaged |
| 33 | 9 | ESTVRoomType::TurboShaft | 0 | ESTVRoomState::Active |
| 34 | 9 | ESTVRoomType::TurboShaft | 1 | ESTVRoomState::Active |
| 42 | 10 | ESTVRoomType::TurboShaft | 2 | ESTVRoomState::Active |
| 51 | 2 | ESTVRoomType::TurboShaft | 3 | ESTVRoomState::Active |
| 52 | 6 | ESTVRoomType::TurboShaft | 4 | ESTVRoomState::Active |
| 70 | 5 | ESTVRoomType::TurboShaft | 5 | ESTVRoomState::Active |
| 41 | 10 | ESTVRoomType::SpareWarpCore | 0 | ESTVRoomState::Active |
| 46 | 2 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 48 | 2 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 52 | 2 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 44 | 3 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 52 | 3 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 55 | 3 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 58 | 3 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 43 | 4 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 52 | 4 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 54 | 4 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 56 | 4 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 59 | 4 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |
| 63 | 4 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |
| 35 | 5 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 37 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 55 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 58 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 61 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 64 | 5 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 71 | 5 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 32 | 6 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 34 | 6 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 36 | 6 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 38 | 6 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 41 | 6 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 44 | 6 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 32 | 7 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |
| 36 | 7 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 38 | 7 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 41 | 7 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 43 | 7 | ESTVRoomType::RuinedRoom | 10 | ESTVRoomState::None |
| 47 | 7 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 52 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 55 | 7 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 59 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 62 | 7 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 64 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 67 | 7 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 32 | 8 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 34 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 37 | 8 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 41 | 8 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 44 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 47 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 52 | 8 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 56 | 8 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 58 | 8 | ESTVRoomType::RuinedRoom | 10 | ESTVRoomState::None |
| 62 | 8 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 65 | 8 | ESTVRoomType::RuinedRoom | 9 | ESTVRoomState::None |
| 68 | 8 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 35 | 12 | ESTVRoomType::RuinedRoom | 11 | ESTVRoomState::None |
| 39 | 12 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 35 | 13 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 37 | 13 | ESTVRoomType::RuinedRoom | 7 | ESTVRoomState::None |
| 39 | 13 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 35 | 14 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 38 | 14 | ESTVRoomType::RuinedRoom | 8 | ESTVRoomState::None |
| 35 | 15 | ESTVRoomType::RuinedRoom | 6 | ESTVRoomState::None |
| 37 | 15 | ESTVRoomType::RuinedRoom | 12 | ESTVRoomState::None |

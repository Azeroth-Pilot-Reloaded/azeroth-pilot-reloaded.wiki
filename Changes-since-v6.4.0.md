# Changes since v6.4.0

This page covers the 24 commits in `v6.4.0..49032c15` on `main`, dated September 6–9, 2026.

## Highlights

- Added the Midnight alternative speedrun route and repaired its Silvermoon introduction, quest conditions, gossip choices, and Delve hand-off flow.
- Added named, bonus-aware level profiles and optional XP-consumable reminders.
- Added route conditions for missing spells, turn-in readiness, current quest-log state, zone inclusion/exclusion, and `AnyOf` alternatives.
- Improved temporary Delve-route insertion, scenario completion tracking, parent-route resumption, and protection of authored `InstanceQuest` setup steps.
- Reduced route and Quest Order List rendering work, added bounded performance capture, and raised the configurable map/minimap look-ahead limit to 1,000 steps.
- Integrated FarstriderLibData/TaxiData, refreshed embedded libraries, reorganized APR-Core by responsibility, and updated supported WoW interface versions.
- Updated Midnight, Coiled Isle, Voidstorm, Zul'Aman, and Delve route data, including quest text, filler cleanup, scenario IDs, and gossip option IDs.
- Hardened the CurseForge localization-to-Discord workflow and its tests.

## Commit coverage

| Commit | Area | Change |
| --- | --- | --- |
| `dec47de` | Localization tooling | Hardened CurseForge localization scraping/posting, workflow data, packaging exclusions, and automated tests. |
| `aaab9d1` | Dependencies | Refreshed embedded Ace libraries and reworked the packaged FarstriderLibData files. |
| `c0fe7d2` | Navigation | Added FarstriderLibData and TaxiData integration for flight-path management. |
| `57158fd` | Compatibility | Updated the supported WoW interface versions in `APR.toc`. |
| `9eb41fb` | Midnight route | Restored the missing instruction text on the level-90 grind step. |
| `1b420c3` | Route selection | Added achievement-aware Midnight visibility, applicability checks for prerequisite routes, and deferred automatic hand-ins for pending parallel groups. |
| `1c141e1` | Route syntax/scenarios | Added `DontHaveSpell` and `IsQuestReadyForTurnIn`; improved scenario transitions and protected authored instance blocks from premature Delve replacement. |
| `3ce5c76` | Route authoring | Added `ConvertMapCoordinate(mapID, mapX, mapY)` for converting map percentages into APR world coordinates. |
| `aa60967` | Delves | Improved temporary route insertion/resumption and scenario-completion tracking. |
| `cf7e5d4` | Coiled Isle | Added the missing portion of the Coiled Isle Sojourner route. |
| `9f12536` | Performance | Added bounded performance logging, batched Quest Order List rendering, step-progression guards, and focused regression tests. |
| `f301694` | Midnight routes | Removed unnecessary quest `90914` filler steps. |
| `2fee8f2` | Delves | Corrected the Calamitous scenario ID in the Shadowguard Point Delve. |
| `0c03b11` | Midnight route | Added the Midnight alternative speedrun route and its validation suite. |
| `d813656` | Code organization | Reorganized APR-Core into `config`, `core`, `features`, `integrations`, and `ui` directories and updated load paths/tests. |
| `f7fcc50` | Map/minimap | Raised the maximum configurable next-step display count from 25 to 1,000. |
| `376bee8` | Performance | Removed duplicate refresh work, made quest updates safer, and added finer performance samples. |
| `1ad747b` | Route syntax | Added `SkipInZones` and `OnlyInZones` conditions plus regression coverage. |
| `d81ac0b` | Midnight routes | Updated gossip option IDs in Midnight Speedrun and Zul'Aman steps. |
| `e6d240b` | Leveling | Added named level profiles, fractional thresholds, XP-bonus refreshes, consumable reminders, and Delve policy tests. |
| `28151d6` | War Mode | Made `WarMode` steps complete from the desired state while XP calculations continue to use the active state. |
| `990945d` | Route syntax | Added `AnyOf`, `IsQuestOnQuest`, and `IsQuestNotOnQuest` conditional evaluation. |
| `887cc05` | Midnight route | Repaired Silvermoon introduction steps in the alternative speedrun route and added focused validation. |
| `49032c1` | Midnight/Delve routes | Updated additional gossip option IDs and synchronized affected route tests. |

The authoring-facing changes are documented in [APR Route Syntax](https://github.com/Azeroth-Pilot-Reloaded/azeroth-pilot-reloaded/wiki/APR-Route-Syntax). Performance commands are documented in [Commands](https://github.com/Azeroth-Pilot-Reloaded/azeroth-pilot-reloaded/wiki/Commands).

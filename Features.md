# Azeroth Pilot Reloaded — Features

- Guided quest routes with campaign, leveling, completionist, and speedrun variants, including the Midnight alternative speedrun route.
- Custom route paths with automatic insertion of applicable unfinished prerequisite routes.
- Independent world navigation, map/minimap paths, portal and flight-path guidance, with LibTaxiData integration for Farstrider flight-path management.
- Automatic quest pickup, turn-in, gossip selection, reward handling, and configurable cutscene/dialogue skipping. Hold `Ctrl`, `Alt`, or `Shift` during an interaction to temporarily bypass supported automation.
- Quest Order List rendering that yields between rows, reuses widgets, and supports large routes without rebuilding the whole list in one frame.
- Delve guide suggestions that can temporarily replace a matching scenario step while preserving the parent route's instance setup and resume position.
- Named level-requirement profiles that account for active XP bonuses, fractional levels, War Mode, mentorship achievements, Timeways, and supported event auras.
- Optional XP-consumable reminders with secure item buttons when a configured profile has an eligible item in the character's bags and its matching aura is missing.
- Route-authoring conditions for current zone, quest-log state, turn-in readiness, missing spells, and `AnyOf` alternatives.
- Opt-in bounded performance diagnostics through `/apr perf on`, `/apr perf`, and `/apr perf off`.

See [APR Route Syntax](https://github.com/Azeroth-Pilot-Reloaded/azeroth-pilot-reloaded/wiki/APR-Route-Syntax) for route-authoring details and [Commands](https://github.com/Azeroth-Pilot-Reloaded/azeroth-pilot-reloaded/wiki/Commands) for slash commands.

# Azeroth Pilot Reloaded — Slash Commands Reference

All commands start with `/apr`. Typing `/apr` without an argument opens the main settings window.

## General commands

| Command | Alias | Description |
| --- | --- | --- |
| `/apr` | — | Opens the main settings window. |
| `/apr about` | — | Opens the About & Help panel. |
| `/apr coord` | — | Toggles the compact coordinate window. |
| `/apr discord` | — | Shows the APR Discord link. |
| `/apr forcereset` | `/apr fr` | Clears the current character's APR route progress, completed-zone state, and custom path, then reloads the UI. |
| `/apr github` | — | Shows the APR GitHub link. |
| `/apr help` | `/apr h` | Prints the in-game command list. |
| `/apr qol` | — | Toggles the Quest Order List. |
| `/apr reset` | `/apr r` | Resets the active route to its first step. |
| `/apr resetcustom` | — | Clears stored custom-route data, then reloads the UI. |
| `/apr rollback` | `/apr rb` | Moves the active route back one step. |
| `/apr route` | — | Opens the route settings panel. |
| `/apr skip` | `/apr s`, `/apr skippiedoodaa` | Skips the current step. |
| `/apr status` | — | Opens the current APR status report. |
| `/apr worldcoords` | `/apr wc` | Opens the world-coordinate converter. |
| `/apr zoneinfo` | `/apr zi` | Prints the detected map, parent map, continent, hierarchy, special-content state, and cache state. |
| `/apr zonecache` | — | Clears the zone and map-information caches. |

## Performance diagnostics

Performance capture is opt-in and remains disabled after a reload.

| Command | Description |
| --- | --- |
| `/apr perf on` | Starts a fresh bounded capture and replaces the previous `APRData.PerformanceLog`. |
| `/apr perf` | Prints aggregate call counts, total time, and maximum time for the current capture. |
| `/apr perf off` | Stops collecting new samples. Use `/reload` or log out normally to flush SavedVariables to disk. |

The saved `APRData.PerformanceLog` contains aggregate timings plus a ring of at most 100 operations that took at least 10 ms. Each slow entry records its operation name, elapsed time, active route, and route step. Nested timings overlap and must not be added together as independent frame time.

`/apr step` is an internal diagnostic command that prints the current step table.

## Easter eggs

- `/apr scribe` or `/apr writer`
- `/apr 42`

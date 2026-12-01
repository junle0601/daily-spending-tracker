# Architecture and stored data

[index.html](../index.html) contains the markup, styles, view rendering, event handlers, calculations and persistence. Open the file directly to run it. Search for the function names below when tracing a change.

| Area | Entry points and behavior |
| --- | --- |
| Monthly records | State lives in `S`. Keys in `S.months` use `p<person index>\|YYYY-MM`. `V()` reads the selected month and `M()` creates it on first write. `fix()` fills missing fields and totals itemised commitments. |
| Calculations | `balancePace()` assigns the final day's percentage. `calc()` builds daily and cumulative series used by the views. |
| Persistence | `save()` timestamps the state and writes it to browser localStorage under `spendTracker.v2`. Startup can read the older v1 percentage allocations. `normalize()` migrates legacy month keys and folds in eligible history and trash records. |
| Undo | Up to 40 in-memory snapshots cover months, categories, people and currency during the current visit. |
| Optional sync | Inside a compatible Claude host, the app obtains user and database access and reads a per-user tracker document. `pull()` adopts a newer remote snapshot. `push()` writes the full local state after a debounce. A regular browser uses local storage. |

## Import and export

The Data tab exports raw rows, monthly summary CSV, and full JSON backups. JSON import merges eligible month records. A month with positive income or any expenses counts as populated and is skipped. A month with only allocations can be replaced. Import also considers categories from the backup.

The spending-row importer accepts tab- or comma-separated columns. For each person and month touched, it removes entries marked with the note `import`, then rebuilds imported entries from the pasted rows. Manual entries with other notes survive. A partial-month paste can therefore replace earlier imported rows for that month. Use fictional data in an isolated browser profile when exercising these paths.

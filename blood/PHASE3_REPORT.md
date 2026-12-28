# GalNetOps Blood Phase 3 Report

Date: 2026-12-28  
Branch: `cursor/blood-phase1-spike-302b`  
Draft PR: https://github.com/Ma77h3hac83r/GalNetOps/pull/115  
Compiler: Blood `v0.0.25`  
Electron/TypeScript sources and `website/` were not modified.

## Verification

```sh
cd blood
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for .: native link inputs could not be proved
# ok listed=0 picked=46 executed=46 passed=46 failed=0 skipped=0 refused=0

blood build galnetops.ui_main -o /tmp/galnetops-ui-phase3
# ok: built galnetops.ui_main -> /tmp/galnetops-ui-phase3

blood build galnetops.main -o /tmp/galnetops-cli-phase3
# ok: built galnetops.main -> /tmp/galnetops-cli-phase3
```

Native smoke on this VM (`DISPLAY=:1`):

```sh
timeout 3 /tmp/galnetops-ui-phase3
# exit 124 (window stayed open until timeout)

timeout 4 /tmp/galnetops-cli-phase3 --ui
# exit 124 (wired window stayed open until timeout; galnetops.db created)
```

## Carbon theme

`blood/theme.blood` defines both modes.

Dark, Gray 100: background `#161616`, layer-01 `#262626`, layer-02 `#393939`, border-subtle `#393939`, border-strong `#6f6f6f`, text-primary `#f4f4f4`, text-secondary `#c6c6c6`, interactive `#0f62fe`, hover `#0353e9`, info `#4589ff`, success `#42be65`, warning `#f1c21b`, error `#fa4d56`.

Light, White: background `#ffffff`, layer-01 `#f4f4f4`, layer-02 `#e0e0e0`, border-subtle `#e0e0e0`, border-strong `#8d8d8d`, text-primary `#161616`, text-secondary `#525252`, interactive `#0f62fe`, hover `#0353e9`, info `#0043ce`, success `#24a148`, warning `#f1c21b`, error `#da1e28`.

Layout uses 0 radius, 1px borders, short labels, and `ui.kit.tooltip` on theme and export actions. Theme choice is stored in SQLite `settings.theme` and toggled from the header and Settings.

## Modules

| File | Role |
|---|---|
| `theme.blood` | Carbon Light/Dark tokens and control styles |
| `ui_model.blood` | UI state, messages, SQLite snapshot load, predictions, export helpers |
| `ui_views.blood` | Header, six tabs, setup wizard, system-map canvas, statistics bars |
| `ui_app.blood` | Event handling, journal backfill/tail, `ui_main`, wired `launch_ui` |
| `ui_app_tests.blood` | Headless `ui.Scene` / `ui.FakeShell` / `ui.OutlineText` coverage |
| `queries.blood` | Body details, filtered history/codex, UI statistics, clear |
| `schema.blood` | Stores gravity in g, terraform flag, scan value, commander, ranks |

Screens:

- Explorer: system search, summary, `v.canvas` map with circle markers and axis lines, body selection, body stats, FSS/DSS credits, scanned biologicals, live `exobio.blood` candidates and credit range.
- Route History: `v.list` / `ui.VList`, system and session filters, CSV and JSON export.
- Route Planner: waypoint add, up/down, remove, clear, custom category, EDAstro POI rows from the local GEC fixture.
- Statistics: KPI cards, rank names from stored Rank settings, rare finds, canvas bar charts for body types and genera.
- Codex: `v.list` with All, Biology, Geology, Anomalies, Thargoid, Guardian filters.
- Settings: typed journal path, detect candidates, backfill, theme, EDSM toggles, WAL backup, validated import, clear with confirmation.
- Setup wizard: shown when `journal_path` is empty; typed path, detect, backfill.

## Host limitation

Blood `v0.0.25` builds `galnetops.ui_main` only when that entry needs `ui.WindowHost`. Adding `std.sys.Fs` to `ui_main` fails native solve with `unsupported generics`. `ui_main` therefore opens the Carbon window and tab shell. The SQLite-wired session is `galnetops.main --ui`, which provides Host, opens `galnetops.db`, backfills the configured journal folder, and tails the latest journal on a 2 second timer.

## Remaining before Phase 4

- Cross-platform packaging and CI.
- Live EDAstro network refresh; Phase 3 browses the checked-in GEC sample.
- Import copies a validated database to `galnetops-import.db` and asks for a restart, because the open SQLite session cannot swap its file in place.
- Journal SurfaceGravity is stored as g (`m/s^2 / 9.81`), matching the Electron mapper.
- Linux `ui.desktop` file dialogs remain unsupported; journal path entry is typed.

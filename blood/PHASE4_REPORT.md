# GalNetOps Blood Phase 4 Report

Date: 2026-12-28  
Branch: `cursor/blood-phase4-live-explorer-83d7`  
Base: `blood`  
Compiler: Blood `v0.0.25` (`blood 0.0.25 (store vintage #e480e909)`)  
Electron/TypeScript sources and `website/` were not modified.

## Toolchain and native UI link inputs

Linux x86_64 archive pin:

```
0c5e90877eda2a174500dbe02f37b35b0c5e771a7e60919b3eb42cb517fd7e84  blood-0.0.25-linux-x86_64.tar.gz
```

Installed packages used for `pkg/ui` linking: `clang-19`, `libwayland-dev`, `libxkbcommon-dev`, `libxcb1-dev`, `libxcb-randr0-dev`, `libxcb-xkb-dev`, `libfreetype-dev`, `libharfbuzz-dev`, `libfontconfig1-dev`, `libvulkan-dev`, `mesa-vulkan-drivers`.

`wgpu-native` v29.0.1.1 installed to `/usr/local/include/webgpu` and `/usr/local/lib/libwgpu_native.so`. Archive SHA-256: `95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a`. Tag file: `v29.0.1.1`.

## Verification

```sh
cd blood
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=51 executed=51 passed=51 failed=0 skipped=0 refused=0

blood build galnetops.main -o /tmp/galnetops-cli-phase4
# ok: built galnetops.main -> /tmp/galnetops-cli-phase4

blood build galnetops.ui_main -o /tmp/galnetops-ui-phase4
# ok: built galnetops.ui_main -> /tmp/galnetops-ui-phase4
```

Repository root (`workspace.blood` member `blood`):

```sh
cd /agent/repos/GalNetOps
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=51 executed=51 passed=51 failed=0 skipped=0 refused=0
```

Before `data_path()`, the same root command failed 7 tests with `std.sys.IoError` because `data/` and `fixtures/` resolved against the process working directory. After Phase 4, both working directories pass.

Native smoke on this VM (`DISPLAY=:1`):

```sh
/tmp/galnetops-cli-phase4
# GalNetOps Blood Phase 4 engine (Blood 0.0.25)
# EDSM Sol
# exit 0

timeout 3 /tmp/galnetops-ui-phase4
# exit 124 (window stayed open until timeout)

timeout 4 /tmp/galnetops-cli-phase4 --ui
# exit 124 (wired window stayed open until timeout; /tmp/galnetops.db created)
```

`ldd` on both binaries shows `libwayland-client.so.0`, `libxkbcommon.so.0`, `libxcb.so.1`, and `/usr/local/lib/libwgpu_native.so`.

## 1. `data_path()` resolution

`data_path(name)` in `blood/journal.blood` matches `fixture_path()`:

1. `data/<name>` (running from `blood/`)
2. `blood/data/<name>` (running from the repository root)
3. executable-relative `data/<name>` and `blood/data/<name>` via `/proc/self/exe` when that file exists

Loaders and tests for `RegionMapData.json` and `exobiology_species.json` now call `data_path()`. `exobio_issues.json` uses `fixture_path()` so the issue-regression test also runs from the repository root.

## 2. Startup auto-swap for imported databases

`swap_imported_database(db_path)` looks for `galnetops-import.db` beside the live database. If it exists, the current `galnetops.db` (plus `-wal`/`-shm` when present) is renamed to `galnetops.db.bak`, then the import file is renamed to `galnetops.db`. This runs at `galnetops.main` startup and again immediately before `sql.sqlite.Open` in `galnetops.main --ui`.

Covered by `startup swap replaces galnetops.db from galnetops-import.db`.

## 3. Live journal tailing

`galnetops.main --ui` backfills the configured journal folder, arms `Tail` at end-of-file, then polls every 2 seconds. Appended lines are read with `Tail.read_new`, ingested through `ingest.blood` (`ingest_journal_lines` → `ingest_events`), and applied with `refresh_live_state`. Tab, search query, history filters, Codex filter, setup overlay, and selected body id are preserved.

`FSDJump`, `Location`, and `CarrierJump` update the active system. Explorer follows that system unless the user selected a different searched system; the header then shows the active-system indicator and an **Active** jump-back button.

`Scan`, `SAAScanComplete`, `FSSBodySignals`, `SAASignalsFound`, `ScanOrganic`, `CodexEntry`, `Rank`, and `Progress` refresh Explorer, Route History, Statistics, and Codex through the same live reload.

Covered by `live journal tick updates explorer history stats and predictions` and `explorer search keeps viewed system across live jump until Active`.

## 4. Explorer parity

Carbon Light/Dark Explorer now includes:

- System search over ingested systems, selectable result buttons, and an **Active** jump-back action
- `v.canvas` system map plus an orbital body list; list rows and map body-id buttons both send `SelectBody`
- Badges: FD, FM, FF, T, L, bio count, geo count
- Body details: class/star type, gravity in `g`, temperature in `K`, atmosphere, volcanism, distance in `ls`, FSS/DSS/bonus credits, scanned biologicals with `n/3` progress, live `exobio.blood` predictions and credit range

`galnetops.ui_main` shows the Carbon notice: `Live SQLite and journal session: galnetops.main --ui`.

Scan ingest stores `Parents` as `parent_id`, marks first discovery from `WasDiscovered`, and `SAAScanComplete` sets `mapped_by_me` without overwriting `was_mapped`.

## Modified files

| File | Change |
|---|---|
| `blood/journal.blood` | `data_path()`, `Scan.Parents` |
| `blood/ingest.blood` | Incremental line ingest helper |
| `blood/regions.blood` | Unchanged loader; callers pass `data_path()` |
| `blood/exobio.blood` | Catalog load via `data_path()` |
| `blood/ui_model.blood` | Live refresh, active-system follow, `data_path()` |
| `blood/ui_app.blood` | Import swap, EOF tail arm, incremental poll |
| `blood/ui_views.blood` | Explorer badges, tree, map picks, live-session banner |
| `blood/theme.blood` | Carbon badge and notice styles |
| `blood/schema.blood` | Parent id, first discovery, mapped flag |
| `blood/queries.blood` | Import swap, body detail columns |
| `blood/main.blood` | Startup swap; Phase 4 greet |
| `blood/exobio_tests.blood` | `data_path()` / `fixture_path()` |
| `blood/phase2_tests.blood` | `data_path()` |
| `blood/ui_app_tests.blood` | `data_path()` |
| `blood/phase4_tests.blood` | Path, swap, live tick, search/jump tests |
| `blood/PHASE4_REPORT.md` | This report |

## Remaining limitations for Phase 5

- Blood `v0.0.29` still builds the window-only Carbon shell (`galnetops.ui_main`) with `ui.WindowHost`. The SQLite and journal-wired session remains `galnetops.main --ui`.
- `v.canvas` has no pointer-to-body hit API in this wiring, so map selection uses clickable body-id buttons under the canvas rather than picking the arc under the cursor.
- Live EDAstro network refresh is still the checked-in GEC sample.
- Linux `ui.desktop` file dialogs remain unsupported; journal path entry is typed.
- Cross-platform packaging and CI are still open.
- Executable-relative `data_path()` uses `/proc/self/exe`, which is Linux-specific.

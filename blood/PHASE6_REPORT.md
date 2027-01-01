# GalNetOps Blood Phase 6 Report

Date: 2026-12-28  
Branch: `blood`  
Compiler: Blood `v0.0.25` (`blood 0.0.25 (store vintage #e480e909)`)  
Electron/TypeScript sources and `website/` were not modified.

## Verification

```sh
cd blood
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=65 executed=65 passed=65 failed=0 skipped=0 refused=0

blood build galnetops.main -o /tmp/galnetops-cli-phase6
# ok: built galnetops.main -> /tmp/galnetops-cli-phase6

blood build galnetops.ui_main -o /tmp/galnetops-ui-phase6
# ok: built galnetops.ui_main -> /tmp/galnetops-ui-phase6
```

Repository root:

```sh
cd /agent/repos/GalNetOps
blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=65 executed=65 passed=65 failed=0 skipped=0 refused=0
```

Native smoke on this VM (`DISPLAY=:1`):

```sh
timeout 4 /tmp/galnetops-cli-phase6 --ui
# exit 124 (wired window stayed open until timeout)

timeout 3 /tmp/galnetops-ui-phase6
# exit 124 (window stayed open until timeout)
```

## 1. EDSM bodies in Explorer

`parse_edsm_bodies` now decodes full `/api-system-v1/bodies` entries. Explorer merges those bodies into the interactive list, map buttons, and detail panel when local scans are missing. EDSM-sourced rows carry an `EDSM` Carbon badge and estimated FSS values.

Selecting a system, opening an EDSM-only search hit, or pressing **EDSM** uses the SQLite cache first, then a live fetch. If Settings spoiler-free is on and the system is unvisited, Explorer shows `Spoiler-free active — unvisited bodies hidden` and leaves the body list empty.

Covered by `EDSM bodies JSON parses full body entries`, `Explorer populates Sol from EDSM cache when no local scans`, and `spoiler-free hides unvisited EDSM bodies with notice`.

## 2. Data management

Journal candidates now include Linux Steam/Proton `compatdata/359320`, Flatpak Steam, Lutris/Wine prefixes, plus the existing Windows and macOS paths. Detect walks the host OS list, then the combined candidate list.

Backfill reports `files`, `events`, and `skipped` in Settings and the Setup Wizard. WAL backup status includes the saved path. Import reports that `galnetops-import.db` was written and that a restart is required. Clear still uses two-step confirmation, then refreshes UI state.

## 3. Route History and Codex

Route History keeps system and session filters. CSV/JSON export writes `route-history.csv` / `route-history.json` and shows the path in the status line. Codex adds a search field, keeps the six category filters, and exports `codex.csv` / `codex.json`.

Covered by `history and codex export write files and settings backup clear`.

## 4. Carbon polish

Light/Dark tokens are unchanged: 0 radius, 1px borders, short labels. Action buttons keep tooltips. Empty states now read `No bodies`, `No jumps`, and `No entries`. Offline/spoiler notices stay short.

## Modified files

| File | Change |
|---|---|
| `blood/edsm.blood` | Full body parse, detail mapping, merge |
| `blood/network.blood` | Spoiler-free body hiding |
| `blood/paths.blood` | Lutris/Proton/cross-platform candidates |
| `blood/engine.blood` | Backfill summary counts |
| `blood/ui_model.blood` | EDSM merge, spoiler notice, Codex search/export |
| `blood/ui_app.blood` | Auto EDSM fetch, backfill summary, export/backup status |
| `blood/ui_views.blood` | EDSM badge, notices, empty states, Codex tools |
| `blood/fixtures/edsm_sol_bodies.json` | Sol bodies fixture |
| `blood/phase6_tests.blood` | Body parse, Explorer merge, spoiler, export/clear |
| `blood/main.blood` | Phase 6 greet |
| `blood/PHASE6_REPORT.md` | This report |

## Remaining items for Phase 7

- Blood `v0.0.30` still builds the window-only Carbon shell (`galnetops.ui_main`) with `ui.WindowHost`. The wired session remains `galnetops.main --ui`.
- Production HTTP keeps `allow_private_ips: false`. This VM's DNS sinkhole can make live EDSM/EDAstro fetches fail; Explorer then uses cache or stays empty.
- Linux file dialogs, packaging, and CI remain open.
- `v.canvas` body picking is still the Phase 4 button row under the map.
- EDSM merge does not persist remote bodies into the local `bodies` table; they stay in the Explorer view model.

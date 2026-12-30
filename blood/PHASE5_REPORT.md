# GalNetOps Blood Phase 5 Report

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
# ok listed=0 picked=60 executed=60 passed=60 failed=0 skipped=0 refused=0

blood build galnetops.main -o /tmp/galnetops-cli-phase5
# ok: built galnetops.main -> /tmp/galnetops-cli-phase5

blood build galnetops.ui_main -o /tmp/galnetops-ui-phase5
# ok: built galnetops.ui_main -> /tmp/galnetops-ui-phase5
```

Repository root:

```sh
cd /agent/repos/GalNetOps
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=60 executed=60 passed=60 failed=0 skipped=0 refused=0
```

Native smoke on this VM (`DISPLAY=:1`):

```sh
timeout 4 /tmp/galnetops-cli-phase5 --ui
# exit 124 (wired window stayed open until timeout; /tmp/galnetops.db created)

timeout 3 /tmp/galnetops-ui-phase5
# exit 124 (window stayed open until timeout)
```

## 1. Live EDSM

`lookup_edsm` in `blood/network.blood` fetches system info, bodies, and estimated values through `production_tls_config()` (`allow_private_ips: false`). Responses are stored in `edsm_cache` with a 24 hour expiry. Repeated lookups use the SQLite cache. Settings **EDSM off** returns status `disabled` and skips the network. Spoiler-free mode skips bodies and values for unvisited systems.

Explorer has an **EDSM** refresh button with tooltip `Refresh EDSM` and a short status label: `online`, `cached`, `disabled`, `offline`, or `idle`. Route History shows the cached EDSM credit value for the current system when EDSM is enabled.

Covered by `EDSM cache hit miss and settings toggle gating`.

## 2. Live EDAstro

Route Planner **Refresh** fetches `https://edastro.com/gec/json/combined` and caches the JSON in `edastro_cache`. Galactic Records HTML is fetched from `https://edastro.com/records/earth-like-world.html`, scanned, and cached the same way. Statistics and Codex show a short records label when a refresh succeeds.

If the network is unavailable and no cache row exists, Route Planner falls back to `fixtures/gec_combined_sample.json`. Status labels are `live`, `cached`, or `offline`.

Covered by `EDAstro sqlite cache and offline fallback to local GEC sample`.

## 3. Route Planner distances and NavRoute.json

`blood/route.blood` computes 3D Euclidean distances in ly, total route length, and jump count from a configurable jump range (default 50 ly). Manual waypoints use SQLite system coordinates. In-game hops use `NavRoute.json` `StarPos`.

On startup and every live tick, `NavRoute.json` is loaded from the configured journal folder (or the parent folder of a single `.log` path). Synced hops appear under **NAV ROUTE**. Manual waypoints stay in the waypoint list.

Covered by `3D route distance and jump estimate` and `NavRoute.json sync fills planner hops and keeps manual waypoints`.

## Modified files

| File | Change |
|---|---|
| `blood/edsm.blood` | Bodies/value parsers and lookup summary |
| `blood/edsm_client.blood` | Encoded EDSM URLs and cache stamps |
| `blood/edastro.blood` | Live GEC and records fetch helpers |
| `blood/network.blood` | EDSM/EDAstro cache, fetch, and offline fallback |
| `blood/route.blood` | 3D distance, jump count, NavRoute hops |
| `blood/schema.blood` | `edastro_cache`, cache getters |
| `blood/queries.blood` | Clear `edastro_cache` |
| `blood/schema_tests.blood` | Expect eight schema tables |
| `blood/ui_model.blood` | EDSM/EDAstro/route state and messages |
| `blood/ui_app.blood` | Refresh actions, NavRoute sync, HTTP needs |
| `blood/ui_views.blood` | Carbon refresh actions and status labels |
| `blood/ui_app_tests.blood` | Provide HTTP stub for `on()` |
| `blood/phase4_tests.blood` | Provide HTTP stub for `on()` |
| `blood/phase5_tests.blood` | Cache, fallback, distance, NavRoute, headless UI |
| `blood/main.blood` | Phase 5 greet |
| `blood/PHASE5_REPORT.md` | This report |

## Remaining items for Phase 6

- Blood `v0.0.28` still builds the window-only Carbon shell (`galnetops.ui_main`) with `ui.WindowHost`. The wired session remains `galnetops.main --ui`.
- Production HTTP keeps `allow_private_ips: false`. This VM's DNS sinkhole can make live EDSM/EDAstro fetches fail; the UI then shows cached or offline fallback.
- Live EDAstro records use the Earth-like world page only.
- Manual waypoint distances require the system to exist in the local SQLite database.
- Linux file dialogs, packaging, and CI remain open.
- `v.canvas` body picking is still the Phase 4 button row under the map.

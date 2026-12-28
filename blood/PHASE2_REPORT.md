# GalNetOps Blood Phase 2 Report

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

blood test
# ok listed=0 picked=34 executed=34 passed=34 failed=0 skipped=0 refused=0
```

## 1. Linux `pkg/ui` dependency install

Installed with `apt-get`:

| Package | Version |
|---|---|
| `clang-19` | 1:19.1.1-1ubuntu1~24.04.2 |
| `libwayland-dev` | 1.22.0-2.1build1 |
| `libxkbcommon-dev` | 1.6.0-1build1 |
| `libfreetype-dev` | 2.13.2+dfsg-1ubuntu0.2 |
| `libharfbuzz-dev` | 8.3.0-2ubuntu0.1 |
| `libfontconfig1-dev` | 2.15.0-1.1ubuntu2 |
| `libvulkan-dev` | 1.3.275.0-1build1 |
| `mesa-vulkan-drivers` | 25.2.8-0ubuntu0.24.04.5 |
| `vulkan-tools` | 1.3.275.0+dfsg1-1 |
| `libxcb1-dev` | already present, 1.15-1ubuntu2 |

`wgpu-native` v29:

- Downloaded `https://github.com/gfx-rs/wgpu-native/releases/download/v29.0.1.1/wgpu-linux-x86_64-release.zip`
- Computed SHA-256: `95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a`
- The GitHub release has no `SHA256SUMS.txt` (that URL returned 404)
- Installed headers/libs to `/usr/local/include/webgpu` and `/usr/local/lib/libwgpu_native.so`
- Archive tag file: `v29.0.1.1`

A Clang wrapper pointing at `$HOME/.local/wgpu-native` failed because Blood refused includes outside the package root:

```
refused external package `ui` (.../linux/wayland_stubs.c): `/home/ubuntu/.local/wgpu-native/include/webgpu/webgpu.h` is outside package root
```

Installing wgpu-native into `/usr/local` succeeded. Rebuild:

```sh
blood build galnetops.ui_main -o /tmp/galnetops-ui-phase2
# ok: built galnetops.ui_main
```

`ldd` now shows native window host libraries:

```
libwayland-client.so.0
libxkbcommon.so.0
libxcb.so.1
libwgpu_native.so
libharfbuzz.so.0
libfontconfig.so.1
libfreetype.so.6
```

Launch:

```sh
timeout 3 /tmp/galnetops-ui-phase2
# exit 124 (process still running; no "native window host unavailable" message)
```

Phase 1 had printed `ui linux: built without Wayland/XCB/xkbcommon headers; native window host unavailable` and exited 2. After the installs, that message is gone and the process stays up until timeout.

Remaining VM caveats:

- Default `clang` is still 18.1.3; `clang-19` is installed as `clang-19`. The successful UI rebuild used the default Blood compiler driver after `/usr/local` wgpu-native was present.
- `vulkaninfo --summary` failed with `X Error of failed request: BadMatch` and `XDG_RUNTIME_DIR is invalid`. Mesa ICD files are present (`lvp_icd.json`, `virtio_icd.json`, and vendor ICDs), but this headless/VNC display is not a clean Vulkan probe environment.
- No discrete GPU was confirmed.

## 2. Journal engine

Implemented modules: `journal.blood`, `engine.blood`, `paths.blood`, `tail.blood`.

Parsed events (the 24 watched events plus Fileheader):

`Fileheader`, `LoadGame`, `Continued`, `Shutdown`, `FSDJump`, `CarrierJump`, `Location`, `FSSDiscoveryScan`, `FSSAllBodiesFound`, `NavRoute`, `NavRouteClear`, `Touchdown`, `Liftoff`, `Disembark`, `Scan`, `SAAScanComplete`, `FSSBodySignals`, `SAASignalsFound`, `ScanOrganic`, `CodexEntry`, `Rank`, `Progress`, `Reputation`, `Powerplay`, `Promotion`.

Also implemented:

- `NavRoute.json` sidecar load
- Incremental tailing from Phase 1
- Chronological backfill capped at 1,000 `Journal.*.log` files
- Cross-platform default path candidates for Windows Saved Games, Linux Steam/Proton `compatdata/359320`, and macOS CrossOver/Whisky, plus manual override

## 3. SQLite engine

`schema.blood` and `queries.blood` cover ingest/upsert for the 7 tables and query APIs used by Explorer, Route History, Route Planner search, Statistics, Codex, and Settings.

Backup path:

1. `sql.sqlite.Sqlite.wal_checkpoint()`
2. `std.sys.Fs.copy_file`
3. Import validation opens the copy and requires `systems`, `bodies`, and `settings`

`sql.sqlite.Open` already enables WAL, `synchronous = NORMAL`, and foreign keys.

## 4. Exploration formulas and reference data

Ported modules:

- `normalize.blood` ← `normalization.ts`
- `scan_values.blood` ← `scanValueFormulas.ts`
- `bio_values.blood` / `exobio.blood` ← `exobiologyFormulas.ts` plus a genus estimator derived from `exobiologyEstimator.ts` / `exobiologySpeciesData.ts`
- `ranks.blood` ← `rankNames.ts`
- `regions.blood` + `data/RegionMapData.json` ← `galacticRegions.ts`

Parity checks against the TypeScript sources:

- Earthlike mapped first-discovery value `2022975`
- Terraformable HMC FSS value `244500`
- Water world FSS/DSS estimates `148500` / `741758`
- Bacterium Aurasus `1000000`
- Sol region `Inner Orion Spur`

The estimator currently covers genus-level Bacterium/Tussock/Stratum rules. Full species-level material/star-color matching from `exobiologySpeciesData.ts` is the remaining Phase 2 follow-on if Phase 3 needs exact estimator parity.

## 5. EDSM client

`http_tls.blood` isolates Blood HTTP/TLS. Production default is `allow_private_ips: false`. The VM DNS sinkhole (`www.edsm.net` → `198.18.128.2`) still needs the explicit test opt-in used by `main`.

`edsm_client.blood` implements:

- 1 req/s wait calculation
- retry on 429/502/503/504, max 3 attempts
- 5-minute memory cache helpers
- 24-hour SQLite cache via existing `edsm_cache` table
- spoiler-free flag on the client struct
- timeouts and response-size limits through the TLS wrapper

Stubbed HTTP tests cover URL/path matching and JSON parse. Live TLS remains unaudited.

## 6. EDAstro

Checked https://edastro.com/api-details.html on 2026-12-28.

Documented JSON endpoints used or preferred:

- `https://edastro.com/gec/json/combined` — GEC+GMP POI list, rate limit headers `ratelimit-limit: 100` / 15 minutes
- `https://edastro.com/api/starsystem?q={starsystem}` — system JSON

Live fetch of `/gec/json/combined` returned HTTP 200, `content-type: application/json`, 2,788 POIs, 6,266,325 bytes. A 3-entry sample is in `fixtures/gec_combined_sample.json`.

Galactic records pages are **not** listed as JSON/CSV on the API details page. Current Electron code scrapes `https://edastro.com/records/{slug}.html`. Phase 2 implements a narrow deterministic HTML scanner (`strip_tags` + labeled field walk, no regex) and tests it against a real Earth-like world HTML slice.

POI cache TTL target: 2 hours. Records cache TTL target: 7 days.

## Implemented files

- `journal.blood`, `engine.blood`, `paths.blood`
- `schema.blood`, `queries.blood`
- `normalize.blood`, `scan_values.blood`, `bio_values.blood`, `exobio.blood`, `ranks.blood`, `regions.blood`
- `http_tls.blood`, `edsm_client.blood`, `edastro.blood`
- `phase2_tests.blood`
- fixtures for the remaining journal events, GEC sample, and EDAstro HTML slice

## Phase 3 readiness

Ready to start native `pkg/ui` work on this VM for windowing experiments: headers and wgpu-native now link, and the UI process no longer exits immediately with code 2.

Still required before treating Linux UI as production-ready:

- Confirm a working Vulkan device on the target Linux hosts
- Keep headless `FakeShell` tests as the CI gate
- Linux file dialogs remain `Unsupported` in `ui.desktop`
- Charts, System Map drawing, and virtualized long lists still need Phase 3 UI work
- Full species-level exobiology estimator parity can land with the Explorer details panel

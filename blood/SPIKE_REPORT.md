# GalNetOps Blood Phase 1 Spike Report

Date: 2026-12-28  
Branch: `cursor/blood-phase1-spike-302b`  
Compiler: Blood `v0.0.25` (`blood 0.0.25 (store vintage #e480e909)`)  
Existing Electron/TypeScript sources were left intact. This spike lives entirely under `blood/`. `website/` was not modified.

## Toolchain pin and SHA-256 verification

Release: https://github.com/anomalyco/blood/releases/tag/v0.0.25  
Host: Linux x86_64

Commands:

```sh
curl -fsSL -o SHA256SUMS.txt \
  https://github.com/anomalyco/blood/releases/download/v0.0.25/SHA256SUMS.txt
curl -fL -o blood-0.0.25-linux-x86_64.tar.gz \
  https://github.com/anomalyco/blood/releases/download/v0.0.25/blood-0.0.25-linux-x86_64.tar.gz
sha256sum blood-0.0.25-linux-x86_64.tar.gz SHA256SUMS.txt
grep 'blood-0.0.25-linux-x86_64.tar.gz' SHA256SUMS.txt | sha256sum -c -
```

Exact verification result:

```
SHA256SUMS.txt entry:
0c5e90877eda2a174500dbe02f37b35b0c5e771a7e60919b3eb42cb517fd7e84  blood-0.0.25-linux-x86_64.tar.gz

Computed:
0c5e90877eda2a174500dbe02f37b35b0c5e771a7e60919b3eb42cb517fd7e84  blood-0.0.25-linux-x86_64.tar.gz
d7dd09e1e62810dd0f5e1f4718a248fb5ba74f5f84a6119ba427ac52635c12f9  SHA256SUMS.txt

sha256sum -c:
blood-0.0.25-linux-x86_64.tar.gz: OK
```

The computed archive hash matches both `SHA256SUMS.txt` and the GitHub release asset digest. The SHA-256 of `SHA256SUMS.txt` itself matches the release asset digest `d7dd09e1e62810dd0f5e1f4718a248fb5ba74f5f84a6119ba427ac52635c12f9`.

Installed to `$HOME/.local/blood` with `blood` and `std-store` kept together. Project pin: `toolchain: "0.0.25"` in `blood/package.blood`. Locked Blood packages resolve to commit `427981f4d5a53da52eaa1f70b75170bd23c2de46` (`refs/tags/v0.0.25`).

## Verification commands

Run from `blood/`:

```sh
blood check
# ok: check

blood test
# ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0

blood lint
# check passes; remaining items are advice/warnings (unwired spike exports, needless clones)

blood build galnetops.main -o /tmp/galnetops-spike
# ok

blood run galnetops.main
# GalNetOps Blood Phase 1 spike (Blood 0.0.25)
# EDSM Sol

blood build galnetops.ui_main -o /tmp/galnetops-ui
# ok: built galnetops.ui_main -> /tmp/galnetops-ui

timeout 3 /tmp/galnetops-ui
# ui linux: built without Wayland/XCB/xkbcommon headers; native window host unavailable
# exit 2
```

## Objective results

| # | Objective | Result |
|---|---|---|
| 1 | Journal JSON parsing (`std/json`) | **PASS** |
| 2 | Incremental file watching (`pkg/watch`) | **PASS** |
| 3 | Fresh SQLite (`sql.sqlite` / `bsqlite`) | **PASS** |
| 4 | HTTPS client (`pkg/http`) + HTML parser check | **PASS**, with environment and TLS caveats |
| 5 | Native UI (`pkg/ui`) | **PARTIAL**: headless tests and compile pass; native window blocked on this VM |

### 1. Journal JSON parsing — PASS

Fixtures under `blood/fixtures/` match the event shapes used by `src/main/services/journal-watcher/`:

- `Fileheader`, `LoadGame`, `FSDJump`, `FSSDiscoveryScan`, `Scan`, `SAAScanComplete`, `ScanOrganic`, `CodexEntry`, `NavRoute`
- Combined `sample.journal.jsonl`

`std.json.decode` maps those lines onto typed structs in `journal.blood`. Extra Elite fields are ignored by default (`deny_unknown_fields` is opt-in). Missing optional fields decode as `Option.None`. PascalCase journal keys (`Odyssey`, `StarSystem`, `SystemAddress`) work as Blood field names.

`NavRoute` without a `Route` array (the live journal event often only points at `NavRoute.json`) parses successfully.

### 2. Incremental file watching — PASS

`pkg/watch` watches a temp folder with inotify. The spike:

1. Creates `Journal.2026-12-01T180000.01.log`
2. Reads the initial line through `Tail`
3. Appends a `LoadGame` line
4. Waits for `Watch.next_batch`
5. Reads **only** the newly appended line
6. Confirms a second tail read returns no lines

A second test holds an incomplete trailing line until the newline arrives. Journal rotation/truncation resets the byte offset.

`Watch` is linear and must be closed on every path. `next_batch` needs `std.os.Libc`, so the package declares `ffi: Ffi {}`.

### 3. Fresh SQLite database — PASS

`schema.blood` creates a fresh schema for the seven GalNetOps tables:

- `systems`
- `bodies`
- `biologicals`
- `route_history`
- `codex_entries`
- `settings`
- `edsm_cache`

Later production columns (`all_bodies_found`, estimated values, `semi_major_axis`, extra signal counts, footfall flags, biological unique index) are included so Phase 2 does not start from migration 001.

Tests insert parsed fixtures into both `sql.sqlite.Memory` and a file-backed `sql.sqlite.Open` database, then query systems, bodies, biologicals, route history, codex, settings, and EDSM cache.

`bsqlite` is Blood's SQLite engine. `sql.sqlite.Open` enables WAL, `synchronous = NORMAL`, and foreign keys.

### 4. HTTPS client and HTML parser — PASS with caveats

Live request:

`https://www.edsm.net/api-v1/system?systemName=Sol&showInformation=1&showCoordinates=1`

Limits used:

- timeout: connect/headers/idle 10s, total 15s
- max response bytes: 64 KiB

The live test parsed `name == "Sol"` and coordinates. `blood run galnetops.main` printed `EDSM Sol`.

Independent confirmation with curl (HTTP/1.1, TLS verify ok):

```
HTTP/1.1 200
subject=CN = edsm.net
issuer=C = US, O = Google Trust Services, CN = WE1
body bytes=285
```

TLS / HTTP caveats for security review:

- Blood's own docs mark `pkg/tls`, `pkg/tls/io`, and `pkg/http/tls` as early pre-alpha and **unaudited**. Do not ship this stack as the production HTTPS client without a separate review.
- Default client policy refuses cleartext `http://` and non-global RFC 6890 addresses (`RequestError.PrivateAddress`).
- This VM resolves `www.edsm.net` to `198.18.128.2` (198.18.0.0/15 benchmarking range). Default `http.Client.Host` therefore failed with: `private address 198.18.128.2 for www.edsm.net is not allowed`.
- The live GET succeeded only after opting into `ClientFetchConfig { allow_private_ips: true }`. That opt-in is an environment workaround, not a production default.
- `ClientFetch` is single-hop HTTP/1.1 and dials IPv4 only. Redirects need `execute_with_redirects`.
- Certificate verification uses `std.sys.TlsRoots.Live`. curl independently verified the current EDSM/Cloudflare chain.
- Stub tests match the path **before** `?`. `on_get("/api-v1/system", ...)` works; including the query string does not.

HTML parser check for EDAstro galactic records:

- `pkg/html` **exists**, but it is an encoder/escaper (`decode_entities`, sealed `Html`/`Url`/`Attrs`). It has **no DOM query API**.
- `pkg/tree_sitter` can build a concrete syntax tree, but grammars must be prebuilt `.bstb` tables. v0.0.25 does not bundle an HTML grammar, and only the JavaScript external scanner is bundled.
- Current GalNetOps EDAstro scraping uses Cheerio (`src/main/services/edastro-records/`).

Best EDAstro approach for later phases:

1. Prefer a documented JSON/API source if EDAstro or EDSM already exposes the record fields.
2. Otherwise vendor or generate a Tree-sitter HTML `.bstb` table and query `table`/`a`/`h2` nodes.
3. A purpose-built scanner for the known EDAstro record-page shape is acceptable if Tree-sitter HTML tables are too heavy.
4. Do not use regex against raw HTML as the primary parser.

### 5. Native UI — PARTIAL

Scaffolded in `ui_app.blood`:

- Tabs: Explorer, Route History, Route Planner, Statistics, Codex, Settings
- Headless tests with `ui.Scene`, `ui.FakeShell`, and `ui.OutlineText`
- Route History uses `v.scroll` with 40 rows as a stand-in for long lists

Headless tests passed. `blood build galnetops.ui_main` succeeded. Opening a native window on this VM failed:

```
ui linux: built without Wayland/XCB/xkbcommon headers; native window host unavailable
exit 2
```

Linux system/GPU dependencies required by Blood `pkg/ui` (from `pkg/ui/README.md`):

| Requirement | This VM |
|---|---|
| Clang 19+ | **Missing** (Clang 18.1.3 present; UI still compiled) |
| Vulkan driver + `libvulkan` | Runtime `libvulkan.so.1` present; `libvulkan-dev` missing; no ICD files in `/usr/share/vulkan/icd.d`; `vulkaninfo` missing |
| `wgpu-native` v29 in `/usr/local` | **Missing** |
| Wayland development packages | runtime libs present; `libwayland-dev` **missing**; `WAYLAND_DISPLAY` unset |
| XCB development packages | `libxcb1-dev` present; `DISPLAY=:1` |
| xkbcommon, FreeType, HarfBuzz, Fontconfig development packages | runtime libs present; `-dev` packages **missing** |

Blood's UI README says a build without the development packages still supports headless tests. That matched this VM: tests passed, `ui.run` returned 2.

Known `pkg/ui` gaps and workarounds for GalNetOps:

| Gap | Workaround |
|---|---|
| Linux file dialogs (`ui.desktop` returns `Unsupported`) | Settings: typed path field plus a remembered journal folder. Optional later: `zenity`/`kdialog` helper process, not in-process GTK. |
| No chart kit for Statistics | Draw bars/lines with `v.canvas` (limit: 256 strokes / 128 triangles) or `v.tris` for larger meshes. Pre-aggregate stats in SQL. |
| System Map hierarchical/custom drawing | Use `v.canvas` for orbits/markers; keep body details in ordinary layout. Do not expect a scene-graph or 3D view in Phase 3. |
| Long-list scrolling | Use `v.list` / `ui.VList` virtualization for Route History, Codex, and body lists. `v.scroll` is enough only for short lists. |
| Linux: no horizontal scrolling | Keep tables vertical; wrap or truncate columns. |
| Linux: no screen reader support | Do not rely on a11y for the Linux MVP. |
| Linux Wayland: no input method | Prefer X11/XCB on Linux until IME lands, or accept ASCII-only fields. |
| Triangle edges not antialiased | Keep System Map markers simple; avoid thin diagonal strokes. |

## Compiler / stdlib gotchas in v0.0.25

- `region` is a keyword. A local named `region` must be written `r#region`.
- `dbg(x)` moves non-`Copy` values. Clone first if the value is still needed.
- `std.sys.Host` already includes `Clock.Live`. Providing both is `ambiguous_provider`.
- `sql.exec` returns `i64`. Discard it with `let _ = ...` when it is the last expression.
- `try expr` accepts exactly one error type. Multi-error functions need `catch` or a narrower helper.
- Tests that touch the real filesystem need `provide { std.sys.Host }`. Fixture reads are relative to the package directory.
- `blood test` may print `native link inputs could not be proved` after UI/FFI deps; tests still ran.
- Direct dependencies cannot also appear as `Grant` targets. Transitive grants are required (`bsqlite`, `tls`, `tls.io`, `schedule`, `walk`).
- `pkg add` refuses to write capability grants until the printed `Dep`/`Grant` lines are accepted.
- Integer literals need a type when the slot is ambiguous (`12345` in SQL interpolation).
- Linear values (`Watch`, `TempDir`) must be consumed on every exit, including `?` paths. `defer close(move x)` worked in tests.

## Phase 2 recommendation (Core Engine)

Proceed with a pure-Blood core engine. The spike showed that journal decode, incremental tailing, SQLite ingest, and EDSM JSON fetch are all practical on `v0.0.25`.

Suggested Phase 2 scope:

1. Full journal event coverage used by the current watcher, including `NavRoute.json`, `FSSBodySignals` / `SAASignalsFound`, and backfill of historical `Journal.*.log` files.
2. Fresh SQLite schema as in this spike, then the same ingest rules as `DatabaseService` (upsert system/body, scan values, bio progress, codex uniqueness).
3. Keep EDSM behind timeouts, size limits, cache TTL, and the default private-IP deny. Treat Blood TLS as unaudited; isolate it behind a narrow client module.
4. Defer EDAstro HTML until a parser is chosen. Do not block the core engine on galactic records.
5. Keep the Electron app as the reference implementation until the Blood engine can replay the same journals to the same tables.

## Phase 3 recommendation (Native `pkg/ui`)

Proceed, but treat Linux packaging as a first-class task.

1. Require Clang 19+, `wgpu-native` v29, Vulkan ICD, and the Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig development packages before judging native window quality.
2. Keep headless `FakeShell` tests as the CI gate; native window launch is environment-dependent.
3. Build Explorer around `v.canvas` plus a details panel, not a web-style DOM.
4. Build Statistics from SQL aggregates plus simple canvas charts.
5. Use virtual lists for Route History and Codex.
6. Replace Linux file dialogs with a path field until `ui.desktop` grows a Linux backend.
7. Do not start Phase 3 until Phase 2 can feed the UI from the fresh SQLite database.

## Layout

```
blood/
  package.blood          # Blood 0.0.25 pin and deps
  package.lock
  journal.blood          # typed journal decode
  tail.blood             # incremental journal reader
  schema.blood           # fresh SQLite schema + ingest
  edsm.blood             # HTTPS client + HTML status
  ui_app.blood           # pkg/ui shell
  fixtures/              # sample Elite journal events
  SPIKE_REPORT.md
```

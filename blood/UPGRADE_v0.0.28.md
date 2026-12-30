# GalNetOps Blood upgrade to v0.0.28

Date: 2026-12-30  
Branch: `blood`  
Compiler: Blood `v0.0.28` (`blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)`)  
Release: https://github.com/anomalyco/blood/releases/tag/v0.0.28

The workspace pin moved from `v0.0.25` to `v0.0.28`. Locked Blood packages resolve to commit `c3b7430d145ebedb7248e0b92a86780d14c8c211` (`refs/tags/v0.0.28`). Historical Phase 1–6 reports keep the compiler and SHA-256 records from the original `v0.0.25` work.

## Toolchain verification

```
6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  blood-0.0.28-linux-x86_64.tar.gz
```

Linux UI build used Clang 19, wgpu-native v29.0.1.1 in `/usr/local`, and the Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig development packages.

## Notable v0.0.26–v0.0.28 adaptations

- Root `Grant` entries now require `source: .Blood`.
- `sql.sqlite` / `bsqlite` gained `.Random`; `sql.sqlite.Open` and `Memory` require `std.sys.Random`.
- Direct package references must be declared: `ui.tokens` is now a direct dep.
- `http.ClientFetch` requires `tls.Tls`. Live HTTPS now provides `tls.awslc.Sys` and `tls.awslc.Live` (AWS-LC replacing OpenSSL).
- Binary entries with `needs` must be `main`. The window-only shell is `galnetops.ui_main.main`, and `blood build galnetops.ui_main` resolves to that entry. Program entries `provide` `ui.WindowHost`.

## Verification

```sh
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=68 executed=68 passed=68 failed=0 skipped=0 refused=0

blood build galnetops.ui_main -o /tmp/galnetops-ui-v0.0.28
# ok: built galnetops.ui_main.main -> /tmp/galnetops-ui-v0.0.28
```

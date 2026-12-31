# GalNetOps Blood upgrade to v0.0.29

Date: 2026-12-31  
Branch: `blood`  
Compiler: Blood `v0.0.29` (`blood 0.0.29 (#60aab0c7, store vintage #0a10e4f8)`)  
Release: https://github.com/anomalyco/blood/releases/tag/v0.0.29

The workspace pin moved from `v0.0.28` to `v0.0.29`. Locked Blood packages resolve to commit `e81cbcb1b714fe58b5f7105029795fb684385674` (`refs/tags/v0.0.29`). Historical Phase 1–6 reports and `UPGRADE_v0.0.28.md` keep the compiler records from those earlier pins. Celestial images, IBM Plex fonts, and Tabler Icons were left unchanged.

## Toolchain verification

```
9b79537d6096747979ea1d63d92a14aacd4a041ab8e1b4c6e8e74329ab421083  blood-0.0.29-linux-x86_64.tar.gz
```

## Notable v0.0.29 adaptations

- Rebuilt local stores with `blood load .` after the cache/form/catalog format bump.
- `watch.Watch.open`, `close`, and `attach` now require `std.os.Libc`; the journal-watch test already provides `std.os.Libc`.
- `blood rewrite --to 0.0.29 --from 0.0.28` reported those watch notes and made no automatic source edits.
- No `@sealed`, `impl` visibility, or consolidated-API call sites in GalNetOps needed source changes.

## Verification

```sh
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=73 executed=73 passed=73 failed=0 skipped=0 refused=0

blood build galnetops.ui_main -o /tmp/galnetops-ui-v0.0.29
# ok: built galnetops.ui_main.main -> /tmp/galnetops-ui-v0.0.29
```

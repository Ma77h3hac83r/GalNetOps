# GalNetOps Blood upgrade to v0.0.30

Date: 2027-01-01  
Branch: `blood`  
Compiler: Blood `v0.0.30` (`blood 0.0.30 (#b47e811c, store vintage #0a10e4f8)`)  
Release: https://github.com/anomalyco/blood/releases/tag/v0.0.30

The workspace pin moved from `v0.0.29` to `v0.0.30`. Locked Blood packages resolve to commit `c28f09053cb2fdabfd3bd6ee6aa8222ad3614309` (`refs/tags/v0.0.30`). Historical Phase 1–6 reports and earlier `UPGRADE_v0.0.*.md` notes keep the compiler records from those earlier pins. Celestial images, IBM Plex fonts, and Tabler Icons were left unchanged.

## Toolchain verification

```
634709a5df3dcea0b6922ad6d48c426cfe92987f1457c4a13e678ab4915cf1ab  blood-0.0.30-linux-x86_64.tar.gz
7746e7df2d132303e6f170b25d3f9be24db274abfa9dc05f87a4b2a19cd5f71f  SHA256SUMS.txt
```

## Notable v0.0.30 adaptations

- Public `std/` and `pkg/` signatures are unchanged (`api-diff`: 0 removed, 0 changed, 0 added).
- `blood rewrite --to 0.0.30 --from 0.0.29` reported 0 automatic source edits; `releases/migrations/to-0.0.30.blood` carries no rename rules.
- Stricter ownership (rebinding a lent local while an inline slot borrow is live, and `view buf<T>` escaping a lent local) produced no GalNetOps diagnostics. `blood check` passed from both `blood/` and the repository root without source rewrites.
- This host is Linux x86_64, so the new non-Windows AArch64 Clang 18+ floor did not apply. Builds used `BLOOD_CC=clang-19`.
- GalNetOps does not compile `pkg/grammar` tag-dispatch tables, so the new cumulative `ERR_LIMIT` caps did not apply.

## Verification

```sh
blood check
# ok: check

blood test --all-reaching
# note: test verdict cache disabled for blood: native link inputs could not be proved
# ok listed=0 picked=73 executed=73 passed=73 failed=0 skipped=0 refused=0

blood build galnetops.ui_main -o /tmp/galnetops-ui-v0.0.30
# ok: built galnetops.ui_main.main -> /tmp/galnetops-ui-v0.0.30
```

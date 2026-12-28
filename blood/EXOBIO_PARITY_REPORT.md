# Exobiology estimator parity

Blood `v0.0.25` port of the GalNetOps exobiology species table and matching engine, plus reconciliation of the 93 open `Exobiology estimator mismatch` issues. Electron sources and `website/` were not modified. GitHub issues were not closed.

## Coverage

| Item | Count |
|---|---|
| Genera in `blood/data/exobiology_species.json` | 22 |
| Species | 121 |
| Genera estimated from body rules | 16 |
| Star-class color entries | 708 |
| Surface-material color entries | 134 |
| Distinct variant colors | 24 |

The 16 estimated genera are Aleoida, Bacterium, Cactoida, Clypeus, Concha, Electricae, Fonticulua, Frutexa, Fumerola, Fungoida, Osseus, Recepta, Sinuous Tuber, Stratum, Tubus, and Tussock.

Thargoid, Amphora Plant, Anemone, Bark Mound, Brain Tree, and Crystalline Shard stay in the species table for values and sample distances. They remain outside body estimation, matching the TypeScript estimator skip list. None of the 93 issues scanned those genera.

## Rule corrections applied in Blood

These corrections are validated by the issue set or by the species data itself. They are not silent guesses.

1. **Sample distance is not star distance.** TypeScript `buildEstimatorGenusRules` falls back to `minDistance` (metres between Codex samples) when `bodyDistance` is absent, then compares that number with light-seconds. Blood uses `body_distance` only. This is why many Bacterium, Stratum, Tubus, and Fonticulua scans closer than 500 Ls were reported as `Not estimated`.
2. **Journal atmosphere tokens.** `CarbonDioxide`, `CarbonDioxideRich`, `SulphurDioxide`, and `ArgonRich` normalize to the wiki atmosphere names.
3. **Tussock on high metal content worlds.** Issues 39, 41, 59, 62, 79, 107, and 109 scanned Tussock Divisa, Cultro, Ignis, or Albata on `high_metal_content_world`. Those species now accept Rocky Body and High Metal Content Body.
4. **Electricae estimation.** Issue 49 scanned Electricae Pluma on an icy Argon body around an A star. Electricae is estimated from its body rules.
5. **Localized variant aliases.** German journal colors missing from the TypeScript alias table are mapped: Blaugrün→teal, Pfirsichfarben→peach, Kobalt→cobalt, Aquamarin→aquamarine, Maulbeerfarben→mulberry, Weinrot→maroon, Graugrün→sage. German Sinuous Tuber names such as `Prasinum-Windenknollen` map to the English species.
6. **Material colors without Scan materials.** When materials are absent, a material-colored species keeps every documented material color instead of inheriting a star-class color from another Bacterium species.

Star-class color maps were left unchanged. Most remaining color disagreements are on moons or bodies whose designation includes a parent letter (`A 2 b`, `B 6`). Those reports record the main star class, while variant color follows the parent star.

## Issues resolved

92 issues. Scanned species are estimated after the corrections above. Ready for closing references on PR #115 after merge:

Closes #19, Closes #20, Closes #21, Closes #22, Closes #23, Closes #24, Closes #25, Closes #26, Closes #27, Closes #28, Closes #29, Closes #30, Closes #31, Closes #33, Closes #34, Closes #35, Closes #36, Closes #37, Closes #38, Closes #39, Closes #40, Closes #41, Closes #42, Closes #43, Closes #44, Closes #45, Closes #46, Closes #47, Closes #48, Closes #49, Closes #50, Closes #51, Closes #52, Closes #53, Closes #54, Closes #55, Closes #56, Closes #57, Closes #58, Closes #59, Closes #60, Closes #61, Closes #62, Closes #63, Closes #64, Closes #65, Closes #66, Closes #67, Closes #68, Closes #69, Closes #70, Closes #71, Closes #72, Closes #73, Closes #74, Closes #75, Closes #76, Closes #77, Closes #78, Closes #79, Closes #80, Closes #81, Closes #82, Closes #83, Closes #84, Closes #85, Closes #86, Closes #87, Closes #88, Closes #89, Closes #90, Closes #91, Closes #92, Closes #93, Closes #95, Closes #97, Closes #98, Closes #99, Closes #100, Closes #101, Closes #102, Closes #103, Closes #104, Closes #105, Closes #106, Closes #107, Closes #108, Closes #109, Closes #110, Closes #111, Closes #112, Closes #113

Issue numbers present in the upload: 19–31, 33–93, 95, 97–114. Numbers 32, 94, and 96 are absent from the upload.

## Issues flagged

| Issue | Reason |
|---|---|
| #114 | Scanned `Roseum-Windenknollen` and `Prasinum-Windenknollen` on `high_metal_content_world` with `CarbonDioxideRich`, gravity 1.21 g, and `major rocky magma volcanism`. Sinuous Tuber rules require no atmosphere, and Roseus requires silicate magma volcanism. The report contradicts those rules, so the atmosphere and volcanism requirements were not loosened. |

No duplicate issue numbers were present. No malformed issue bodies were present.

## Verification

```
$ blood check
ok: check
```

```
$ blood test --all-reaching
note: test verdict cache disabled for .: native link inputs could not be proved
ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0
```

Regression coverage lives in `blood/exobio_tests.blood` and `blood/fixtures/exobio_issues.json`. The issue test requires every non-flagged scanned species to appear in the estimate, and checks variant color when the body designation is a primary-orbit number.

# Acceptance Tests and Traceability

**Model:** `differential-cell-sorting` v1.0

Tests are **proposed**, not executed. Quantitative thresholds and replicate counts must be selected before formal acceptance; don't present qualitative expectations as guaranteed on every stochastic seed.

## 1. Structural checks

| Test ID | Requirements | Check | Status |
|---|---|---|---|
| TEST-001 | CELL-001, CELL-002, ENV-001 | Only expected types mapped with IDs 1, 2, 0 | Not run |
| TEST-002 | INT-001, RULE-001–003 | Verify three cell-cell contact energies (2, 11, 16) | Not run |
| TEST-003 | INT-002, RULE-004–005 | Verify equal cell–medium energies (16,16) | Not run |
| TEST-004 | BEH-002, RULE-008–009 | Check target volume 25 and λ=2 for both populations | Not run |
| TEST-005 | Initial conditions | Check initial cells occupy approximately circular region | Not run |

## 2. Dynamic checks

| Test ID | Requirements | Check | Status |
|---|---|---|---|
| TEST-006 | RULE-010, VAL-002 | Total number of cells remains constant | Not run |
| TEST-007 | RULE-011, VAL-003 | Each cell's type stays unchanged | Not run |
| TEST-008 | RULE-008–009, VAL-004 | Compare cell volumes with target; define tolerance/summary | Not run |
| TEST-009 | RULE-001–003, VAL-001, OBS-001/002 | Measure segregation/aggregate statistics across seeds; define success threshold | Not run; metrics missing |
| TEST-010 | RULE-006–007, OBS-003 | MSD at recorded initial configuration is zero; subsequent values finite and nonnegative | Not run |

## 3. Numerical and reproducibility checks

| Test ID | Check | Status |
|---|---|---|
| TEST-011 | Fixed configuration/seed reproduces results in a pinned CC3D environment | Not run |
| TEST-012 | Compare behavior across multiple seeds; report distributions, not only one trajectory | Not run |
| TEST-013 | Check sensitivity to lattice resolution and numerical settings before physical conclusions | Not run |

## 4. Coverage gaps / decisions

- **OBS-001/002:** Implement segregation and cluster summary measurements.
- **OBS-004:** Add volume/shape summary recording if required.
- **Physical calibration:** Define length/pixel and time/MCS only if supported by data.
- **Stochastic acceptance:** Define replicate count and statistical success criteria for VAL-001.
- **Persistence:** Console outputs in the uploaded custom steppable are not a durable analysis dataset.

## 5. Definition of done

- Every `RULE-*` has a documented implementation mapping or is explicitly identified as unsupported.
- Every `OBS-*` has a collection or calculation plan and a status.
- All tests have recorded results, software version, random seeds, and configuration identifier.
- Any deviations between mathematical representation and biological meaning are documented.

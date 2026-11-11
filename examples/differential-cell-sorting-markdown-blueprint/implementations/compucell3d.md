# Implementation Mapping: CompuCell3D

- **Biological blueprint:** [`../biology.md`](../biology.md), version 1.0
- **Mathematical realization:** [`../mathematics.md`](../mathematics.md)
- **Source:** Uploaded `cellsort_2D(1).xml`, `cellsort_2D(1).py`, `cellsort_2DSteppables(1).py`
- **Status:** Mapping of supplied reference project; this file is not runnable code.

## 1. Potts and simulation parameters

| Parameter | Source value |
|---|---:|
| Dimensions | `100 × 100 × 1` |
| Steps | `100000` MCS |
| Temperature | `10` |
| Anneal | `10` |
| Flip2DimRatio | `1` |
| Potts NeighborOrder | `2` |
| RNG | `Legacy` |
| RandomSeed | `3` |
| Boundary conditions | Not explicitly specified; CC3D default |

Physical length per pixel and physical time per MCS are not calibrated.

## 2. Actor mapping

| Biology ID | CC3D TypeName | TypeId |
|---|---|---:|
| ENV-001 | Medium | 0 |
| CELL-001 | Condensing | 1 |
| CELL-002 | NonCondensing | 2 |

**Components:** `CellType`, `CenterOfMass`.

## 3. Interaction mapping

### INT-001 / RULE-001–003 — Adhesion

**Mechanism:** `Contact` plugin, `NeighborOrder=2`.

| Type 1 | Type 2 | Energy J |
|---|---|---:|
| Condensing | Condensing | 2 |
| Condensing | NonCondensing | 11 |
| NonCondensing | NonCondensing | 16 |

### INT-002 / RULE-004–005 — Medium contacts

| Type 1 | Type 2 | Energy J |
|---|---|---:|
| Medium | Medium | 0 |
| Condensing | Medium | 16 |
| NonCondensing | Medium | 16 |

These are **interface energy coefficients**, not directly measured molecular binding strengths.

## 4. Behavior mapping

| Biology references | CC3D mechanism | Parameters |
|---|---|---|
| BEH-001 / RULE-006–007 | Potts stochastic cell-copy dynamics | Temperature 10 |
| BEH-002 / RULE-008–009 | Volume plugin | TargetVolume 25, LambdaVolume 2.0 |
| BEH-003 / RULE-010–011 | No proliferation/death/type-change logic configured | No active growth steppable |

The XML includes a commented-out `GrowthSteppable` block; it is **not active**.

## 5. Initialization

**Mechanism:** `BlobInitializer`

| Property | Value |
|---|---|
| Center | `(50,50,0)` |
| Radius | `40` |
| Gap | `0` |
| Width | `5` |
| Types | `Condensing,NonCondensing` |

Actual counts, fractions, and placements depend on initialization and RNG; they are not separately specified.

## 6. Observable mapping

| Observable | Reference implementation | Status |
|---|---|---|
| OBS-001: Segregation | No custom segregation metric | Not implemented |
| OBS-002: Aggregation | No custom cluster metric | Not implemented |
| OBS-003: Displacement | `cellsort_2DSteppable.step` | Implemented: printed MSD and `MSD/mcs` |
| OBS-004: Morphology | Cell state accessible via CC3D; no custom summary | Not implemented as aggregate output |

**Custom Python steppable** (`frequency=1`):

1. `start()`: capture each cell's initial `(xCOM, yCOM, zCOM)` by ID.
2. `step(mcs)`: compute mean squared displacement from those positions, print MSD and (for `mcs>0`) MSD/mcs.
3. Print wall-clock runtime for that Python `step()` body.

The console label `D ~ MSD/mcs` is **not a physically calibrated diffusion coefficient**. The XML also activates CC3D's `CellDiffusionXYZ` steppable, separate from the custom Python calculation.

## 7. Execution wiring

- Main Python entry: imports `CompuCellSetup` and `cellsort_2DSteppable`.
- Registers `cellsort_2DSteppable(frequency=1)` and calls `CompuCellSetup.run()`.
- Required plugins/steppables: `Volume`, `CellType`, `CenterOfMass`, `Contact`, `BlobInitializer`, `CellDiffusionXYZ`, custom Python steppable.

## 8. Constraints, fidelity, and open questions

- Biological RULE-001–011 map to configured mechanisms; expected collective sorting requires testing, not just configuration inspection.
- Type-specific physical size, actual cell counts, output persistence, and experimental calibration have not been specified.
- The blueprint should not silently modify biological rules to fit CC3D features. Record unsupported requirements separately if the model evolves.

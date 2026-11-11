# Implementation Mapping: Tissue Forge

- **Biological blueprint:** [`../biology.md`](../biology.md), v1.0
- **Platform:** Tissue Forge (off-lattice, particle-based)
- **Status:** Proposed, not coded or validated
- **Objective:** Reproduce *qualitative differential sorting*; **not** exact CC3D/CPM dynamics.
- **Mathematical caveat:** [`../mathematics.md`](../mathematics.md) formulates the reference Cellular Potts model and is **not** a Tissue Forge governing-equation specification.

## 1. Domain and representation

- **Cell representation:** One particle per cell (minimal model); unlike CC3D, cells are not deformable pixel domains.
- **Space:** Effective 2D: x/y extent nominally 100 × 100 simulation units, with particle centers confined to one z-plane inside a thin 3D domain. Choose and verify an actual planar-confinement method.
- **Boundaries:** Explicit nonperiodic boundaries in x/y, identical for both types; boundary behavior TBD.
- **Dynamics:** Overdamped particle motion, optional random force.
- **Time:** Integration `dt`, total duration and sampling interval TBD, based on stability and convergence. **No direct MCS-to-time conversion.**

## 2. Actor mapping

| Biology ID | Tissue Forge mapping | Description |
|---|---|---|
| CELL-001 | Particle type `Condensing` | More strongly self-adhesive |
| CELL-002 | Particle type `NonCondensing` | Less strongly self-adhesive |
| ENV-001 | Unoccupied domain / boundaries | No explicit Medium particles |

- Per-cell information: persistent particle ID, type, position, radius, velocity, and mobility/mass parameter.
- **Radius:** Same for both types. Illustrative initial guess `r=2.5` simulation units; this does **not** mean equal area to CC3D target volume 25 pixels and must be calibrated.
- **Fields, fibers, chemical species:** None defined.

## 3. Interactions

### INT-001 — Differential cell-cell adhesion (RULE-001–003)

- **Mechanism:** Pair potentials (`tf.Potential.morse`), bound to pairs of particle types using `tf.bind.types`.
- **Design requirement:** Condensing–Condensing effective adhesion > Condensing–NonCondensing > NonCondensing–NonCondensing.

| Pair | Potential | Illustrative relative well-depth parameter |
|---|---|---:|
| Condensing–Condensing | `P_CC` | `d_CC = 3` |
| Condensing–NonCondensing | `P_CN` | `d_CN = 1` |
| NonCondensing–NonCondensing | `P_NN` | `d_NN = 0.3` |

These numbers are **illustrative and uncalibrated**. They are **not** derived by converting CC3D contact energies (2, 11, 16). Potential range, width, equilibrium separation, and repulsive core must be chosen to match particle size and permit rearrangement. Confirm the selected potential conventions and actual collective behavior; pairwise attraction ordering alone does not guarantee segregation.

```text
Create Condensing and NonCondensing particle types
Create attractive/repulsive potentials P_CC, P_CN, P_NN
Bind P_CC to (Condensing, Condensing)
Bind P_CN to (Condensing, NonCondensing)
Bind P_NN to (NonCondensing, NonCondensing)
Do not create permanent cross-cell bonds
```

### INT-002 — Cell–environment interfaces (RULE-004–005)

- Treat empty space and boundaries identically for both types.
- **Limitation:** No direct analog of explicit CC3D Medium or cell–Medium interfacial energies (`J=16` for both cell types). Boundary interactions cannot reproduce all surface-energy effects.

## 4. Behaviors

| Rule(s) | Tissue Forge mechanism | Fidelity |
|---|---|---|
| RULE-006–007: rearrangement | Overdamped movement from pair forces, with optional `tf.Force.random` | Position changes yes; **shape changes unsupported** in one-particle model |
| RULE-008–009: characteristic size | Fixed radius and excluded-volume repulsion | Approximation: **not** a deformable target-volume penalty |
| RULE-010: no division/death | Do not add or remove particles | Direct |
| RULE-011: no differentiation | Do not change particle type | Direct |

**Higher-fidelity option:** Use multiple subcellular particles per cell, bonded/associated by persistent cell ID, with additional cell-level area/shape controls. This is custom modeling and is **not** part of this minimal mapping.

## 5. Initialization

- Place a mixed population in an approximately circular patch centered at `(50,50)` with radius `40` simulation units.
- Choose counts and Condensing/NonCondensing fractions explicitly; the biological blueprint does not fix them.
- Initialize with minimal overlap, optionally relax before data collection.
- Record each particle ID, type, and initial position for displacement calculations.
- Record RNG seeds and simulation configuration. `seed=3` can label an experiment but will **not** duplicate CC3D's Legacy random sequence.

## 6. Numerical parameters

| Parameter | Initial policy |
|---|---|
| Dynamics | Overdamped |
| `dt` / duration / output cadence | TBD via convergence and desired sorting progress |
| Particle radius | Same for both; tentative 2.5 units |
| Mass / mobility | Same for both; TBD |
| Potentials | Morse attraction plus suitable short-range repulsion |
| Well-depth ordering | `d_CC > d_CN > d_NN`; illustrative `3 > 1 > 0.3` |
| Potential range / cutoff | TBD based on particle diameter |
| Random force | Optional; magnitude and sampling TBD |
| Z confinement | Required; method to verify |
| Boundaries | Nonperiodic x/y; explicit settings TBD |
| Cell counts / composition | TBD; match measured CC3D initial conditions if comparing |

**Do not directly reuse** CC3D Potts `Temperature=10`, `TargetVolume=25`, `LambdaVolume=2`, contact `J`, `Anneal=10`, `NeighborOrder=2`, or 100,000 MCS as Tissue Forge settings.

## 7. Observables

| ID | Tissue Forge implementation | Status |
|---|---|---|
| OBS-001 — Segregation | Local mixing / cross-type neighbor fractions | To implement |
| OBS-002 — Aggregation | Connected clusters using stated distance threshold | To implement |
| OBS-003 — Displacement | `MSD(t) = mean_i |r_i(t)-r_i(0)|²` using persistent IDs | To implement |
| OBS-004 — Morphology | Radius and packing only; true cell shape unsupported | Partial |

Write numerical time, cell ID/type/position, metrics, parameters, and RNG seed. `MSD/t` in simulation time is not directly comparable to CC3D `MSD/MCS`.

## 8. Validation and traceability

| Requirement | Check |
|---|---|
| VAL-001 / RULE-001–003 | Measure aggregation/segregation across seeds versus equal-adhesion control |
| VAL-002 / RULE-010 | Constant particle count |
| VAL-003 / RULE-011 | Constant type for each particle ID |
| VAL-004 / RULE-008–009 | Fixed radius / acceptable overlaps; **not equivalent to cell-area variation** |
| RULE-006–007 / OBS-003 | Finite nonnegative MSD; observable cell movement |
| Numerical confidence | Sensitivity to timestep, potential widths/cutoffs, noise, boundaries and initialization |

See [`../validation/acceptance-tests.md`](../validation/acceptance-tests.md). The original contact-energy/volume/lattice tests are **CC3D-specific** and must not be asserted as Tissue Forge tests.

## 9. Known deviations from CC3D

1. Extended deformable CPM cells → fixed-radius particle cells.
2. Contact/interface energies → distance-dependent pair potentials.
3. Volume penalty → fixed radius plus repulsion.
4. Metropolis lattice updates → integrated particle dynamics.
5. Explicit Medium → unoccupied space/boundary interactions.
6. CPM MCS/temperature → independently selected timestep/noise.
7. Cell shape variability → absent until adopting a subcellular model.

**Acceptance level:** Similarity of biological sorting outcomes only, assessed using shared quantitative observables across independent seeds; **not** physical or mathematical equivalence.

## 10. Platform references

- [Official Tissue Forge cell-sorting example](https://tissue-forge-documentation.readthedocs.io/en/v0.0.0/examples/notebooks/cell_sorting.html)
- [Potentials](https://tissue-forge-documentation.readthedocs.io/en/latest/potentials.html)
- [Binding potentials to particle types](https://tissue-forge-documentation.readthedocs.io/en/v0.1.0/binding.html)
- [Boundary conditions](https://tissue-forge-documentation.readthedocs.io/en/latest/boundary.html)
- [Python API](https://tissue-forge-python-api-documentation.readthedocs.io/en/stable/api_reference.html)

> Check API and planar-confinement details against the installed Tissue Forge version before generating executable code.

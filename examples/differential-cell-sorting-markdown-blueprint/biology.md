# Biological Model: Differential Cell Sorting

- **Model ID:** `differential-cell-sorting`
- **Version:** 1.0
- **Status:** Abstract/illustrative biological model; not experimentally calibrated

## 1. Scope

- **Objective:** Describe sorting of two initially intermixed cell populations driven by different effective adhesion affinities.
- **System:** Generic cells in a 2D region surrounded by unoccupied extracellular space.
- **Expected behavior:** Condensing cells tend to collect into more cohesive aggregates; morphology emerges from local interactions.
- **Out of scope:** Growth, division, death, differentiation, chemotaxis, secreted factors, and immune responses.
- **Physical units:** Not specified; the biological description does not prescribe a numerical lattice or clock.

## 2. Actors

### CELL-001 — Condensing cell

- **Kind:** Cell
- **Properties:** Identity, type, position, size, shape
- **Characteristics:** Favorable homotypic adhesion
- **Phenotypic transitions:** None

### CELL-002 — NonCondensing cell

- **Kind:** Cell
- **Properties:** Identity, type, position, size, shape
- **Characteristics:** Weaker homotypic adhesion than CELL-001
- **Phenotypic transitions:** None

### ENV-001 — Extracellular space

- **Kind:** Environment (unoccupied region)
- **Properties:** Occupied/unoccupied spatial extent
- **Active biology:** None

### Chemical fields / fibers / ECM agents

- **None defined.** No biochemical reaction-diffusion rules are included.

## 3. Interactions

### INT-001 — Differential cell-cell adhesion

- **Participants:** CELL-001 ↔ CELL-001, CELL-001 ↔ CELL-002, CELL-002 ↔ CELL-002
- **RULE-001:** Effective homotypic adhesion among CELL-001 is stronger than homotypic adhesion among CELL-002.
- **RULE-002:** Effective heterotypic adhesion is intermediate between those two homotypic cases.
- **RULE-003:** Adhesive interactions influence cell rearrangement and collective aggregation.

### INT-002 — Cell–environment interface

- **Participants:** CELL-001 ↔ ENV-001; CELL-002 ↔ ENV-001
- **RULE-004:** Both cell populations form interfaces with the extracellular space.
- **RULE-005:** Neither cell type is assigned a distinct intrinsic affinity for the extracellular space in this simplified model.

## 4. Behaviors

### BEH-001 — Cell rearrangement

- **Applies to:** CELL-001, CELL-002
- **RULE-006:** Cells may change position and shape over time.
- **RULE-007:** Cell rearrangements are influenced by adhesive interactions; there is no prescribed migration direction.

### BEH-002 — Characteristic size maintenance

- **Applies to:** CELL-001, CELL-002
- **RULE-008:** Cells tend to maintain a characteristic size.
- **RULE-009:** Deviations from that characteristic size are disfavored.
- **Biological target size:** Not specified; shared across cell populations in the reference model.

### BEH-003 — Cell type and population conservation

- **Applies to:** CELL-001, CELL-002
- **RULE-010:** Cells do not proliferate or die.
- **RULE-011:** Cells retain their original type; there is no differentiation.

## 5. Initial Conditions

- **Population:** Mixed CELL-001 and CELL-002 cells.
- **Placement:** Initially occupy an approximately circular 2D region.
- **Exterior:** ENV-001.
- **Population counts, proportions, exact positions:** Not biologically specified; implementation supplies these.

## 6. Observables

- **OBS-001 — Segregation:** Degree of spatial separation between CELL-001 and CELL-002.
- **OBS-002 — Aggregation:** Number and size of cohesive CELL-001 aggregates.
- **OBS-003 — Displacement:** Change in individual cell positions relative to initialization.
- **OBS-004 — Morphology:** Cell sizes and shapes over time.

## 7. Biological Acceptance Expectations

- **VAL-001:** CELL-001 exhibits a tendency to aggregate under the selected adhesion assumptions.
- **VAL-002:** Cell counts are conserved (no growth/division/death).
- **VAL-003:** All cells preserve original type.
- **VAL-004:** Cell sizes remain near the implementation's chosen characteristic size, within stochastic fluctuations.

## 8. Assumptions and Open Decisions

- Effective adhesion is represented phenomenologically; no explicit adhesion proteins are modeled.
- Stronger adhesion is a qualitative claim; its mapping to energy/force coefficients requires a mathematical and implementation choice.
- No experimental data are provided to calibrate magnitude, physical space, or physical time.
- Biological scope and expectations are authoritative; numerical parameters are not specified here.

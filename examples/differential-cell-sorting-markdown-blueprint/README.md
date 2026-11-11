# Differential Cell Sorting — Model Blueprint

A biology-first, implementation-independent specification of differential cell sorting, with a mapping to the supplied CompuCell3D implementation.

## Files

- [`biology.md`](biology.md) — authoritative description of actors, interactions, behaviors, assumptions, and expected outcomes.
- [`mathematics.md`](mathematics.md) — optional mathematical realization (CPM, with limits of portability).
- [`implementations/compucell3d.md`](implementations/compucell3d.md) — mapping to the uploaded CC3D XML/Python project, including numerical parameters.
- [`validation/acceptance-tests.md`](validation/acceptance-tests.md) — checkable requirements, tests, and coverage tracking.

## Workflow

1. Review or change **biology.md** first. Stable IDs (`CELL`, `ENV`, `INT`, `BEH`, `RULE`, `OBS`, `VAL`) provide traceability.
2. Choose or revise a mathematical realization in **mathematics.md** when needed.
3. Update a platform mapping in **implementations/** without changing biological requirements to accommodate the software.
4. Implement/test mapped rules, and update the evidence/results in **validation/**.

**Status:** Blueprint extracted from the supplied `cellsort_2D` XML, launcher, and Python steppable. It is not a claim of experimental validation, nor a runnable CC3D project. The supplied source files are intentionally not duplicated in this package.

**Conventions:** `Not specified` means the biology does not establish a value; `Not implemented` means the reference CC3D steppable does not calculate the stated metric. IDs should remain stable across revisions. Proposed biological tendencies are not necessarily guaranteed by individual simulation runs.

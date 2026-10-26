# Design principles

These are the current working principles. They are stronger than implementation preferences, but remain subject to review through ADRs.

## Agreed working principles

### Biology first, engine second

The source model describes actors, relationships, mechanisms, and intent. It must not be a disguised registration file for one simulator.

### Separate meaning, mathematics, and realization

Each mechanism should distinguish its biological interpretation, formal law or state transition, and backend realization. Different realizations must not be called equivalent without evidence.

### Actors and interactions are equally fundamental

Cells and other actors have identity and state, but adhesion, contact killing, infection, uptake, signaling, and recruitment belong to explicit interactions with participants, preconditions, spatial requirements, rates, effects, and provenance.

### Composition over inheritance

Actors should compose reusable behaviors and interactions. Deep class hierarchies are a poor default for biological diversity and cross-domain reuse.

### Physical quantities before discretization

Physical dimensions, time, transport, concentrations, and rates should be represented independently from lattice spacing, voxel size, MCS, solver tolerances, or engine-specific coefficients.

### Units and provenance are semantic data

Values should carry units where applicable, and parameters should identify their evidence: measurement, calibration, published model, assumption, transfer, or AI proposal.

### No silent semantic loss

An unsupported or approximate lowering must be explicit, machine-readable, and normally require approval before production execution.

### Deterministic validation around AI assistance

AI may discover, propose, and compose candidate model parts. Parsing, reference resolution, unit checking, contract validation, and compilation must not depend on an LLM reinterpreting unspecified biology at runtime.

### Standards as components, not constraints on the whole language

SBML/Antimony may represent biochemical and regulatory networks; COMBINE/OMEX and SED-ML may package models and studies; ontologies may annotate concepts. None is assumed to cover the complete multicellular language.

### Preserve multiple scales explicitly

Local cell state, spatial fields, tissue populations, systemic variables, and intracellular networks may coexist. Their couplings need explicit ports, aggregation operators, scaling, and update schedules.

### Reproducibility is part of the model

Versions, seeds, parameter sets, numerical methods, initialization, interventions, observables, and tolerances should be recordable as model or experiment metadata.

## Tentative recommendations

These are useful defaults, not settled decisions:

- YAML as a human authoring surface, with a canonical typed representation underneath.
- JSON Schema and/or Pydantic for validation once concepts stabilize.
- A restricted readable expression language parsed into a typed AST; no unrestricted code evaluation.
- SBML/Antimony and libRoadRunner for suitable biochemical or systemic network modules.
- CBO and related ontologies for annotations and discovery, not as the executable model itself.
- CC3D as the first backend because the influenza reference is available; a second backend should be selected after minimal semantics are clear.
- OMEX/SED-ML as possible packaging and experiment standards.

## Explicitly rejected defaults

- A universal cell-type object that absorbs all interactions and environmental effects.
- Treating CC3D parameter values as portable physical parameters.
- Making Vivarium the canonical representation.
- Using LaTeX as executable syntax.
- Assuming different engine mechanics are mathematically interchangeable.

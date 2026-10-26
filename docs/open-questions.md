# Open architectural questions

These questions require design review before formal YAML or schema work begins.

## Core representation

- Should YAML be the authoring format, or should JSON/XML be canonical with YAML as a view?
- What is the exact boundary between actors, cell types, states, phenotypes, behaviors, and interactions?
- Should composition use imports and references, inline definitions, traits, or another mechanism?
- How should a model represent a population, a single cell, a tissue region, or a hybrid population?

## Mathematical and numerical semantics

- What expression grammar and function library should the neutral layer support?
- Which network representations should be embedded, referenced, or delegated to SBML/Antimony?
- How are simultaneous writes, conflicting effects, event ordering, and update ownership resolved?
- How are hazards converted across target time steps and stochastic algorithms?
- Which conservation, dimensional, and positivity constraints are mandatory?
- How are delays, memory, spatial integrals, stochastic processes, and hybrid solvers represented?

## Space and scale

- What is the minimum common geometry model across lattice, particle, mesh, and off-lattice engines?
- How should contact area, proximity, overlap, adhesion, and force-based interactions be described without falsely implying equivalence?
- How are global, local, nearby-surrogate, intracellular, and systemic quantities coupled?
- Which aggregation and disaggregation operators are standard, and how are normalization factors recorded?

## Portability and compilation

- What capability vocabulary and report format should backends use?
- When must an approximate lowering block compilation, and how is user approval represented?
- Which target should be the first proof-of-concept backend after semantic contracts are settled?
- What typed extension mechanism and security boundary should permit essential custom code?
- How should generated artifacts, dependencies, engines, numerical methods, and approximation reports be packaged?

## Libraries, ontology, and AI assistance

- What stable identifier and versioning scheme should libraries use?
- Which ontology terms should be required, optional, or locally defined?
- How should natural-language retrieval be combined with deterministic capability and unit matching?
- How should evidence, uncertainty, provenance, and AI-generated proposals be represented and reviewed?

## Validation and studies

- What is the smallest useful semantic conformance test across two engines?
- Which observables and tolerances establish comparable behavior without demanding bitwise identity?
- How should model drafts, executable models, experiments, and result provenance be distinguished?
- Should COMBINE/OMEX and SED-ML be required, optional, or merely supported packaging formats?

## Project governance

- What license should the repository use?
- Which architectural decisions require an ADR versus a documentation update?
- What review process is required before a tentative recommendation becomes a language commitment?

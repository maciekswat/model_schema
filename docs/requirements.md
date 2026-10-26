# Requirements

This document preserves the substantive requirements from the project handoff. They are design inputs, not a finalized language specification.

## Functional requirements

1. **Framework independence.** Describe a biological model once and lower it into CompuCell3D, Morpheus, Tissue Forge, PhysiCell, or other frameworks. A target that cannot implement a requested feature must report what is unsupported, changed, or approximated.
2. **Extensibility.** Accommodate future biological scenarios that are not predictable today.
3. **Cell-behavior-centric modeling.** Express growth, division, adhesion, chemotaxis, death, secretion, signal transduction, environmental interaction, and related behaviors.
4. **More than cell types.** Make interactions first-class, especially cell-cell contact. Represent fields, intracellular networks, tissue environment, geometry, initial field values, and initial network states.
5. **Reusable libraries and AI-assisted composition.** Support machine-readable cell-type, behavior, interaction, and network capabilities/contracts so an agent can retrieve and assemble candidate models from prompts or papers. Deterministic validation must remain independent of the agent.
6. **Physical units.** Describe physical cell and domain dimensions, time, transport, concentrations, and other measurable quantities. Backend lowering may convert these to lattice units, voxels, or engine time steps.
7. **Serialization.** Evaluate YAML, JSON, XML, and related packaging approaches without assuming the answer in advance.
8. **Essential code extensions.** Prefer portable declarative models, but allow explicitly typed backend-specific extensions when essential. Extensions need declared inputs, outputs, side effects, trust boundaries, and capability reporting.
9. **Human readability.** Keep models understandable to biologists and modelers where possible without sacrificing formal semantics.
10. **Mathematics.** Encode mathematical relationships. Consider a restricted readable expression language, SBML/MathML for biochemical modules, and display-only LaTeX where appropriate.
11. **Existing standards.** Study and reuse suitable standards, ontologies, and model-description systems rather than inventing replacements unnecessarily.
12. **Infectious-disease priority with general scope.** Start with infectious disease while keeping primitives useful for arbitrary multicellular tissue simulations.
13. **Vivarium and vendor independence.** Integrate with Vivarium where useful, but do not make the canonical language Vivarium-only or dependent on any AI-agent vendor.
14. **Natural-language semantics plus executable contracts.** Communicate biological intent while also specifying quantities, states, pathways, transitions, interactions, and formal contracts when execution is intended.

## Required semantic capabilities

The language must eventually address actor identity versus mutable state; reusable behaviors; first-class local, contact, field-mediated, and global interactions; intracellular, tissue-local, systemic, and hybrid networks; explicit cross-scale coupling; causal dependencies and scheduling; stochastic hazards and random seeds; geometry and contact measures; physical units and normalization; provenance and uncertainty; experiments and observables; library versioning; capability negotiation; and truthful reports of supported, lowered, approximate, and unsupported mechanisms.

## Draft versus executable models

Conceptual drafts are allowed and useful for design and AI-assisted assembly. A draft must identify missing formal details. Execution should require a complete mathematical interpretation or an explicitly approved implementation choice; missing biology must never be silently invented or omitted.

## Acceptance criteria for a future prototype

- Humans can understand the biology without reading backend code.
- Invalid references, types, units, and contracts are rejected before execution.
- Pinned model, library, and tool versions produce deterministic generated artifacts.
- Behaviors and interactions are reusable across actors.
- A nontrivial model can execute in at least two backends, with semantic differences reported.
- Experiments, observables, parameters, provenance, and seeds are recorded.
- Influenza comparison uses ensemble-level metrics and tolerances rather than bitwise identity across stochastic engines.
- AI-assisted assembly produces traceable drafts and reports missing pieces.

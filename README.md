# Universal Biological Model Specification

This project is designing a framework-independent language for describing biological simulations. It is intended to represent biological actors, mutable states, composable behaviors, first-class interactions, chemical fields, biochemical and regulatory networks, tissue geometry, compartments, initial conditions, experiments, and observables.

The specification should describe biology once and make it possible to lower that description into simulation frameworks such as CompuCell3D, Morpheus, PhysiCell, Tissue Forge, and potentially Vivarium. A compiler is a future concern; this repository currently focuses on language concepts, semantic contracts, provenance, units, and portability boundaries.

The influenza cell-based model in `references/influenza/` is the first reference system for testing whether the concepts are expressive enough. It is evidence for requirements, not a template that should dictate the whole language.

## Goals

- Represent cells, other biological actors, fields, networks, compartments, geometry, and experiments.
- Make interactions—especially contact-mediated interactions—first-class entities.
- Support physical units, dimensional checking, parameter provenance, uncertainty, and evidence status.
- Support reusable actor, behavior, interaction, and network libraries.
- Enable AI-assisted discovery and composition without depending on a particular AI vendor or orchestration framework.
- Support conceptual drafts while clearly distinguishing them from executable, mathematically complete models.
- Provide truthful portability and capability reporting when a target engine cannot preserve requested semantics.

## Non-goals for the current phase

- Implementing a simulation compiler or runtime.
- Choosing a single backend as the canonical execution model.
- Defining a large, rigid YAML schema before semantic concepts are reviewed.
- Treating cell-type properties as a substitute for interactions, fields, networks, or environment.
- Making the language Vivarium-, CompuCell3D-, Morpheus-, or AI-agent-specific.
- Claiming mathematical equivalence between different engine mechanisms without analysis.

## Intended audience

Biologists, mathematical and computational modelers, simulation-framework developers, ontology and standards practitioners, and AI systems that assist with model discovery and assembly.

## Repository guide

- `docs/` contains requirements, principles, concepts, decisions, and open questions.
- `references/` contains source models and standards references used for analysis.
- `examples/`, `library/`, `schema/`, and `tests/` are deliberately lightweight placeholders for later design stages.
- `AGENTS.md` contains instructions for future Codex work.

The project is documentation-first until the unresolved semantic decisions are reviewed.

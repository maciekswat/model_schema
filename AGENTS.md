# Instructions for future Codex work

## Current project phase

This is a language-design project. The priority is to clarify semantic concepts and contracts, not to build a compiler.

Before changing the design, read `README.md`, `docs/requirements.md`, `docs/design-principles.md`, `docs/conceptual-model.md`, `docs/open-questions.md`, and relevant records in `docs/decisions/`.

## Scope constraints

- Do not implement a simulation compiler, runtime, or backend adapter unless explicitly requested in a separate instruction.
- Do not add CC3D-specific implementation code to the neutral model design.
- Do not create a large or rigid YAML schema prematurely.
- Treat actors, states, behaviors, fields, networks, geometry, and interactions as distinct concepts.
- Treat interactions as first-class; do not encode all biology as cell-type attributes.
- Preserve the three layers: biological meaning, mathematical representation, and engine realization.
- Use physical units for measurable quantities and distinguish them from engine-dependent coefficients.
- Record unresolved alternatives in `docs/open-questions.md` or an ADR instead of silently choosing one.
- Prefer established standards and ontologies where they fit, but do not force the whole language into a standard that cannot represent the required biology.

## Working with references

The files under `references/` are source material. Do not modify them while extracting requirements or mechanisms. If a source is incomplete or ambiguous, document the ambiguity.

The influenza reference is an existing CC3D project. Do not clean up or port it as part of language design work.

## Documentation and decisions

- Use plain Markdown and cite source paths when making claims about the reference model.
- Prefer small conceptual examples over premature schemas.
- New architectural commitments should be recorded as `docs/decisions/ADR-NNNN-short-title.md`.
- ADRs must state status, context, decision, alternatives, consequences, and review questions.
- Mark recommendations as recommendations; do not present them as settled decisions unless an ADR says so.

## Verification

For documentation-only changes, verify links, headings, repository structure, and that no reference files changed. Do not run a compiler or simulation as a substitute for semantic review.

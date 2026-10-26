# Conceptual model

This is an initial semantic vocabulary, not a schema. Names and boundaries may change as reference models and standards are compared.

## Actors and cell types

An **actor** is an individual or modeled population-level entity that can own state, participate in behaviors, and participate in interactions. Cells are the primary actors, but actors may also include pathogens, particles, tissue regions, compartments, or abstract populations.

A **cell type** is an identity or role, such as airway epithelial cell, macrophage, NK cell, or CD8 T cell. Identity should not be confused with every temporary condition of the cell. A backend may lower one actor identity with mutable states into several native types, but that is an implementation choice.

## States and phenotypes

A **state** is mutable information owned by an actor or compartment. It may be discrete, continuous, structured, or derived. Examples include infection stage, viability, antiviral resistance, cell volume, receptor abundance, or intracellular concentrations.

A **phenotype** is a biologically meaningful combination of state and active behavior. It need not be identical to a cell type. State transitions should declare preconditions, causes, stochastic or deterministic semantics, affected variables, and ownership when multiple mechanisms can update the same state.

## Behaviors

A **behavior** is a reusable mechanism executed by or for an actor. Examples include growth, division, movement, chemotaxis, secretion, uptake, signal response, differentiation, death, and repair.

A behavior contract should identify inputs, outputs, parameters, units, preconditions, mathematical law, timing, stochastic semantics, side effects, and required capabilities.

## Interactions

An **interaction** is a first-class relationship or process involving two or more participants, an actor and a field, or an actor and an environment. Examples include adhesion, contact killing, infection by uptake, receptor binding, phagocytosis, neighborhood-dependent recovery, and immune recruitment.

An interaction should describe participant roles, eligibility predicates, spatial or contact requirements, sensed quantities, kinetics or hazard, effects, conservation rules where relevant, scheduling, and provenance.

## Fields

A **field** is a spatially distributed quantity such as virus, interferon, chemokine, oxygen, or mechanical signal. A field may diffuse, decay, react, be secreted, be consumed, or provide a gradient for movement.

Field descriptions should distinguish physical units and continuum equations from grid representation, boundary conditions, solver choice, and engine-specific discretization.

## Biochemical and regulatory networks

A **network** represents reactions, regulatory relationships, signal transduction, intracellular dynamics, or systemic population equations. It may be discrete, ODE, PDE, stochastic, Boolean, or hybrid.

Networks should declare variables, parameters, equations or rules, units, compartments, initial values, solver expectations, and interfaces to actors or fields. SBML/Antimony are candidate representations for suitable modules, not replacements for the multicellular language.

## Geometry and compartments

**Geometry** describes the physical domain, tissue regions, cell morphology, spatial dimensions, neighborhoods, contact measures, and boundary conditions. A **compartment** defines a region or scale in which quantities and rules apply, such as intracellular space, epithelial sheet, lumen, blood, or a homogenized nearby population.

Physical geometry must be kept separate from target discretization. A contact-area rule has different portability implications from a distance-based force even if both are described informally as adhesion.

## Initial conditions and experiments

**Initial conditions** specify actor placement and state, field values, network state, geometry, and randomization rules. They should be reproducible and identify whether values are measured, sampled, calibrated, or assumed.

An **experiment** specifies interventions, parameter sets or sweeps, simulation horizon, numerical controls, random seeds, observables, outputs, and stopping conditions. Experiments should be independent of a particular engine where possible, while allowing backend-specific numerical settings to be recorded separately.

## Three semantic layers

Every mature mechanism should be traceable through: (1) biological intent; (2) formal mathematical and state-transition semantics; and (3) backend realization. The language may allow a concept to exist at the intent layer before it is executable, but it must clearly report which layer is complete.

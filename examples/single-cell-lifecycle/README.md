# Single-cell lifecycle prototype

This example is the first small model for the Universal Biological Model Specification. It describes a population of endothelial cells that grow, divide, or die.

It is intentionally a conceptual prototype. The YAML is designed to help us test vocabulary and organization; it is not yet validated by a JSON Schema and is not executable.

The example demonstrates the smallest useful set of ideas for a biological simulation:

- an actor definition;
- discrete and continuous state;
- reusable behaviors;
- physical geometry and units;
- initial actor populations;
- stochastic events;
- experiments and observables.

## 1. Model metadata

```yaml
model:
  id: single-cell-lifecycle
  version: 0.1.0
  status: conceptual-prototype
```

The `model` section identifies the model and records its maturity. The `status` field is important because a biological description may be meaningful before it is mathematically complete or executable.

## 2. Imports and runtime

The `imports` section pins the reusable behavior contracts used by this model. The version is part of the model's reproducibility information.

The repository-relative `source` paths make the current prototype resolvable without requiring a package registry. A future distribution format can replace these paths with package or URI references.

The `runtime` section contains execution settings that are needed even when no experiment definition is present. The timestep and random seed are not biological mechanisms, but they affect numerical and stochastic realization.

## 3. Actors

```yaml
actors:
  endothelial_cell:
    kind: cell
    type: endothelial
```

`actors` contains reusable actor definitions. The key `endothelial_cell` is the model-local identifier used by initial conditions and other sections.

`kind` identifies the broad category of actor. In this example it is `cell`, but future models may contain pathogens, particles, tissue regions, or abstract populations.

`type` identifies the biological type. We are intentionally using `type` in this first prototype because it is compact and readable. It may later become `biological_type` if that distinction proves necessary.

This entry describes a type of actor, not one individual cell. Individual cells are instantiated under `initial_conditions`.

The `capabilities` list declares the actor features required by the imported behavior contracts. These capabilities support compatibility checking and library discovery.

## 4. Morphology and physical units

```yaml
morphology:
  shape: spherical
  diameter:
    value: 10
    unit: um
```

The cell has a physical diameter rather than an engine-specific number of pixels or lattice sites. A future backend may convert this measurement into its own spatial representation.

The values in this example are illustrative assumptions, not calibrated endothelial-cell data.

## 5. States

The actor has two kinds of state:

```yaml
states:
  lifecycle:
    type: enum
    values: [alive, dead]

  volume:
    type: quantity
    unit: um^3

  preferred_volume:
    type: quantity
    unit: um^3
```

`lifecycle` is a discrete state. `volume` is the actual geometric quantity, while `preferred_volume` is a mechanical target that a cellular-Potts backend can map to its target-volume constraint. Keeping these separate is important: a cell type describes identity, while state describes a changing condition of an actor.

State declarations define the type, units, and allowed values. They do not instantiate a particular cell or assign its initial value. Initial values belong under `initial_conditions`.

The current prototype uses a simple `alive`/`dead` state. A later model could add `quiescent`, `senescent`, or other phenotypes without creating unrelated cell types.

## 6. Behaviors

Behaviors are attached to the actor but remain separately identifiable and reusable:

```yaml
behaviors:
  - use: quantity.linear_change
  - use: death.stochastic
  - use: division.threshold
```

The dotted names are qualified library identifiers, not parameters or Python class members. For example, `quantity.linear_change` means the `linear_change` behavior contract in the `quantity` namespace. The draft contracts are documented under `library/behaviors/`.

### Linear quantity change

The model uses the generic `quantity.linear_change` behavior to increase `preferred_volume` according to:

```text
dV/dt = growth_rate
```

The rate has physical units of volume per time.

The same behavior handles dead-cell shrinkage with a negative rate and a lower bound. `growth.linear` remains available as a semantic alias for positive-rate use of this generic behavior.

The growth behavior explicitly activates only while `lifecycle == "alive"`. This is intentional: behavior activation should not be inferred from another behavior's presence or from opposing rates. Explicit activation prevents overlapping behaviors from silently writing to the same state or quantity.

### Stochastic death

The death behavior is a reusable stochastic state-transition contract. This example configures it to transition `lifecycle: alive` to `lifecycle: dead`, but those names are not hardwired into the library behavior. Another model could configure `viable` and `dividing` as source states and `apoptotic` as the target state.

The behavior uses a continuous hazard rate. For a time interval `dt`, the transition probability is:

```text
P(death during dt) = 1 - exp(-death_rate * dt)
```

This is intentionally a hazard rather than a probability per simulation step. A hazard can be converted correctly when a backend uses a different time step.

### Division

The division behavior is also a reusable contract. The example configures it with a `lifecycle` state condition and a volume threshold, but the contract does not assume that division requires an `alive` state or that volume is always the trigger quantity. Another model could trigger division from biomass, age, signal concentration, or a different permitted state.

It creates two daughter cells using declared rules for state inheritance, quantity partitioning, identity, and placement. The example copies actor state by default, partitions volume equally and conservatively, regenerates daughter identities, and places the daughters adjacent without overlap.

The neutral behavior describes conservation and partitioning of biological volume. The `cellular_potts_model` target profile separately maps that rule to Potts target-volume constraints and adjacent connected lattice regions.

The prototype exposes these rules even though their final vocabulary is not yet settled. Division raises important questions about state inheritance, parameter inheritance, random variation, and collision handling.

## 7. Parameters

```yaml
parameters:
  division_volume:
    value: 1047.2
    unit: um^3
```

Parameters are named separately so behaviors can reference them and future experiments can vary them. The parameter also includes provenance indicating that this value is an illustrative assumption.

The first prototype does not yet define uncertainty distributions, parameter sets, or calibration metadata in detail.

## 8. Geometry

The `geometry` section describes the physical domain independently of any simulation engine:

```yaml
geometry:
  domain:
    shape: cuboid
```

The domain is 100 µm by 100 µm by 10 µm. Periodic X/Y boundaries and a closed Z boundary are specified as biological or physical assumptions. A backend may realize them differently.

`actor_geometry` states that actors have continuous positions and should not overlap. This is a minimal geometric contract, not a complete mechanics model. Adhesion, force laws, contact area, and detailed mechanics belong in later prototypes.

The `target_profiles.cellular_potts_model` section is a target-specific lowering profile. It supplies a lattice spacing and basic mechanics requirements for a cellular Potts model without making the biological model specific to CC3D or another particular framework.

The target profile also distinguishes actual `volume` from mechanical `preferred_volume`: the engine reports realized cell volume back to `volume`, while `preferred_volume` is lowered to the engine's target-volume property.

## 9. Initial conditions

```yaml
initial_conditions:
  actors:
    - actor: endothelial_cell
      count: 10
```

Initial conditions instantiate ten cells, place them randomly, require non-overlap, and assign initial state values.

The distinction is intentional:

- `actors` defines what an endothelial cell is;
- `initial_conditions` defines which cells exist in this experiment.

The prototype intentionally omits biological contact and adhesion interactions. The non-overlap rule is only a geometric placement constraint; it is not a tissue-mechanics or cell-contact model.

## Reusable behavior library versus model description

The files under `library/behaviors/` are reusable contracts. They describe mechanisms such as linear growth or stochastic state transitions independently of one specific simulation. The YAML model imports or references those contracts and supplies model-specific state names, parameters, and biological interpretation.

For example, `death.stochastic` defines how a hazard-driven transition works. The lifecycle example chooses `alive` and `dead`; a different model may choose `viable`, `dividing`, and `apoptotic`. The model should record the exact library version used so that the complete model can be reproduced later.

## 10. Experiments and observables

The experiment describes a 72-hour observation with a one-minute integration step and a fixed random seed. The longer illustrative duration allows the preferred volume to cross the division threshold under the configured growth rate.

Observables use structured aggregation objects rather than SQL-like expression strings. This makes the operation, population, field, filter, and units easier to validate and translate between engines.

Observables include:

- living cell count;
- dead cell count;
- mean volume of living cells;
- division events;
- death events.

Observables belong to the experiment because the same model may be studied with different measurements, sampling rates, interventions, or stopping conditions.

## 11. What this prototype does not define yet

This example deliberately leaves several matters open:

- exact JSON Schema representation;
- full dimensional-analysis rules;
- conflict resolution if multiple behaviors update one state;
- whether division is an event, interaction, or behavior effect;
- daughter-cell identity and state inheritance;
- the standard vocabulary for placement and collision policies;
- engine-independent mechanics for preventing overlap;
- backend capability reports;
- uncertainty and parameter sweeps.

The broader design will use three expressiveness levels: reusable declarative behavior contracts, restricted Python-like expressions and structured spatial queries, and typed custom extensions for mechanisms that cannot be conveniently expressed declaratively. Spatial predicates such as `touches` and custom extension interfaces are deferred from this first example and tracked in `docs/TODO.md`.

These should be resolved incrementally rather than hidden inside this first example.

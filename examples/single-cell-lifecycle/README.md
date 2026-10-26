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

## 2. Actors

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

## 3. Morphology and physical units

```yaml
morphology:
  shape: spherical
  diameter:
    value: 10
    unit: um
```

The cell has a physical diameter rather than an engine-specific number of pixels or lattice sites. A future backend may convert this measurement into its own spatial representation.

The values in this example are illustrative assumptions, not calibrated endothelial-cell data.

## 4. States

The actor has two kinds of state:

```yaml
states:
  lifecycle:
    type: enum
    values: [alive, dead]
    initial: alive

  volume:
    type: quantity
    unit: um^3
```

`lifecycle` is a discrete state. `volume` is a continuous physical quantity. Keeping these separate is important: a cell type describes identity, while state describes a changing condition of an actor.

The current prototype uses a simple `alive`/`dead` state. A later model could add `quiescent`, `senescent`, or other phenotypes without creating unrelated cell types.

## 5. Behaviors

Behaviors are attached to the actor but remain separately identifiable and reusable:

```yaml
behaviors:
  - use: growth.linear
  - use: death.stochastic
  - use: division.threshold
```

### Growth

The growth behavior increases volume according to:

```text
dV/dt = growth_rate
```

The rate has physical units of volume per time.

### Stochastic death

The death behavior uses a continuous hazard rate. For a time interval `dt`, the transition probability is:

```text
P(death during dt) = 1 - exp(-death_rate * dt)
```

This is intentionally a hazard rather than a probability per simulation step. A hazard can be converted correctly when a backend uses a different time step.

### Division

The division behavior triggers when the cell reaches `division_volume`. It creates two daughter cells using declared rules for volume partitioning and placement.

The prototype exposes these rules even though their final vocabulary is not yet settled. Division raises important questions about state inheritance, parameter inheritance, random variation, and collision handling.

## 6. Parameters

```yaml
parameters:
  division_volume:
    value: 1047.2
    unit: um^3
```

Parameters are named separately so behaviors can reference them and future experiments can vary them. The parameter also includes provenance indicating that this value is an illustrative assumption.

The first prototype does not yet define uncertainty distributions, parameter sets, or calibration metadata in detail.

## 7. Geometry

The `geometry` section describes the physical domain independently of any simulation engine:

```yaml
geometry:
  domain:
    shape: cuboid
```

The domain is 100 µm by 100 µm by 10 µm. Periodic X/Y boundaries and a closed Z boundary are specified as biological or physical assumptions. A backend may realize them differently.

`actor_geometry` states that actors have continuous positions and should not overlap. This is a minimal geometric contract, not a complete mechanics model. Adhesion, force laws, contact area, and detailed mechanics belong in later prototypes.

## 8. Initial conditions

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

## 9. Experiments and observables

The experiment describes a 48-hour observation with a one-minute integration step and a fixed random seed.

Observables include:

- living cell count;
- dead cell count;
- mean volume of living cells;
- division events;
- death events.

Observables belong to the experiment because the same model may be studied with different measurements, sampling rates, interventions, or stopping conditions.

## 10. What this prototype does not define yet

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

These should be resolved incrementally rather than hidden inside this first example.

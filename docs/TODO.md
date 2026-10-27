# Design TODO

This document records work intentionally deferred from the first lifecycle example.

## Scientific expressiveness levels

The language should support three levels of expressiveness:

1. **Declarative primitives:** reusable behavior contracts such as `growth.linear`, `death.stochastic`, and `division.threshold`.
2. **Composable expressions and queries:** Python-like restricted expressions, typed functions, neighborhood queries, field references, and aggregations.
3. **Declared extensions:** typed custom implementations for mechanisms that cannot be expressed conveniently with the declarative core.

The first lifecycle example uses level 1 and simple level-2 scalar conditions. It does not implement levels 2 or 3 as runtime features.

## Restricted expression language

The intended mini-language should use familiar Python-like expression syntax without executing arbitrary Python. Candidate operators include arithmetic, comparisons, Boolean operators, conditional expressions, and a controlled function registry such as `min`, `max`, `abs`, `exp`, `log`, `sqrt`, and `hill`.

Expressions should be parsed into a typed expression tree, checked for references and units, and translated by a future compiler. They must not be evaluated through unrestricted `eval`.

## Structured spatial predicates

Spatial and neighborhood conditions should be represented as typed structures rather than forced into scalar strings. A future example may use:

```yaml
when:
  all:
    - expression: lifecycle == "alive"
    - expression: volume >= parameters.division_volume
    - contact:
        actor: endothelial_cell
        where:
          lifecycle: dead
        relation: touches
```

The first lifecycle prototype deliberately omits this capability. The terms `contact`, `touches`, `where`, and neighborhood scope need a formal contract before they become part of the language.

## Declared extensions

Later versions may allow typed extensions for specialized logic that is easy to implement in Python or another language but awkward to express declaratively. An extension must declare its reads, writes, units, schedule, randomness, required capabilities, implementation language, and portability status.

Extensions must never be an implicit escape hatch for arbitrary code in the neutral model.

## Deferred lifecycle mechanics

- Contact and adhesion mechanics.
- Daughter-cell state and parameter inheritance.
- Daughter placement and collision resolution.
- Dynamic geometry derived from volume.
- Full dimensional analysis.
- Uncertainty distributions and parameter sweeps.
- JSON Schema and semantic validation for behavior contracts.

## Branching stochastic transitions

The current `death.stochastic` contract supports one configured target state. A later general transition contract should support multiple competing outcomes, for example:

```yaml
outcomes:
  - to: apoptotic
    hazard:
      value: 0.02
      unit: 1 / hour
  - to: senescent
    hazard:
      value: 0.01
      unit: 1 / hour
```

The future design must distinguish competing hazards from a single event hazard followed by conditional outcome probabilities. It must also clarify whether a transition changes only phenotype/state or changes the actor's biological type. This is deferred from the first lifecycle model.

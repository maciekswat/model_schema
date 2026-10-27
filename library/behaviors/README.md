# Behavior library

This directory contains reusable behavior contracts. A behavior contract is not part of one particular simulation; it is a versioned library component that can be imported and configured by many model descriptions.

For example, `death.stochastic` defines a generic stochastic state-transition mechanism. It does not require the model to use states named `alive` and `dead`. Each model supplies its own source state or states and target state, such as:

```yaml
use: death.stochastic
configuration:
  transition:
    state: lifecycle
    from: [viable, dividing]
    to: apoptotic
```

The library contract defines the mechanism, units, inputs, effects, and requirements. The model description supplies biological names, parameters, and context.

For reproducibility, future model bundles should record the exact behavior-library versions they use, likely through imports and a dependency lockfile.

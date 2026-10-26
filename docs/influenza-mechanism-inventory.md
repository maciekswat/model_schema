# Influenza reference mechanism inventory

The source project is preserved under `references/influenza/`. This inventory records mechanisms observed in the existing implementation without claiming that the current CC3D implementation is the neutral-language design.

| Mechanism | Participants/scope | Current realization | Candidate neutral concept |
|---|---|---|---|
| Epithelial initialization | epithelial actors and tissue geometry | patterned 10 µm cells in a CC3D lattice | geometry, actor population, initial conditions |
| Initial infection | epithelial cells or extracellular virus | random infected fraction or uniform virus field | initial condition / field-mediated infection |
| Infection uptake | virus field and uninfected epithelial cells | cell-level uptake probability from amount seen by cell | interaction: field-to-actor uptake |
| Infection state | epithelial cells | `Uninfected`, `Infected`, `InfectedReleasing`, `Dying` native types | actor state and transitions |
| Viral death | infected epithelial cells | stochastic transition using immune-model rate and resistance | behavior: death hazard |
| Viral secretion | releasing infected cells and virus field | resistance-dependent local secretion plus field reaction | behavior plus field source |
| Viral transport | virus field | diffusion, decay, uptake, saturating reaction | field and transport/reaction laws |
| Type-I IFN response | epithelial cells and IFN field | local IFN sensing and resistance state | field-mediated behavior / signal response |
| Type-I IFN secretion and uptake | infected cells, APC population, IFN field | local secretion/uptake and global secretion terms | field interaction and cross-scale coupling |
| Chemokine production | macrophages, IL-10, chemokine field | local and global secretion formulas | behavior plus field source and coupling |
| IL-10 production | macrophages, uninfected cells, IL-10 field | local secretion and initial field condition | behavior plus field source |
| Chemotaxis | macrophages, NK cells, CD8 T cells, fields | dynamic CC3D chemotaxis lambdas | behavior: gradient-directed movement |
| Contact killing | NK/CD8 effectors and infected targets | contact-area hazard using shared interface area | interaction: contact-mediated transition |
| Nearby immune killing | immune populations and infected targets | nonlocal population surrogate for non-localized cells | cross-scale interaction / homogenized population |
| ROS-mediated death | ROS field/model variable and epithelial cells | stochastic death hazard for healthy and infected cells | field-mediated interaction |
| Immune recruitment | global ODE populations and spatial immune cells | Antimony model drives inflow/outflow and placement | network-to-actor coupling |
| Immune overcrowding | local spatial domain and nearby surrogate populations | queue and local/nearby ratios | compartment/population coupling |
| Recovery / cellularized Allee effect | epithelial neighbors and dying/uninfected cells | neighbor interface-area rule for death or revival | neighborhood interaction and state transition |
| Global immune network | epithelial, immune, and soluble variables | generated Antimony model with approximately 20 state variables and scaling | network module plus explicit couplings |
| Observables and termination | populations, fields, deaths, ODE comparisons | `SimDataSteppable` outputs and stop logic | experiment, observables, stopping rules |

## Important source facts

- The manifest points to `Simulation/ViralInfectionVTM.xml`, `Simulation/ViralInfectionVTM.py`, the simulation Python modules, `ImmuneModel/`, and `nCoVToolkit/`.
- The XML domain is 175 × 175 × 2 lattice sites with periodic X/Y boundaries and 21,601 steps.
- The input layer uses a 10 µm epithelial diameter, 2 µm lattice width, and 60 seconds per simulation step.
- Macrophages, NK cells, and CD8 T cells are only partially localized through local ratios and nearby surrogate populations.
- The executable model updates shared ODE variables and spatial fields in a registration order that is semantically important.
- Several equations in the generated immune model are replaced by spatial implementations or cross-scale couplings. This is not a simple one-to-one ODE-to-spatial translation.

## Ambiguities to preserve

- Some parameters are calibrated model coefficients or CC3D phenomenological coefficients rather than transferable physical quantities.
- The exact semantics of solver order, field update phases, and all steppable interactions should be verified against the runtime version before formalizing them.
- The source project contains generated/cache artifacts in addition to source files; only source and configuration files are relevant to the neutral inventory.

# Mathematical Realization: Cellular Potts Model (Optional)

**References:** `biology.md` (especially INT-001, INT-002, BEH-001, BEH-002).

This file describes **one mathematical representation** of the biology, not a required property of the biological specification. Other platforms may use off-lattice particles, potentials, or forces and will not necessarily produce equivalent trajectories or morphology.

## 1. Representation

- Let each spatial site `i` have a cell identity `σ_i`; `σ=0` denotes extracellular space.
- Each nonzero identity has a cell type `τ(σ)` in `{Condensing, NonCondensing}`.
- Cells occupy multiple connected sites; shape and position evolve by stochastic copying of site identities.

## 2. Effective energy

For a conventional contact-plus-volume Cellular Potts formulation:

\[
H=H_{contact}+H_{volume}
\]

\[
H_{contact}=\sum_{\langle i,j\rangle}J(\tau(\sigma_i),\tau(\sigma_j))\,[1-\delta_{\sigma_i,\sigma_j}]
\]

\[
H_{volume}=\sum_{\sigma\ne 0}\lambda_V(\sigma)\left[V(\sigma)-V_t(\sigma)\right]^2
\]

- `J(A,B)` is a symmetric interface-energy coefficient in this realization.
- `V` is the number of occupied lattice sites (area in 2D).
- `V_t` is a target site count; `λ_V` penalizes deviations.
- Lower `J` means a lower cost for the corresponding interface; **an isolated J comparison is not always a sufficient measure of effective adhesion** because medium-interface terms also matter.

## 3. Stochastic update

An attempted boundary copy with energy change `ΔH` is conventionally accepted with probability:

\[
P(accept)=\min\{1,\exp(-\Delta H/T)\}
\]

`T` is a computational fluctuation parameter, **not a physical temperature**. Actual engine behavior can include additional constraints and update details.

## 4. Displacement observable

For `N` cells initially present:

\[
MSD(t)=\frac{1}{N}\sum_{k=1}^{N}\|\mathbf r_k(t)-\mathbf r_k(0)\|^2
\]

where `r` is the center-of-mass position. In two-dimensional Brownian motion with calibrated continuous time, `MSD≈4Dt`; **MSD/MCS is not automatically a physical diffusion coefficient**.

## 5. Porting notes

- Rule traceability: `INT-001 → J`; `INT-002 → J(cell,medium)`; `BEH-001 → stochastic copies`; `BEH-002 → volume penalty`.
- Numerical values, discretization, update schedules, random number generator, initialization geometry, and output cadence belong in each platform mapping.
- Validate qualitative and statistical observables across implementations instead of expecting bitwise or trajectory equivalence.

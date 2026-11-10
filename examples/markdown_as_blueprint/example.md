# Blueprint Specification: [Model Name/Tissue Type]

## 1. Executive Summary & Biological Scope
*   **Objective:** What specific biological phenomenon is this simulating? (e.g., "Tumor angiogenesis under hypoxic stress").
*   **Scale:** Spatial limits (e.g., 1mm x 1mm 2D grid) and temporal limits (e.g., simulating 72 hours of tissue growth).

## 2. Agent Definitions (The Cells)
### Cell Type A: [e.g., Endothelial Cell]
*   **Static Properties:** Mass, radius, max compression threshold.
*   **Dynamic States:** `Phenotype` [Stalk, Tip, Quiescent], `Internal_Oxygen`, `Cycle_Phase`.
*   **Behavioral Rules (Pseudocode/Logic):**
    *   *Rule 1 (Migration):* IF Environment[VEGF] > Threshold AND Phenotype == Tip -> Move toward highest VEGF gradient.
    *   *Rule 2 (Mitosis):* IF Cycle_Phase == Complete AND Volume >= Target_Volume -> Divide and spawn new agent.

## 3. Environment & Continuum Fields (The Matrix/Nutrients)
### Field 1: Oxygen
*   **Initial Condition:** Uniform 38 mmHg across the boundary.
*   **Diffusion Rate (D):** `1e-5 cm²/s`
*   **Consumption Rate (λ):** Consumed by Cell Type A at a rate of `X` per cell volume per second.

### Field 2: Extracellular Matrix (ECM)
*   **Type:** Static discrete grid tracking fiber density (0.0 to 1.0).

## 4. Mechanical Rules & Interactions
*   **Cell-Cell Adhesion:** Defined by a constant $W_{cc}$. Tip cells adhere weakly to stalk cells.
*   **Volume Exclusion:** Cells exert a repulsive force if center-to-center distance < sum of radii.

## 5. Execution Timesteps & Scale
*   `dt_diffusion` = 0.01 seconds (Fastest loop)
*   `dt_mechanics` = 0.1 seconds
*   `dt_biology` = 60.0 seconds (Slowest loop)
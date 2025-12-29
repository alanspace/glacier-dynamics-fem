# Non-Newtonian Glacier Dynamics Simulation (Arolla Glacier)

**Author:** Shek Lun Leung  
**Context:** Numerical Analysis II (DA5001), Stockholm University 
**Tech Stack:** Python, FEniCSx, NumPy, Matplotlib

## 🌊 Overview
This project implements a **Finite Element (FEM)** solver for the **First Order (FO) Model** of glacial ice flow, often used as a benchmark by NASA and the glaciology community.

The simulation models the **Haut Glacier d’Arolla** in Switzerland as a non-Newtonian fluid where viscosity depends on the strain rate. The core challenge addressed in this project is solving the resulting system of **non-linear Partial Differential Equations (PDEs)** using Picard iterations and analyzing the numerical stability of the regularization parameters.

## 🚀 Key Features
*   **Non-Linear Solver:** Implemented **Picard (Fixed-Point) Iteration** to resolve the dependency of viscosity $\eta$ on the velocity field $\mathbf{u}$.
*   **Numerical Stability Analysis:** Investigated the impact of the regularization parameter $\epsilon$ (used to prevent infinite viscosity at zero strain rate) on solver convergence.
*   **Theoretical Proofs:** Derived and verified **Galerkin Orthogonality** and **Best Approximation** results for the discretized system.
*   **A Priori Error Estimation:** Conducted rigorous error analysis for the Finite Element approximation.

## 🧮 Mathematical Model
The project solves the First Order Stokes approximation for ice flow. The non-linearity arises from the constitutive relationship (Glen's Flow Law), where the effective viscosity $\eta$ is defined as:

$$ \eta = \frac{1}{2} A^{-1/n} \dot{\epsilon}_{e}^{(1-n)/n} $$

To ensure numerical stability when strain rates approach zero, a regularization term $\epsilon$ is introduced into the Picard iteration loop.

## 📊 Results & Visualization
*   **Velocity Field:** Computed the 2D cross-sectional velocity profile of the Arolla glacier, matching benchmark data from *Ahlkrona et al. (2017)*.
*   **Convergence Analysis:** Demonstrated that smaller $\epsilon$ values increase physical accuracy but require more Picard iterations to converge, establishing a critical trade-off for efficient simulation.

## 📂 Project Structure
```text
.
├── src/
│   ├── main.py             # Main FEniCSx solver script
│   ├── helpfunctions.py    # Mesh loading and boundary marking utils
│   └── solver_utils.py     # Picard iteration logic
├── plots/
│   ├── velocity_field.png  # Generated flow visualization
│   └── convergence.png     # Error vs. Epsilon plot
├── data/                   # Mesh files (.xdmf, .h5)
└── README.md
```

## 🛠️ Usage
To run the simulation, ensure you have a FEniCSx environment active:

```bash
python src/main.py
```

## 📚 References
*   *Ahlkrona, J., & Shcherbakov, V. (2017).* "A meshfree approach to non-Newtonian free surface ice flow: Application to the Haut Glacier d’Arolla." Journal of Computational Physics.
*   *NASA/ISMIP-HOM:* Benchmark experiments for higher-order ice sheet models.
```
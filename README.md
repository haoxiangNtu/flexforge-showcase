# FlexForge-TPMS · Interactive 3D Metamaterial & Collision Showcase

- **V1 Portfolio Hub (Homogenized Continuum Adjoint Labs):** https://haoxiangntu.github.io/flexforge-showcase/
- **V2 Stiff-GIPC Lab (True 3D Micro-Lattice Frictional Collision, Transient Impact & Strut Self-Contact):** https://haoxiangntu.github.io/flexforge-showcase/v2_stiffgipc.html
- **Online Cloud CAD / TPMS Studio (Watertight STL/3MF Export & SLS Fulfillment):** https://haoxiangntu.github.io/flexforge-showcase/studio.html

![FlexForge-TPMS Preview](./og_preview.png)

## Architecture Overview

**Single-material standard TPU (+ Air) spatially graded Sheet-Gyroid metamaterials co-designed under nonlinear 3D contact mechanics.**

1. **Version 1 (Coupled Continuum Adjoint FEM):** Differentiates through 3D Stable Neo-Hookean nonlinear contact finite elements (`< 1e-5` implicit-function-theorem adjoint accuracy) and maps optimized modulus fields to printable single-material Sheet-Gyroid wall thickness (`-56.9%` lower residual peak vs. open-loop field-driven ramps).
2. **Version 2 (`Stiff-GIPC` General-Purpose 3D Collision & Micro-Lattice Engine):** Upgrades to full 3D mesh-to-mesh zero-penetration Incremental Potential Contact (`0.000 mm` interpenetration), oblique braking shear, 6-DOF eccentric wrenches, `5.42 m/s` (EN 1078) transient elastodynamic skull crash & rebound, and explicit 3D porous tetrahedral Sheet-Gyroid internal wall-to-wall self-collision (`-44.0%` mean peak contact pressure reduction across all 6 mass-matched single-material TPU micro-lattices).

![Same-FEM SOTA Benchmark vs nTop](./sota_vs_ntop_benchmark.png)

## Channels & Custom Engineering Pilots
- **WebGL2 Showcase Hub:** https://haoxiangntu.github.io/flexforge-showcase/
- **V2 Stiff-GIPC 3D Collision Lab:** https://haoxiangntu.github.io/flexforge-showcase/v2_stiffgipc.html
- **LinkedIn (FlexForge Studio):** https://www.linkedin.com/company/flexforge-studio/
- **YouTube:** https://www.youtube.com/@HaoxiangLi-s1g
- **X:** https://x.com/Haoxiang_002

*(Static showcase repository — core simulation and optimization source code is maintained privately.)*

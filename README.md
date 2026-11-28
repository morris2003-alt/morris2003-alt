<div align="center">

<a href="https://github.com/morris2003-alt/topopt-2d#5-aerospace-example-a-wing-rib"><img src="assets/banner.gif" alt="Wei-Siang (Morris) Wang — wing rib optimized with my own FEM and topology optimization code" width="100%" /></a>

[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:morriswang20030529@gmail.com)
[![Website](https://img.shields.io/badge/Website-000000?style=flat&logo=githubpages&logoColor=white)](https://morris2003-alt.github.io/)
[![Try it in your browser](https://img.shields.io/badge/▶_Try_topology_optimization_in_your_browser-E8913A?style=flat)](https://morris2003-alt.github.io/playground.html)

</div>

---

### About Me

B.S. in **Civil Engineering** at **National Chung Hsing University (NCHU)**, Taichung, Taiwan.

With a civil engineering foundation in structural mechanics, elasticity theory, and computational methods, I focus on computational solid mechanics, finite element methods (FEM), and topology optimization. I aim to transition from macro-level structural safety assessments to advanced mechanical and aerospace product simulations, integrating material behaviors and manufacturing constraints into predictive modeling. In the long term, I plan to become a senior CAE technology leader who uses numerical methods and data-driven mechanics to solve nonlinear problems and shorten product verification in advanced manufacturing.

---

### Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/morris2003-alt/topopt-2d"><img src="assets/topopt.png" alt="Stress-constrained L-bracket designs and stress maps" width="100%" /></a>
<br /><a href="https://github.com/morris2003-alt/topopt-2d"><b>FEM-Based Topology Optimization in Python</b></a>
<br /><sub>Python · NumPy · SciPy &nbsp;|&nbsp; Jun – Oct 2026</sub>

<details><summary><b>How it works</b></summary>

- Wrote the 2D plane-stress FEM solver and the SIMP optimizer (OC update, sensitivity and density filters) in Python.
- **Solver check:** Kirsch plate with a hole → stress ratio 3.007 (+0.22%); Timoshenko cantilever → −0.23%.
- **Optimizer check:** reproduces Andreassen et al. (2011): compliance **216.81** and **233.71**.
- **Stress constraint:** p-norm stress, adjoint sensitivity checked by finite differences, MMA. L-bracket corner stress **−19–25%** for **2–3%** stiffness.
- **Wing rib:** NACA 2412 rib, lift on the skin, supported at the spars; same layout on two meshes.

<img src="https://raw.githubusercontent.com/morris2003-alt/topopt-2d/main/results/mbb_optimization.gif" width="100%" alt="MBB beam optimization" />

</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/morris2003-alt/beam-fem-neural-network-surrogate"><img src="assets/beam.png" alt="Scheme C vs Scheme B surrogate error versus number of FEM solves" width="100%" /></a>
<br /><a href="https://github.com/morris2003-alt/beam-fem-neural-network-surrogate"><b>Euler–Bernoulli Beam: FEM and Neural-Network Surrogates</b></a>
<br /><sub>MATLAB &nbsp;|&nbsp; Sep 2025 – Oct 2026</sub>

<details><summary><b>How it works</b></summary>

- MATLAB Euler–Bernoulli FEM, checked against the closed-form solution and a mesh-convergence study.
- **Baseline:** one MLP predicts deflection, moment and shear.
- **Scheme B:** separate networks, exact support conditions, split shear network for the jump at the point load → unseen-case error **3.67% → 0.247%**.
- **Scheme C:** superposition built in; the network only learns the response to a unit point load. With **20 FEM solves**: **0.031%** vs 0.247%, and **0.01%** vs 12% for loads outside the training range.

</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/morris2003-alt/parker-truss-design-load-testing"><img src="assets/truss.png" alt="3D model of the bamboo-chopstick Parker truss" width="100%" /></a>
<br /><a href="https://github.com/morris2003-alt/parker-truss-design-load-testing"><b>Parker Truss Design, Load Testing and Failure Analysis</b></a>
<br /><sub>NCHU Structures Laboratory &nbsp;|&nbsp; Feb – Jun 2025</sub>

<details><summary><b>How it works</b></summary>

- Determinacy checks, member forces and virtual-work deflection by hand.
- Built from bamboo chopsticks: self-weight **0.24 kg**.
- Predicted **20.10 kgf**, failed at **14.20 kgf (139 N)**: **70.6%** of the prediction.
- Why: early buckling of slender compression members, flexible hand-tied joints, loading eccentricity.

</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/morris2003-alt/finite-element-analysis-terrain-integration-RC-landmark"><img src="assets/rc-building.png" alt="Three-story RC building model on the reconstructed lakeside terrain" width="100%" /></a>
<br /><a href="https://github.com/morris2003-alt/finite-element-analysis-terrain-integration-RC-landmark"><b>FEA of a Three-Story RC Building (Capstone)</b></a>
<br /><sub>MIDAS Civil · SketchUp · Metashape &nbsp;|&nbsp; Feb – Jun 2024</sub>

<details><summary><b>How it works</b></summary>

- UAV imagery and RTK control points → 3D terrain in Metashape; building placed in SketchUp.
- MIDAS Civil: shear force, bending moment, displacement, beam and column checks.
- 50×50 cm columns, 50×60 cm beams, 9 isolated footings at 2.0 m depth, allowable load **706.01 tf**.

</details>
</td>
</tr>
</table>

Built my own 2D FEM solver and SIMP topology optimizer that match a published benchmark to within **0.002%**, and added a stress constraint that cuts L-bracket corner stress by **19–25%** at a **2–3%** stiffness cost. Rebuilt a beam surrogate around linear superposition so that, with only **20 FEM runs**, it is about **8×** more accurate than a model trained on 350 cases.

---

### Education

| | School | Degree | |
|---|---|---|---|
| 🎓 | **National Chung Hsing University (NCHU)** | B.S. in Civil Engineering | Feb 2023 – Jun 2026 |
| 🌱 | **National Chung Hsing University (NCHU)** | B.S. program, Soil and Environmental Sciences (transferred out) | Sep 2021 – Jan 2023 |

Started in the Dept. of Soil and Environmental Sciences, then transferred into Civil Engineering via competitive qualification in Feb 2023. Final four-semester GPA **4.00 / 4.30**. Relevant coursework: Theory of Elasticity (graduate, A), Probability Approach to Structural Engineering (graduate, A+), Dynamics (A+), Mechanics of Materials (A-), Machine Learning (A), Artificial Intelligence (A+).

---

### Honors

| | Award | |
|---|---|---|
| 🏅 | **Mr. Guang-Cai Zhu Memorial Scholarship** — Chinese Institute of Civil and Hydraulic Engineering (CICHE) | Nov 2025 |
| 📜 | **Academic Excellence Award (Dean's List)**, NCHU — 3rd of 47 in Civil Engineering, Fall 2024 | Apr 2025 |
| 🏗️ | **Industry-Sponsored Academic Scholarships** — Earthpower Construction, Kong Chou Education Foundation, Hongfa Engineering Consulting | 2025 |
| 💻 | **Honorable Mention**, NCHU Programming Contest | Dec 2021 |

---

### Skills & Tools

<p>
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=python,matlab,autocad,sketchup,git,github,vscode&perline=10" height="48" alt="Python, MATLAB, AutoCAD, SketchUp, Git, GitHub, VS Code" /></a>
  <img src="assets/midas-civil.svg" height="48" alt="MIDAS Civil" />
</p>

**Engineering Software** &nbsp;`MIDAS Civil` &nbsp; `AutoCAD` &nbsp; `SketchUp`

**Methods** &nbsp;`FEM` &nbsp; `SIMP topology optimization` &nbsp; `adjoint sensitivity` &nbsp; `neural-network surrogates`

**Python** &nbsp;`NumPy` &nbsp; `SciPy` &nbsp; `Matplotlib`

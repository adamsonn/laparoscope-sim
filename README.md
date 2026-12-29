# Interactive Laparoscopic Camera State-Space Simulator

**Live Demo:** https://adamsonn.github.io/laparoscope-sim/

Interactive real-time browser simulation accompanying *"A State-Space Model for Laparoscopic Camera Control: Proposal for Real-Time Measures for Anatomical Identification and Safety."*

## Features
- **Lagrangian Rigid-Scope Physics**: Real-time RK4 integration of a 10 mm rigid laparoscope pivoting about a trocar fulcrum, including variable rotational inertia $I(r)$, center-of-mass $s_c(r)$, gravity, trocar Coulomb/viscous friction, pneumoperitoneum force, abdominal-wall stiffness/damping, and tissue contact springs.
- **Synchronized Dual Views**:
  - **3D Scene View** (orbit + zoom) with abdominal wall, trocar pivot, scope shaft + camera head, center-of-mass marker, camera frustum, trajectory trail, and schematic cholecystectomy anatomy.
  - **Laparoscope Camera View** (70° FOV circular endoscopic monitor) with 0° and 30° optics, live roll ($\psi$), toggleable organ-recognition distance HUD, and green/yellow/red safety-zone bezel.
- **Controller & Disturbances**: Toggle the gain-scheduled PID controller, lock/unlock axial depth $r$ to compare 1-DOF tilt stability vs. full 6-state coupled dynamics, toggle the directional safety-zone governor (active constraint), and apply lateral/tilt/axial bump disturbances.

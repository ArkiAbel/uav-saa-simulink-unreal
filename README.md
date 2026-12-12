# UAV Sense and Avoid – Simulink & Unreal Engine

A UAV collision avoidance simulation framework integrating MATLAB/Simulink, Unreal Engine 5 and Cesium ion.

Developed as part of my BSc thesis at the Faculty of Information Technology and Bionics, Pázmány Péter Catholic University (PPKE ITK), Hungary, 2026.

**Author:** Ábel Árki  
**Supervisor:** Dr. Tamás Zsedrovits

## Project overview

The primary objective of this project is to modernize an existing FlightGear-based UAV Sense and Avoid (SAA) simulation environment by migrating its visualization layer to Unreal Engine 5 while preserving and integrating the existing state estimation and collision avoidance algorithms.

MATLAB/Simulink handles the numerical computations, flight scenarios, state estimation and collision avoidance decisions, while Unreal Engine provides the 3D visualization and virtual camera images.

## Key features

- MATLAB/Simulink and Unreal Engine co-simulation
- Geospatial visualization using Cesium ion
- Owncraft and intruder flight scenarios
- Geometry-based substitute camera model (`camera_dummy`)
- Simulated measurement noise and pixel quantization
- Integration of the existing EKF-based state estimation
- TTC and EMD-based collision risk evaluation
- Collision avoidance trajectory selection
- 2D and 3D trajectory visualization
- Local and remote GPU-accelerated execution

## Software environment

| Component | Version |
|---|---|
| MATLAB / Simulink | R2024b |
| Unreal Engine | 5.3.2 |
| Cesium for Unreal | 2.1.0 |
| 3DScope | 4.1.1 |

The project uses Aerospace Blockset, Aerospace Toolbox, Simulink 3D Animation and Computer Vision Toolbox. Additional dependencies may be required by the inherited model.

## Getting started

1. Clone the repository.
2. Open MATLAB R2024b.
3. Set `MatlabProjects` as the current working directory.
4. Add the required project directories and 3DScope dependency to the MATLAB path.
5. Configure Cesium ion authentication using your own access token.
6. Open `SAA_SIL_UE1.slx`.
7. Configure the desired flight scenario and run the simulation.

## Performance

A 100-second simulation was evaluated on two hardware configurations:

| Configuration | Execution time | Real-time factor |
|---|---:|---:|
| Local – NVIDIA GTX 1050 | ~980 s | 0.102 |
| Remote Docker – NVIDIA RTX 3090 | ~410 s | 0.244 |

The remote workstation achieved an approximately 2.4x speedup. Neither configuration achieved real-time execution.

## Current limitations

The current collision avoidance simulation uses a geometry-based substitute camera model rather than measurements extracted from rendered images.

Further validation of the state estimation and collision avoidance decisions is required. The framework is intended for research and simulation purposes and is not validated for operational flight safety.

## Future work

- Integration of the actual image processing algorithm
- Improved aircraft geometry and camera calibration
- Integration of a custom Cessna aircraft model
- Extended collision avoidance validation
- Simulation performance optimization
- Distributed visualization
- Hardware-in-the-loop (HIL) testing

## Acknowledgements

This project builds upon previous UAV Sense and Avoid research conducted at PPKE ITK.

Special thanks to Dr. Tamás Zsedrovits for his supervision and technical guidance, and to András Attila Sulyok for his previous work on the containerized simulation environment.

# UAV Sense and Avoid – Simulink & Unreal Engine

Scroll down for a summary in Hungarian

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

## Simulation screenshots

### Final Simulink architecture

![Simulink architecture](screenshots/final_block_all.png)

### Local simulation

![Local simulation](screenshots/screen_local.png)

### Remote Docker execution

![Remote execution](screenshots/screen_docker_run.png)


---

## Magyar nyelvű összefoglaló

### A projektről

A projekt a Pázmány Péter Katolikus Egyetem Információs Technológiai és Bionikai Karán (PPKE ITK) készült 2026-os BSc-szakdolgozatomhoz tartozik.

**A szakdolgozat címe:** Repülőgép-ütközéselkerülési szimuláció fejlesztése Simulink és Unreal Engine integrációjával

**Készítette:** Árki Ábel  
**Témavezető:** Dr. Zsedrovits Tamás

A fejlesztés célja egy korábbi, FlightGear-alapú, vizuális ütközéselkerülési (Sense and Avoid – SAA) szimulációs környezet modernizálása volt. A megvalósított rendszer a MATLAB/Simulink és az Unreal Engine 5 társszimulációjára épül, a Cesium ion integrációjával pedig valós földrajzi környezetben is lehetővé teszi a repülési forgatókönyvek vizsgálatát.

### A fejlesztés főbb eredményei

- A korábbi FlightGear-alapú vizualizáció leváltása Unreal Engine 5-re.
- A meglévő becslési és ütközéselkerülési algoritmusok integrációja.
- A koordináta-rendszerek és az adatáramlás összehangolása.
- Geometriai leképezésen alapuló helyettesítő kameramodell (`camera_dummy`) fejlesztése, mérési zaj és képpontkvantálás figyelembevételével.
- Repülési forgatókönyvek, becslési eredmények és kitérőmanőverek vizualizációja.
- Lokális és távoli, GPU-gyorsított Docker-környezetben történő futtatás tesztelése.

### A projekt jelenlegi állapota

Az elkészült rendszer alkalmas a meglévő ütközéselkerülési lánc működésének demonstrálására és további vizsgálatára. A tényleges képfeldolgozás helyett jelenleg egy helyettesítő kameramodell biztosítja a becsléshez szükséges mérési adatokat.

A képfeldolgozó algoritmus integrációja, a kitérési döntések megbízhatóságának további vizsgálata, a valós idejű működés elérése és a hardver-in-the-loop (HIL) tesztelés a projekt jövőbeli fejlesztési irányai.

A repository célja a szakdolgozat során kialakított szimulációs környezet dokumentálása, reprodukálhatóságának elősegítése és a későbbi kutatási, fejlesztési munkák támogatása.

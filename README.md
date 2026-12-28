# Shourya Aggarwal — Engineering Portfolio

B.Tech Automation & Robotics, USAR (GGSIPU), Class of 2029.
Lead Designer — Formula Student Car Society (BAJA SAEINDIA 2027 & SUPRA SAEINDIA 2028).

[shouryaagg39@gmail.com](mailto:shouryaagg39@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shourya-aggarwal-0485ab378/) · [Live Portal](https://shourya1290.github.io/shourya-robotics-portfolio/) · [Resume (PDF)](docs/Shourya_Aggarwal_Resume_1Page.pdf) · [CV (PDF)](docs/Shourya_Aggarwal_CV_Detailed.pdf)

This repository collects screenshots, technical notes, and links for my CAD, vehicle design, robotics simulation, and ML/control projects. Some underlying code repositories are currently private while being prepared for public release.

---

## Flagship Projects

### 1. BAJA SAEINDIA 2027 — mBAJA 4WD Off-Road Vehicle
*Role: Lead Designer, Formula Student Car Society (active 2027 race focus) · Fusion 360, Three.js*

- Built the 4130 Chromoly tubular roll cage (43.8 kg in CAD before gussets/welds) and organized a 23-subassembly master layout (18 global parameters, 48 hardpoints).
- Assembled a jointed kinematic master (61 moving parts, 70 Fusion joints, 11 motion links from CVT to hubs and steering rack) covering 101.1 mm of wheel travel; cut interference pairs from 462 down to 29 across 1,711 checked pairs.
- Packaged a Honda GX430T, CVTech Powerbloc 50 CVT (214 mm center distance), custom 2-stage spur gearbox, dog-clutch transfer, 3.00:1 diffs, and a 4130 propshaft (OD 38.1 × 2.0 mm, whirling critical-speed SF = 4.51). Target balance: 45/55% F/R, 300+ mm clearance.
- **Current status / limitations:** CAD and analytical packaging stage. 29 interference pairs are still open (mostly fastener/fit clearances under revision), and there is no physical weldment or FEA sign-off yet.

| 3/4 View | X-Ray Suspension | Front Double-Wishbone | Rear Double-Wishbone |
| :---: | :---: | :---: | :---: |
| ![Baja Hero](screenshots/baja-sae/baja_live_01_hero.png) | ![Baja X-Ray](screenshots/baja-sae/baja_live_02_xray.png) | ![Baja Front](screenshots/baja-sae/baja_live_04_front_dw.png) | ![Baja Rear](screenshots/baja-sae/baja_live_05_rear_dw.png) |

---

### 2. SUPRA SAEINDIA 2028 — Formula Student IC600 Aero
*2028 competition target · Fusion 360, MuJoCo, URDF, React*

- 8-subsystem, 735-part vehicle assembly targeting 217.5 kg dry / 297.7 kg wet, powered by a restricted Honda CBR600RR (71 kW peak), 45.4/54.6% F/R weight split, Drexler LSD, and Hoosier 16×7.5-10 R25B tires.
- Checked hardpoint alignment against the master table (82 points), static clearance across 12 critical pairs, and static tilt stability (63.35° vs. 60° IN11.2.2 target).
- Built a 14-DOF transient and QSS lap-time model (energy conservation error 0.05%, skidpad parity 1.88%) with an analytical aero map (`CL·A = 2.81 m²`, `L/D = 2.47`) and Al 7075-T6 pedal-box sizing (SF = 3.72 at 2,000 N). Exported to MuJoCo MJCF and URDF.
- **Current status / limitations:** Aero numbers come from an analytical map pending 3D CFD validation. No physical chassis build has started yet.

| Chase View | Top View |
| :---: | :---: |
| ![FSAE Main](screenshots/fsae-live/live-01-main.png) | ![FSAE Top](screenshots/fsae-live/live-02-top.png) |

---

### 3. [RoboLab Suite](https://github.com/shourya1290/robolab-suite) — SLAM, 6-DOF Arm & Multi-AMR Swarm
*TypeScript Monorepo, Three.js, Canvas 2D, Vitest*

- **Atlas SLAM:** 2D/3D indoor LiDAR occupancy mapping (Bayesian log-odds), EKF localization with Mahalanobis gating, MCL particle filter, A*/Dijkstra/Bug2 planning, and frontier exploration.
- **Nexus 6-DOF:** Serial arm FK/Jacobian/IK (damped least squares + Rodrigues CCD), RRT* 3D obstacle avoidance, LSPB/Quintic trajectories, and G-Code/URScript export snippets.
- **FleetHive 3D:** Multi-AMR warehouse scheduling with 4D Space-Time A* reservations, ISO 3691-4 safety stop/slowdown zones, battery charging dispatch, and strategy sweeps (`nearest`, `battery`, `priority`, `auction`).

| Hub | Atlas SLAM | Nexus 6-DOF | FleetHive 3D |
| :---: | :---: | :---: | :---: |
| ![Hub](screenshots/robolab-suite/live-01-hub.png) | ![SLAM](screenshots/robolab-suite/live-04-slam.png) | ![Nexus](screenshots/robolab-suite/live-02-nexus.png) | ![Hive](screenshots/robolab-suite/live-03-hive.png) |

---

### 4. [Datum Robotics](https://github.com/shourya1290/datum-robotics) — 3D Legged & Arm URDF Playgrounds + ROS 2
*Three.js, Rapier3D, URDF, ROS 2 Jazzy, Docker*

- **Legs Lab:** Hex-18 hexapod, Quad-12 quadruped, and Bip-14 humanoid with closed-form leg IK, ZMP preview control, Bézier swing gaits, support polygon display, and Rapier ragdoll fall testing.
- **Arm Bench:** Kestrel-4/5/6 articulated arms and Gantry-S4 SCARA with DLS IK, manipulability readouts, and pick-and-place scenes.
- Paired with a ROS 2 Jazzy workspace (`rosbridge_suite`, `robot_state_publisher`, parity tests).
- **Tradeoff:** Joints are driven kinematically in the browser while Rapier handles world collisions and ragdoll physics rather than full torque-controlled whole-body dynamics.

| Legs Lab | Quad-12 Stairs | Bip-14 Humanoid | Hex-18 X-Ray |
| :---: | :---: | :---: | :---: |
| ![Legs](screenshots/datum-robotics/live-01-legs-lab.png) | ![Quad](screenshots/datum-robotics/live-02-quad12-stairs.png) | ![Bip](screenshots/datum-robotics/live-03-bip14-humanoid.png) | ![Hex](screenshots/datum-robotics/live-04-hex18-rocks-xray.png) |

---

### 5. Powered Rocket Landing — PPO vs. CEM vs. Classical PD *(demo screenshots; code private)*
*Python, PyTorch, Stable-Baselines3, Three.js*

- Planar 3-DOF booster-landing benchmark testing 146-param tanh MLP policies across 30,000 test episodes on identical dynamics (landing box: `|x| ≤ 15 m, |vy| ≤ 4 m/s, |vx| ≤ 2 m/s, |θ| ≤ 5.7°`).
- **L2 results** (40% min-throttle deadband, 0.15 s lag, 20°/s gimbal limit, wind, sensor noise): **PPO** landed **99.36%–99.99%**, **CEM** landed **99.11%–99.84%** (~700–1,000 kg less fuel), and a val-tuned **PD** baseline landed **25.18%**.
- **What broke:** Classical PD struggled because it lacked gain scheduling around the 40% minimum-throttle deadband and lag; PPO used noticeably more propellant than CEM and is not formally stability-guaranteed like convex optimization.

![Stress Sweeps](screenshots/rocket-landing-rl/sweeps.png)

---

## Other Projects & Simulations

### RoboForge 2.0 — Multi-Vendor Industrial Robot Studio *(demo screenshots; code private)*
Browser workcell where multiple articulated industrial robots (**KUKA, Yaskawa/Motoman, ABB, Fanuc, Franka, UR5e**; 25 open-source models) can be spawned, taught waypoints, and programmed using Web Worker kinematics.

![RoboForge 2.0](screenshots/roboforge/live-01-roboforge20.png)

### MuJoCo 3D Lab & [Line Follower / Maze Solver Labs](https://github.com/shourya1290/robot-labs)
Browser-native 1000 Hz `@mujoco/mujoco` WASM worker (~1.01× RTF) for 3D PID line following and LSRB maze solving, plus 240 Hz TypeScript simulators for spline tracks, PID auto-tuning, and Micromouse (Flood Fill, DFS, A*).

| MuJoCo Line Follower | MuJoCo Line Maze | 240 Hz Line Follower | 240 Hz Grid Maze |
| :---: | :---: | :---: | :---: |
| ![MuJoCo LF](screenshots/mujoco-lab/live-01-line-follower.png) | ![MuJoCo Maze](screenshots/mujoco-lab/live-02-line-maze.png) | ![LF](screenshots/robot-labs/line-follower.png) | ![Grid Maze](screenshots/robot-labs/grid-maze.png) |

### Robot Playground — Multi-Robot LiDAR & SLAM *(demo screenshots; code private)*
2D physics playground comparing differential-drive, coverage cleaner, Mecanum warehouse AMR, and Ackermann delivery rover robots with 10 Hz LiDAR raycasting, occupancy mapping, and A* autopilot.

| Squarobot | Home Cleaner | Warehouse AMR | Delivery Rover |
| :---: | :---: | :---: | :---: |
| ![Squarobot](screenshots/robot-playground/live-01-squarobot.png) | ![Cleaner](screenshots/robot-playground/live-02-home-cleaner.png) | ![AMR](screenshots/robot-playground/live-03-warehouse-amr.png) | ![Rover](screenshots/robot-playground/live-04-delivery-rover.png) |

### ARES-6 Mars Rover Lab *(demo screenshots; code private)*
React 19 + Three.js / R3F simulation with a Martian heightfield, 6-wheel rocker-bogie kinematics, weighted A* path planning with Chaikin smoothing, geometric NavCam views (FPV/BBox/Seg/Depth), and a 1,200 Wh power model.

| Overview | Chase Segmentation | Mast Depth | Cinema View |
| :---: | :---: | :---: | :---: |
| ![Rover Main](screenshots/mars-rover-sim/live-01-main.png) | ![Rover Seg](screenshots/mars-rover-sim/live-02-chase-segment.png) | ![Rover Depth](screenshots/mars-rover-sim/live-03-mast-depth.png) | ![Rover Cinema](screenshots/mars-rover-sim/live-04-cinema.png) |

### LithoForge — 3D Semiconductor Fabrication Walkthrough *(demo screenshots; code private)*
Educational 9-stage wafer-to-package 3D simulator (deposition, lithography, etch, doping, M1–M3 interconnects, dicing, 8×8 packaging) with a WebSocket control bridge.

| Cleanroom | Photolithography | Interconnects | Packaging |
| :---: | :---: | :---: | :---: |
| ![Litho Main](screenshots/lithoforge/live-01-main.png) | ![Photo](screenshots/lithoforge/live-02-photolithography.png) | ![Interconnects](screenshots/lithoforge/live-03-interconnects.png) | ![Packaging](screenshots/lithoforge/live-04-packaging.png) |

### 2D U-Net Brain Tumor MRI Segmentation *(learning project; code private)*
From-scratch PyTorch U-Net (7.76M params, BatchNorm, Soft Dice loss) on 3,064 T1-CE MRI slices (233 patients, Figshare) using `StratifiedGroupKFold` grouped by patient ID. Held-out test Dice: **0.7275** per patient (`Meningioma 0.8289`, `Pituitary 0.8275`, `Glioma 0.6158`).
- **Limitations:** Glioma Dice lags significantly due to diffuse boundaries; dataset has no healthy tumor-free slices, so this is strictly a learning project and not for clinical use.

| Training Curves | Best Case | Median Case | Worst Case |
| :---: | :---: | :---: | :---: |
| ![Curves](screenshots/brain-tumor-unet/phase3_training_curves.png) | ![Best](screenshots/brain-tumor-unet/test_best.png) | ![Median](screenshots/brain-tumor-unet/test_median.png) | ![Worst](screenshots/brain-tumor-unet/test_worst.png) |

### Additional CAD & Hardware Work
- **6-DOF Robotic Arm (Fusion 360)** — Articulated manipulator with constrained revolute joints and kinematics.
- **3D V6 Engine Assembly *(Year 1, Semester 1)*** — Complete reciprocating engine CAD assembly.
- **Four-Tendon-Driven Octopus Tentacle Arm** — Bio-inspired compliant continuum arm CAD design.
- **Modular Conveyor System** — Expandable conveyor belt assembly for robotic workcells.
- **Autonomous Fixed-Wing UAV Concept** & **OpenRocket Flight Simulation**.
- **Toyota Supra Concept Design** & **Hybrid Cycloidal–Planetary Drive**.
- **Hardware:** 16-ch Line Follower (Arduino Nano, TB6612FNG — 2nd Place, USAR), Micromouse (Pico W, custom PCB), 6+ custom PCBs incl. 14-ch TX/RX board (2-layer, Arduino Nano).

---

## Previewing This Page Locally
```bash
python3 -m http.server 8080
# Open http://localhost:8080
```

## License
MIT — see [LICENSE](LICENSE).

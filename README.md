# Shourya Aggarwal — Robotics, Simulation & Automotive Engineering Portfolio

**B.Tech Automation & Robotics (USAR, GGSIPU · CGPA 8.51 · Expected May 2029)**
**Lead Designer — Formula Student Car Society (BAJA SAEINDIA 2027 & SUPRA SAEINDIA 2028)**
[shouryaagg39@gmail.com](mailto:shouryaagg39@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shourya-aggarwal-0485ab378/) · [1-Page Resume (PDF)](docs/Shourya_Aggarwal_Resume_1Page.pdf) · [Detailed CV (PDF)](docs/Shourya_Aggarwal_CV_Detailed.pdf)

> Recruiter-ready showcase of robotics simulations, vehicle CAD/digital twins, reinforcement learning, deep learning computer vision, and industrial automation projects. Every screenshot in this repository is a verified capture from real running builds — zero fabricated renders or metrics.

---

## Quick Navigation

| # | Project | Domain | Stack | Run Locally |
| ---: | :--- | :--- | :--- | :--- |
| 1 | [BAJA SAEINDIA 2027 (mBAJA 4WD)](#1-baja-saeindia-2027--mbaja-4wd-off-road-vehicle) | Automotive CAD & Kinematics | Fusion 360, Three.js, React | `npm install && npm run dev` |
| 2 | [SUPRA SAEINDIA 2028 (IC600 Aero)](#2-supra-saeindia-2028--formula-student-ic600-aero) | Vehicle Dynamics & Digital Twin | Fusion 360, MuJoCo, React | Static Vite Bundle |
| 3 | [RoboForge 2.0](#3-roboforge-20--multi-vendor-industrial-robot-studio) | Industrial Robotics | React, Three.js, Web Workers | `npm install && npm run dev` |
| 4 | [RoboLab Suite (`Atlas SLAM` · `Nexus 6-DOF` · `FleetHive 3D`)](#4-robolab-suite--slam-6-dof-arm--multi-amr-swarm) | Robotics & Autonomy | TypeScript, Three.js, Canvas 2D | `npm install && npm run build` |
| 5 | [Datum Robotics (3D Robotic Lab)](#5-datum-robotics--3d-legged--arm-urdf-playgrounds--ros-2) | Legged/Arm IK & ROS 2 | Three.js, Rapier3D, ROS 2 Jazzy | `npm run dev:legs` / `dev:arm` |
| 6 | [Robot Playground](#6-robot-playground--multi-robot-lidar--slam) | Multi-Robot Autonomy | React, TypeScript, Python WS | Backend WS / Static Snapshots |
| 7 | [MuJoCo 3D Lab](#7-mujoco-3d-lab--1000-hz-wasm-physics) | Rigid-Body Sim (WASM) | `@mujoco/mujoco`, Web Workers | `npm install && npm run dev` |
| 8 | [Line Follower Lab & Maze Solver Lab](#8-line-follower-lab--maze-solver-lab) | Classical Control & Search | TypeScript, 240 Hz Core | `npm run dev:line-follower` |
| 9 | [ARES-6 Mars Rover Lab](#9-ares-6--autonomous-mars-rover-navigation-lab) | Autonomous Navigation | React 19, R3F, Three.js | `npm install && npm run dev` |
| 10 | [LithoForge Lab](#10-lithoforge-lab--3d-semiconductor-fabrication) | 3D Process Simulation | React, Three.js, WebSockets | `npm install && npm run dev` |
| 11 | [Rocket Landing RL](#11-learned-powered-rocket-landing--ppo-vs-cem-vs-pd) | RL & Optimal Control | Python, PyTorch, SB3, Three.js | `pytest` + `gates/check.py` |
| 12 | [Brain Tumor U-Net](#12-2d-u-net-brain-tumor-mri-segmentation) | Deep Learning / CV | PyTorch, h5py, scikit-learn | `python src/evaluate.py` |

---

## 1. BAJA SAEINDIA 2027 — mBAJA 4WD Off-Road Vehicle
Lead Designer at the Formula Student Car Society (USAR, GGSIPU) — **active 2027 race focus**.
- **4130 Chromoly tubular roll cage** (43.8 kg) in Fusion 360 + 23-subassembly parametric master layout (18 global parameters, 48 hardpoints, fully constrained sketches).
- **Kinematic jointed master assembly:** 61 movable components, 70 native Fusion joints, 11 motion links (CVT → 2-stage spur gearbox → propshaft → diffs → 4 hubs + rack-and-pinion); **101.1 mm** wheel travel; unintended clashes cut **462 → 29** across 1,711 pairs *(remaining 29 scoped as fastener/fit clearances under revision)*.
- **4WD drivetrain packaging:** Honda GX430T, CVTech Powerbloc 50 CVT (214 mm C/C), custom 2-stage spur gearbox, dog-clutch 1:1 transfer, 3.00:1 diffs, 4130 propshaft (OD 38.1 × 2.0 mm, whirling critical-speed SF = 4.51), targeting 45/55% F/R balance & 300+ mm clearance *(CAD/analytical stage)*.

| Hero 3/4 View | X-Ray Suspension | Front Double-Wishbone | Rear Double-Wishbone |
| :---: | :---: | :---: | :---: |
| ![Baja Hero](screenshots/baja-sae/baja_live_01_hero.png) | ![Baja X-Ray](screenshots/baja-sae/baja_live_02_xray.png) | ![Baja Front](screenshots/baja-sae/baja_live_04_front_dw.png) | ![Baja Rear](screenshots/baja-sae/baja_live_05_rear_dw.png) |

---

## 2. SUPRA SAEINDIA 2028 — Formula Student IC600 Aero
2028 competition target — **8-subsystem, 735-part digital twin** (`217.5 kg` dry / `297.7 kg` wet target, Honda CBR600RR `71.0 kW`, `45.4/54.6%` F/R, Drexler LSD, Hoosier 16×7.5-10 R25B).
- Matched master hardpoint table (82 points), 0 static interferences across 12 critical pairs, **63.35°** static tilt (> 60° IN11.2.2 target).
- 14-DOF transient & QSS vehicle dynamics validation (**0.05%** braking energy-conservation error, **1.88%** skidpad parity), analytical aero map (`CL·A = 2.81 m²`, `L/D = 2.47`, pending CFD), Al 7075-T6 pedal box (`SF = 3.72` at `2,000 N`), exported to **MuJoCo MJCF & URDF**.

| Chase Telemetry View | Top View |
| :---: | :---: |
| ![FSAE Main](screenshots/fsae-live/live-01-main.png) | ![FSAE Top](screenshots/fsae-live/live-02-top.png) |

---

## 3. RoboForge 2.0 — Multi-Vendor Industrial Robot Studio
Multi-robot browser studio where users spawn, teach, and program multiple articulated industrial robots simultaneously from **KUKA, Yaskawa/Motoman, ABB, Fanuc, Franka, and Universal Robots (UR5e)** (25 open-source robot models) with Web Worker kinematics, trajectory planning, and workcell environments.

![RoboForge 2.0](screenshots/hermes-agent-lab/live-01-roboforge20.png)

---

## 4. RoboLab Suite — SLAM, 6-DOF Arm & Multi-AMR Swarm
Three-engine client-side TypeScript monorepo:
- **Atlas SLAM:** 2D/3D indoor LiDAR occupancy mapping (Bayesian log-odds), Joseph-form EKF w/ Mahalanobis gating, MCL particle filter, A*/Dijkstra/Bug2, and BFS frontier exploration.
- **Nexus 6-DOF:** Serial manipulator FK/Jacobian/IK (DLS w/ null-space bias & Rodrigues CCD), RRT* 3D planning, LSPB/Quintic trajectories, torque estimator, and G-Code/URScript/MoveIt export.
- **FleetHive 3D:** Multi-AMR warehouse swarm logistics engine with 4D Space-Time A* reservation tables, ISO 3691-4 safety zones, battery dispatch, and CRN strategy benchmarking.

| Suite Hub | Atlas SLAM | Nexus 6-DOF | FleetHive 3D Swarm |
| :---: | :---: | :---: | :---: |
| ![Hub](screenshots/robolab-suite/live-01-hub.png) | ![SLAM](screenshots/robolab-suite/live-04-slam.png) | ![Nexus](screenshots/robolab-suite/live-02-nexus.png) | ![Hive](screenshots/robolab-suite/live-03-hive.png) |

---

## 5. Datum Robotics — 3D Legged & Arm URDF Playgrounds + ROS 2
Three.js + Rapier3D + shared URDF playgrounds paired with a **ROS 2 Jazzy** workspace (`rosbridge_suite`, `robot_state_publisher`, golden-parity tests):
- **Legs Lab:** `Hex-18` hexapod, `Quad-12` quadruped, `Bip-14` humanoid (closed-form 3/6-DOF IK, ZMP preview control, Bézier swing gaits, support polygon, ragdoll fall).
- **Arm Bench:** `Kestrel-4/5/6` articulated arms & `Gantry-S4` SCARA (DLS IK, manipulability gauges, pick-and-place).

| Legs Lab | Quad-12 Stairs | Bip-14 Humanoid | Hex-18 X-Ray |
| :---: | :---: | :---: | :---: |
| ![Legs](screenshots/datum-robotics/live-01-legs-lab.png) | ![Quad](screenshots/datum-robotics/live-02-quad12-stairs.png) | ![Bip](screenshots/datum-robotics/live-03-bip14-humanoid.png) | ![Hex](screenshots/datum-robotics/live-04-hex18-rocks-xray.png) |

---

## 6. Robot Playground — Multi-Robot LiDAR & SLAM
Interactive 2D multi-robot physics & autonomy playground comparing **Squarobot** (diff-drive), **Home Cleaner** (coverage), **Warehouse AMR** (Mecanum), and **Delivery Rover** (Ackermann) with 10 Hz LiDAR raycasting, occupancy-grid SLAM, odometry drift, and A* autopilot.

| Squarobot | Home Cleaner | Warehouse AMR | Delivery Rover |
| :---: | :---: | :---: | :---: |
| ![Squarobot](screenshots/robot-playground/live-01-squarobot.png) | ![Cleaner](screenshots/robot-playground/live-02-home-cleaner.png) | ![AMR](screenshots/robot-playground/live-03-warehouse-amr.png) | ![Rover](screenshots/robot-playground/live-04-delivery-rover.png) |

---

## 7. MuJoCo 3D Lab — 1000 Hz WASM Physics
Browser-native **1000 Hz `@mujoco/mujoco` WASM** physics worker (~1.01× real-time factor) running a 3D Adaptive PID Line Follower and a 3D LSRB Line Maze Solver with zero backend latency.

| 3D Line Follower | Chase Camera | 3D LSRB Line Maze |
| :---: | :---: | :---: |
| ![MuJoCo LF](screenshots/mujoco-lab/live-01-line-follower.png) | ![MuJoCo Chase](screenshots/mujoco-lab/live-03-line-follower-chase.png) | ![MuJoCo Maze](screenshots/mujoco-lab/live-02-line-maze.png) |

---

## 8. Line Follower Lab & Maze Solver Lab
Zero-backend **240 Hz TypeScript** simulators: Catmull-Rom spline & bitmap tracks, back-EMF torque droop, tire slip, PID auto-tune, Web Worker JS mode, plus B1 Line Maze (`L/S/R/B` folding) and B2 Micromouse (Flood Fill, DFS, A* w/ sensor noise & encoder drift).

| Line Follower | Line Maze | Grid Maze (Micromouse) |
| :---: | :---: | :---: |
| ![LF](screenshots/robot-labs/line-follower.png) | ![Line Maze](screenshots/robot-labs/line-maze.png) | ![Grid Maze](screenshots/robot-labs/grid-maze.png) |

---

## 9. ARES-6 — Autonomous Mars Rover Navigation Lab
React 19 + Three.js / R3F simulation with C1 Martian heightfield, 6-wheel rocker-bogie kinematics, 1/60 s fixed-timestep physics, 128×128 weighted A* with LOS-checked Chaikin smoothing, occlusion-checked geometric NavCam raycaster (FPV/BBox/Segmentation/Depth), and 1,200 Wh power model.

| Overview | Chase Segmentation | Mast Depth | Cinema View |
| :---: | :---: | :---: | :---: |
| ![Rover Main](screenshots/mars-rover-sim/live-01-main.png) | ![Rover Seg](screenshots/mars-rover-sim/live-02-chase-segment.png) | ![Rover Depth](screenshots/mars-rover-sim/live-03-mast-depth.png) | ![Rover Cinema](screenshots/mars-rover-sim/live-04-cinema.png) |

---

## 10. LithoForge Lab — 3D Semiconductor Fabrication
Interactive 9-stage wafer-to-package educational 3D simulator (substrate → deposition → photolithography → etch → doping → M1–M3 interconnects → dicing → 8×8 micro-bump packaging → Aethel-X1 explorer) with RFC 6455 WebSocket bridge and automated geometry/protocol tests.

| Cleanroom Overview | Photolithography | Metal Interconnects | Packaging |
| :---: | :---: | :---: | :---: |
| ![Litho Main](screenshots/lithoforge/live-01-main.png) | ![Photo](screenshots/lithoforge/live-02-photolithography.png) | ![Interconnects](screenshots/lithoforge/live-03-interconnects.png) | ![Packaging](screenshots/lithoforge/live-04-packaging.png) |

---

## 11. Learned Powered Rocket Landing — PPO vs. CEM vs. PD
Planar 3-DOF reusable-booster landing benchmark evaluating **146-param tanh MLP policies** across **30,000 sealed Monte Carlo episodes** (landing box: `|x| ≤ 15 m, |vy| ≤ 4 m/s, |vx| ≤ 2 m/s, |θ| ≤ 5.7°`).
- **PPO L2:** **99.36%–99.99%** landed (0 vertical/tilt/spin failures across 30,000 episodes).
- **CEM L2:** **99.11%–99.84%** landed (~700–1,000 kg less propellant than PPO).
- **Classical PD L2 (val-tuned):** **25.18%** landed (40% min-throttle deadband + 0.15 s lag + 20°/s gimbal limit).

| Stress Sweeps |
| :---: |
| ![Sweeps](screenshots/rocket-landing-rl/sweeps.png) |

---

## 12. 2D U-Net Brain Tumor MRI Segmentation
From-scratch PyTorch 2D U-Net (`7.76M` params, BatchNorm, Soft Dice loss) trained on `3,064` T1-CE MRI slices (`233` patients, Figshare) with leakage-free **StratifiedGroupKFold** merging 18 patient-ID suffix-variant groups. *Educational learning project — not a medical device.*
- **Held-out test set (440 slices, 32 patients):** Mean Patient Dice **`0.7275`**, Mean Slice Dice **`0.7302`** (`Meningioma 0.8289`, `Pituitary 0.8275`, `Glioma 0.6158`).

| Training Curves | Best Case | Median Case | Worst Case (Failure Analysis) |
| :---: | :---: | :---: | :---: |
| ![Curves](screenshots/brain-tumor-unet/phase3_training_curves.png) | ![Best](screenshots/brain-tumor-unet/test_best.png) | ![Median](screenshots/brain-tumor-unet/test_median.png) | ![Worst](screenshots/brain-tumor-unet/test_worst.png) |

---

## Additional Mechanical, Robotics & Aerospace CAD
- **6-DOF Robotic Arm (Fusion 360)** — Articulated manipulator with constrained revolute joints & kinematics.
- **3D V6 Engine Assembly *(Year 1, Semester 1)*** — Complete reciprocating engine CAD assembly.
- **Four-Tendon-Driven Octopus Tentacle Robotic Arm** — Bio-inspired compliant continuum arm.
- **Modular Conveyor System** — Expandable automation conveyor belt CAD assembly.
- **Autonomous Fixed-Wing UAV Concept** & **OpenRocket Flight Simulation**.
- **Toyota Supra Concept Design** & **Hybrid Cycloidal–Planetary Drive**.

---

## How to Run Any Project Locally (Recruiter Quickstart)

Prerequisites: **Node.js 20+** (for web/3D sims), **Python 3.11+** (for RL/ML projects).

```bash
# Clone any standalone project repo (e.g., robolab-suite, datum-robotics, robot-labs)
git clone https://github.com/shourya1290/<repo-name>.git
cd <repo-name>

# For TypeScript / Three.js / Vite simulations:
npm install
npm run build
npm run preview   # Opens local production build in browser

# For Python RL / ML projects (rocket-landing-rl, brain-tumor-unet):
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

To preview this static recruiter portal locally:
```bash
python3 -m http.server 8080
# Open http://localhost:8080
```

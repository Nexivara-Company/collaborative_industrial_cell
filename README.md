<div align="center">

# Robotic Can Packing Cell · MuJoCo Simulation

**Vision-guided, collaborative pick-and-pack of jam cans from a moving conveyor**

![Simulation](https://img.shields.io/badge/simulation-MuJoCo-2f6fb0)
![Status](https://img.shields.io/badge/status-v0.2%20vision--guided-1f8a4c)
![Robots](https://img.shields.io/badge/cell-1%20and%202%20cobots-6a4ce2)
![Source](https://img.shields.io/badge/source-private-555555)

<img src="media/gifs/hero_dual.gif" width="800" alt="Two collaborative robots packing jam cans from a conveyor into a shared tray, with an overhead camera pose-estimation window"/>

</div>

---

## Overview

A simulated food-grade packing cell in which **CRX-10iA-class collaborative robots** with vacuum grippers pick jam-size cans that arrive at **random positions and orientations** on a moving 50 cm conveyor (upright, upside-down or lying on their side at any angle) and pack them **upright** into a shipping tray.

The project is developed in stages, with each stage measured against the previous one:

| Stage | What it adds | Status |
|---|---|---|
| **v0.1 Baseline** | Single-robot and two-robot cells with scripted model-based control, using simulator ground truth for can poses | ✅ Done |
| **v0.2 Vision-guided** *(Scenario A)* | Overhead depth camera, belt encoder, classic pose estimation and line tracking; the robots no longer use ground truth | ✅ Done |
| **v0.3 Timing-aware planning** *(Scenario B)* | Time-parameterised multi-robot planner replacing zone interlocks | 🔜 Next |
| **v0.4 Full planning + RL scheduling** *(Scenario C)* | Configuration-time planning, cross-half help, learned pick and slot scheduling | 🗺️ Planned |

## Research purpose

Beyond the demo, the cell is a **fixed benchmark problem** for a comparative study. Perception, grasping, motion, multi-robot coordination and human-safety techniques are varied **one at a time** against the v0.2 baseline on the same randomised can streams. The study quantifies each technique's impact, computational scaling, stability conditions, robustness to sensing and model error, and its trade-offs (Pareto frontiers).

👉 **[Research plan](docs/00-research-plan.md)**: research questions, hypotheses, experiment matrix, metrics, statistics plan and validity scope.

## Key results (v0.2, vision-guided)

| | Single robot · 12-can tray | Two robots · 24-can tray |
|---|---|---|
| Random can streams fully packed | **10 / 10** (12/12 upright each) | **8 / 8** (24/24 upright each) |
| Suction misses | **0** | **0** |
| Robot-to-robot contacts | – | **0** (every geometry audited) |
| Vision error at grip (mean per stream) | **1.8–3.0 mm** | **1.9–2.8 mm** |
| Time per tray | 64–68 s (5.3–5.7 s/can) | 166–182 s (6.9–7.6 s/can) |

<sub>Results are from simulation over randomised can streams (40% lying at any yaw, 15% upside-down, 45% upright). Full tables in <a href="docs/06-results.md">Results</a>.</sub>

## Gallery

| Single-robot cell | Two-robot cell |
|---|---|
| <img src="media/gifs/single_cell.gif" width="400" alt="Single robot cell"/> | <img src="media/stills/dual_out_of_phase.png" width="400" alt="Two robots working out of phase"/> |
| **Overhead camera · pose estimation** | **Lying can: lid pick → transfer → placed upright** |
| <img src="media/gifs/vision_window.gif" width="400" alt="Camera window with tracked cans"/> | <img src="media/stills/lying_can_sequence.png" width="400" alt="Lid pick, lift and transfer, placed upright"/> |
| **Shared 24-can tray, split by robot** | **Facing robots, one belt** |
| <img src="media/stills/dual_tray.png" width="400" alt="Completed 24-can tray"/> | <img src="media/stills/dual_cell.png" width="400" alt="Two robots facing each other across the belt"/> |

Full-length videos are attached to the [Releases](../../releases) page. Cell layouts are in [Equipment and layout](docs/02-equipment-and-layout.md).

## Highlights

- **Random-pose handling.** Standing cans are picked from the top. Lying cans are picked by a lid with a horizontal approach, then rotated 90° in flight so they are placed upright.
- **Vision-guided line tracking.** A simulated overhead depth camera with realistic noise, calibration error and latency feeds a classic pose-estimation pipeline. Detections are stamped with a belt-encoder count and tracked, so the robots pick moving cans they can no longer see.
- **Touch-and-seal gripping.** The vacuum cup advances until the seal is confirmed. Placement combines the vision estimate (lateral offset) with the touch event (depth).
- **Safe collaboration.** Two facing robots share one belt and one tray using work division, zone interlocks, own-side routing and **speed and separation monitoring** on a capsule model of both arms, with **zero contacts** in every validation run.
- **Engineering rigour.** Every failure was traced to a root cause and re-validated on fresh random streams. See [Challenges and lessons](docs/07-challenges-and-lessons.md).

## Documentation

| Page | Covers |
|---|---|
| [00 · Research plan](docs/00-research-plan.md) | Purpose, research questions, hypotheses, experimental design, statistics |
| [01 · Problem and requirements](docs/01-problem-and-requirements.md) | What the cell must do |
| [02 · Equipment and layout](docs/02-equipment-and-layout.md) | Robot, gripper, conveyor, product, tray, sensors |
| [03 · Simulation model](docs/03-simulation-model.md) | Physics, conveyor, vacuum and contact modelling |
| [04 · System architecture](docs/04-architecture.md) | Control layers, robot cycle, coordination |
| [05 · Vision and line tracking](docs/05-vision.md) | Camera model, pose estimation, tracking |
| [06 · Results](docs/06-results.md) | Validation tables and charts, baseline vs vision |
| [07 · Challenges and lessons](docs/07-challenges-and-lessons.md) | Symptom → root cause → fix |
| [08 · Roadmap and scenarios](docs/08-roadmap.md) | Scenarios A/B/C and reinforcement learning, with targets |
| [09 · Limitations](docs/09-limitations.md) | What the simulation does not (yet) capture |
| [📄 Baseline technical report (PDF)](reports/baseline-report-v0.1.pdf) | Full v0.1 report |

## Tech stack

`MuJoCo` · `Python` · `NumPy` · `SciPy` · damped least-squares inverse kinematics · min-jerk trajectories · depth-image processing · multi-robot coordination · speed and separation monitoring

## Source code

The implementation (controllers, vision pipeline, coordination logic, scene generation and validation tooling) is kept in a **private repository**. This repository documents the design, results and roadmap. Demos, technical walkthroughs or collaboration are available on request.

## Author

**Diego** · Mechatronic and Industrial Engineer (MSc Mechatronics)
<!-- Add your links: -->
[LinkedIn](#) · [Upwork](#) · [Email](#)

---

<sub>Robot models are generic, built from published link proportions of the CRX-10iA class. No vendor CAD, branding or software is used. © All rights reserved; see <a href="LICENSE">LICENSE</a>.</sub>

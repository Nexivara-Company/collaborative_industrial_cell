# 01 · Problem and requirements

[← Back to README](../README.md)

## Context

In a food plant, jam cans leave the filling and seaming line on a belt conveyor in **no particular arrangement**. The packing station at the end of the line must pick every can **while the belt is moving** and place it **upright** in a shipping tray. Manual packing is repetitive and limits throughput, which makes this a classic candidate for collaborative robots: compact, safe around people, and hygienic.

## The hard part: random pose

A can may arrive:

| Pose | Share in test streams | Why it matters |
|---|---|---|
| Upright | ~45% | Simple top pick |
| Upside-down | ~15% | Symmetric for packing, so treated as standing |
| **Lying on its side, any yaw** | ~40% | Cannot be top-picked and dropped. It must be gripped on a lid and **re-oriented by 90°** in flight |

Cans also arrive at random positions across the 50 cm belt width and at random spacing along it.

## Requirements

| # | Requirement | Single-robot cell | Two-robot cell |
|---|---|---|---|
| R1 | Robot | One 6-axis cobot, CRX-10iA class, food-grade finish | Two identical robots facing each other across the belt |
| R2 | Gripper | A proper end-of-arm tool for cans | Same on both |
| R3 | Conveyor | 50 cm wide, continuous transport | Same |
| R4 | Product | Jam-size cans, random position and pose | Same, at a higher feed rate |
| R5 | Target | Tray next to the end of the conveyor and the robot | **One shared tray**; robots fill **different spots** |
| R6 | Quality | Every can placed upright inside the tray | Same |
| R7 | Safety | No product lost | **No robot-to-robot collision** |
| R8 *(v0.2)* | Perception | Can poses from a **camera and belt encoder**, not from the simulator | Same, shared by both robots |

## Success metrics

- Cans packed upright inside the tray footprint, per random stream
- Suction misses and retries
- Robot-to-robot contacts (must be **zero**) and closest approach between the arms
- Vision estimate error at the moment of grip
- Time per tray and seconds per can

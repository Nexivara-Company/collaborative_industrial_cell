# 08 · Roadmap and scenarios

[← Back to README](../README.md)

The scripted controller is a **baseline**: fully explainable, reliable and safe, with clear headroom in throughput. Each scenario is measured against it.

Each roadmap stage also produces a **study** with confirmatory results on held-out seeds. See the [Research plan](00-research-plan.md) for the research questions, hypotheses and experiment matrix.

> Targets below are **projections** estimated from the measured baseline, not results. Each becomes a result once implemented and validated.

## Scenario A: vision + belt encoder ✅ *(v0.2, done)*

Overhead depth camera, classic pose estimation, encoder-stamped line tracking. See [Vision](05-vision.md).

| Metric | Target | **Measured** |
|---|---|---|
| Pick success | ≥ 98% | **100%** (0 misses in 18 streams) |
| Error at grip | 2–5 mm | **1.8–3.0 mm** mean per stream |
| Robot contacts | 0 | **0** |

## Scenario B: timing-only multi-robot planner 🔜 *(v0.3)*

Keep the current paths, but replace the belt and tray **zone locks** with a time-parameterised check: a robot delays or slows along its own path until the timed clearance against the other arm's committed trajectory passes. Belt halves become a soft preference.

| Metric (two robots) | Current | Target |
|---|---|---|
| Seconds per can | 6.9–7.6 | **4.0–5.0** |
| Robot idle time | high (see results) | 10–20% |
| Safety-monitor interventions | baseline | < 1% of control ticks |
| Contacts | 0 | 0 |

## Scenario C: full configuration-time planner + cross-half help 🗺️ *(v0.4)*

Sampling-based or optimised planning in configuration-time space, dynamic priority (most urgent can first), and help across the centreline when clearance is proven.

| Metric (two robots) | Target |
|---|---|
| Seconds per can | **3.2–4.0** (~1.8× a single robot) |
| Sustainable feed | 15–18 cans/min |
| R1/R2 split | close to 50/50 |
| Contacts | 0 |

## Reinforcement learning on top of B and C

The planner answers *"can this robot move now without hitting the other one?"*; reinforcement learning answers *"what should each robot do next?"*. Safety stays outside the learned policy.

| Idea | Effect |
|---|---|
| Pick and slot scheduling | Removes poor decisions that cause waits and idle time |
| Learned right of way | Refines who goes first in prioritised planning |
| Residual grasp correction | Fixes vision-induced edge cases (pick success → 99.5%) |
| Adaptive belt speed | Fewer photo-eye stops, higher sustainable feed |

| Metric (two robots) | B | **B + RL** | C | **C + RL** |
|---|---|---|---|---|
| Seconds per can | 4.0–5.0 | **3.6–4.4** | 3.2–4.0 | **3.0–3.6** |
| Gain vs baseline | 35–45% | **45–50%** | 50–55% | **55–58%** |

**Suggested order:** A ✅ → B → B + RL (scheduling) → C only if the last 10–15% is needed.

## Industrial deployment view

In a real cell the logic splits naturally: a **PLC** handles cell sequencing, the conveyor, the photo-eye, zone interlocks and tray management; each **robot controller** handles motion, line tracking and vision offsets; a **safety PLC plus the robots' safety functions** provide certified zone and speed limits; and a **vision controller** publishes encoder-stamped can poses.

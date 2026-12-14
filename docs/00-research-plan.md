# 00 · Research plan

[← Back to README](../README.md)

**Comparative analysis and ablation of perception, motion, coordination and safety techniques on a fixed, simulated vision-guided conveyor-packing problem**

| | |
|---|---|
| **Version** | 1.0 (draft for pre-registration) |
| **Status** | Plan defined · baseline (v0.2) complete · studies not yet run |
| **Author** | Diego · Mechatronic and Industrial Engineer (MSc Mechatronics) |
| **Testbed** | Robotic can-packing cell, MuJoCo simulation ([overview](../README.md)) |

---

## 1. Purpose

To determine, on a **fixed** simulated vision-guided conveyor-packing problem, how the choice of **perception, grasping, motion, multi-robot coordination and human-safety techniques** affects throughput, reliability, safety margin and computational cost.

Each technique is varied **in isolation** against a reproducible baseline, quantifying:

1. its **impact** (what happens when it is removed or replaced),
2. its **computational cost** and how that cost scales,
3. its **stability and convergence** conditions,
4. its **robustness** to sensing error, model mismatch and disturbances, and
5. the **trade-offs** it creates between competing objectives (Pareto frontiers).

The cell demo serves as the **testbed**, and the current controller (v0.2) serves as the **control group**.

## 2. Why a theoretical problem can support valid conclusions

Holding the problem constant (the same plant model, the same can streams, the same metrics) and varying only the technique makes every observed difference attributable to the technique. Conclusions come from three complementary sources:

| Evidence type | Used for | Example |
|---|---|---|
| **Analysis** (proof or derivation on idealised sub-problems) | Complexity, deadlock-freedom, convergence conditions | Zone interlocks with a fixed acquisition order cannot deadlock |
| **Simulation benchmark** (many randomised, paired runs) | Impact, robustness, trade-offs | Success rate vs depth-noise level for each tracker |
| **Counterexample** (a single reproducible run) | Showing that a guarantee does *not* hold | A speed-and-separation-only scheme that stalls both arms |

**Scope of validity.** Conclusions are **relative and conditional**: *"under this plant model and these disturbance classes, technique X outperforms Y by Z"*. Absolute real-world performance (actual cycle time on hardware, real sensor noise) requires sim-to-real validation and is **out of scope**.

## 3. The fixed problem (benchmark definition)

| Element | Definition (held constant across all studies) |
|---|---|
| **Plant** | Two cell configurations: **C1** single robot + 3×4 tray; **C2** two facing robots + shared 4×6 tray ([equipment](02-equipment-and-layout.md)) |
| **Robot model** | 6-axis CRX-10iA-class arm, position-servoed, gravity-compensated; L-shaped vacuum tool |
| **Conveyor** | 0.50 m wide, 120 mm/s, photo-eye stop at the end |
| **Product** | Ø 68 × 80 mm, 380 g can; pose mix 40% lying (any yaw) / 15% upside-down / 45% upright |
| **Can stream** | Per can: position across the belt, yaw, pose class and spacing, drawn from a seeded generator |
| **Episode** | Starts with the belt pre-loaded; ends when the tray is full, or at a timeout (C1: 150 s, C2: 240 s) |
| **Sensors** | Overhead depth camera (15 Hz), belt encoder (0.1 mm/count), photo-eye, vacuum switch |
| **Nominal disturbances** | Depth noise σ = 1.5 mm, calibration error 1.8 mm / 0.3°, latency 40 ms |

### Seed sets

| Set | Seeds | Use |
|---|---|---|
| **Development** | C1: 0–9, C2: 0–7 | Used while building v0.1–v0.2. **Excluded from confirmatory results** (the controller was tuned on them) |
| **Evaluation** | 1000–1099 | **Held out.** Never inspected during development; all confirmatory results use these |
| **Stress** | 2000–2049 | Edge-case-weighted streams (more lying cans, near belt edges, tight spacing) for robustness studies |

## 4. Baseline (control condition)

The **v0.2 vision-guided controller**: classic depth pipeline + running-mean/EMA tracker, touch-and-seal grasping, damped least-squares IK with min-jerk profiles, zone interlocks with own-side routing and speed-and-separation monitoring (C2), and cobot speed limits (C2).

Baseline performance on the development seeds is reported in [Results](06-results.md). It will be **re-measured on the evaluation seeds** before any comparison.

## 5. Research questions and hypotheses

Hypotheses are stated **before** the runs and are falsifiable. Thresholds are initial predictions, not claims.

### RQ1 · Perception and state estimation
*How do estimation techniques trade accuracy against latency and robustness?*

| ID | Hypothesis |
|---|---|
| H1.1 | A constant-velocity Kalman tracker reduces grip-time position error by ≥ 20% vs the EMA tracker at nominal noise, and the gap widens with latency. |
| H1.2 | Under heavy-tailed noise (Student-t, ν = 2) or 5% outlier frames, a robust estimator (median / Huber) outperforms the Kalman tracker on worst-case error. |
| H1.3 | Removing the robot-occlusion mask produces ghost tracks at a rate proportional to the time robots spend inside the camera field of view. |

### RQ2 · Grasp strategy under perception error
*How much perception error can each grasp strategy absorb?*

| ID | Hypothesis |
|---|---|
| H2.1 | Open-loop grasping fails (success < 95%) once the along-axis error σ exceeds roughly the seal band (≈ 3 mm). |
| H2.2 | Touch-and-seal raises the tolerable along-axis error to roughly the search depth (12 mm). The breaking point scales linearly with search depth (analytical prediction, checked by simulation). |
| H2.3 | Fusing vision (lateral) with touch (depth) reduces placement error vs vision-only, with an effect size ≥ medium. |

### RQ3 · Motion generation
*Which motion generation gives the best cycle time for a given smoothness or effort, at what compute cost?*

| ID | Hypothesis |
|---|---|
| H3.1 | Time-optimal path parameterisation (e.g. TOPP-RA) reduces cycle time by 10–20% vs min-jerk, at the cost of higher peak jerk and effort. |
| H3.2 | Straight-line joint chains reduce swept volume across the centreline vs single joint moves, at a compute cost linear in path length. |
| H3.3 | Damped least-squares IK error stays bounded near singularities for damping λ above a derivable threshold; below it, joint-rate peaks grow without bound. |

### RQ4 · Multi-robot coordination
*How do coordination schemes scale, and under which conditions do they fail?*

| ID | Hypothesis |
|---|---|
| H4.1 | Timing-only coordination (Scenario B) reduces seconds per can by ≥ 30% vs zone interlocks, with zero contacts. |
| H4.2 | Zone interlocks with a fixed acquisition order are deadlock-free (proof). Prioritised timing coordination is deadlock-free under a total priority order (proof). Speed-and-separation monitoring alone is not deadlock-free (counterexample). |
| H4.3 | Per-tick compute is O(1) for interlocks, O(H·L²) for timing checks (horizon H, links L), and grows super-linearly with robot count for configuration-time planning. |
| H4.4 | Learned (RL) pick/slot scheduling reduces robot idle time vs the "most downstream first" heuristic under the same coordination scheme. |

### RQ5 · Human safety
*What throughput does each safety scheme cost for a given guaranteed separation?*

| ID | Hypothesis |
|---|---|
| H5.1 | Two-zone reduced speed loses less throughput than a hard stop for the same separation guarantee. |
| H5.2 | ISO 10218-2 speed-and-separation monitoring sits on the Pareto frontier of throughput vs minimum separation; the hard stop and two-zone schemes are dominated. |
| H5.3 | Adding power and force limiting allows a smaller protective separation distance at equal risk, shifting the frontier. |

## 6. Experimental design

### 6.1 Independent variables (techniques and levels)

| Factor | Levels | Study |
|---|---|---|
| Tracker | Ground truth (upper bound) · running mean/EMA (baseline) · Kalman CV · robust median/Huber · particle filter | 1 |
| Perception components (ablation) | Full · − occlusion mask · − ridge-midpoint centre · − ghost rejection | 1 |
| Grasp | Open-loop · touch-and-seal (baseline) · touch-and-seal + vision/touch fusion · search depth 3/6/12/18 mm | 1 |
| Velocity profile | Min-jerk (baseline) · trapezoidal · time-optimal | 3 |
| Path form | Joint move · straight-line chain (baseline) · Cartesian IK | 3 |
| Coordination | Zone interlocks (baseline) · timing-only (B) · configuration-time planning (C) · speed-and-separation only (negative control) | 3 |
| Scheduling | Most-downstream (baseline) · nearest-first · auction · RL policy | 4 |
| Safety scheme | Hard stop · two-zone reduced speed · ISO speed-and-separation · + power and force limiting | 2 |

### 6.2 Disturbance sweeps (robustness)

| Disturbance | Levels |
|---|---|
| Depth noise σ (Gaussian) | 0, 1.5, 3, 5, 8 mm |
| Heavy-tailed noise | Student-t ν = 2 · 5% / 10% outlier frames |
| Latency | 0, 40, 80, 150, 250 ms |
| Calibration bias | 0, 2, 5, 10 mm · 0, 0.3, 1, 2° |
| Belt slip (model mismatch) | 0, 1, 3, 5% speed error vs encoder |
| Occlusion | 0, 10, 25% of frames dropped |

### 6.3 Design rules

- **One factor at a time** against the baseline for impact and ablation. **Small factorial** designs (2–3 factors) only where an interaction is hypothesised (e.g. tracker × latency).
- **Paired design / common random numbers:** every configuration runs on the **same seeds**, so per-seed differences isolate the technique.
- **Sample size:** N = 100 evaluation seeds per configuration. For a paired Wilcoxon test, ≈ 90 pairs detect a small-to-medium effect (d ≈ 0.3) at α = 0.05 with 80% power.
- **Breaking point:** the lowest disturbance level at which pack success falls below **95%** of streams, interpolated between levels.

### 6.4 Compute budget (estimate)

On a 2-core machine, a headless episode takes about **20 s (C1)** and **100 s (C2)**. Study 1 (≈ 90 configurations × 100 seeds on C1) needs ≈ 50 core-hours. Study 3 (C2) is the most expensive, at ≈ 30 configurations × 100 seeds ≈ 85 core-hours. A modest cloud machine (16–32 cores) brings each study to an overnight run.

## 7. Dependent variables (metrics)

| Metric | Definition |
|---|---|
| **Pack success** | Stream passes if every can ends upright (axis within ≈ 11.5° of vertical, i.e. |cos θ| > 0.98) inside the tray footprint at floor height |
| **Throughput** | Seconds per can = episode time to a full tray ÷ tray capacity |
| **Robot idle fraction** | Share of time a robot is waiting with no claimable can |
| **Grip error** | ‖estimated − true can centre‖ relative to the tool, at the instant the vacuum trips (mm) |
| **Suction misses** | Seal attempts that time out |
| **Ghost rate** | Tracks claimed with no can present, per 100 cans |
| **Robot contacts** | Count of physical contacts between any geometries of different robots (must be 0) |
| **Minimum separation** | Smallest capsule distance robot–robot (and robot–human in Study 2) per episode |
| **Safety violations** | Ticks where a robot exceeds the active speed limit, or separation falls below the required distance S |
| **Compute cost** | Wall time per control tick and per plan (median, p99), and peak memory |
| **Motion quality** | Peak and RMS jerk, joint-path length, a mechanical-effort proxy (Σ\|τ·q̇\|·Δt) |
| **Deadlock** | Both robots below 5% speed for > 5 s with work remaining |

## 8. Analytical work

| Topic | Planned result | Assumptions |
|---|---|---|
| Complexity | Big-O per tick and per plan for every coordination and tracking technique, checked against measured scaling with 1, 2 and 4 robots | Fixed capsule model, bounded horizon |
| Deadlock-freedom | Proofs for interlocks (ordered resources) and prioritised timing coordination; a constructed counterexample for speed-and-separation only | Finite tasks, total priority order, bounded stopping distance |
| IK convergence | Error bound for damped least squares as a function of damping and the smallest singular value | Locally smooth kinematics |
| Tracker stability | Observability and steady-state error of the constant-velocity Kalman model under encoder-driven motion; error bound under latency | Linear motion, known belt speed |
| Grasp tolerance | Closed-form breaking point for touch-and-seal vs search depth and seal band | Rigid can, axis-aligned approach |
| Safety distance | ISO 13855 / ISO 10218-2 separation as a function of speed, stopping time and detection latency | Manufacturer-style stopping data |

## 9. Statistical analysis plan

- **Report:** median and 95% bootstrap confidence interval per metric and configuration; success rates with Wilson intervals.
- **Comparisons:** paired Wilcoxon signed-rank vs the baseline on the same seeds; McNemar's test for paired pass/fail outcomes.
- **Effect sizes:** rank-biserial correlation (paired), with the median difference in physical units.
- **Multiplicity:** Holm–Bonferroni correction within each study.
- **Pareto analysis:** non-dominated configurations across (throughput, minimum separation), (cycle time, jerk) and (accuracy, latency), plotted with the baseline marked.
- **Robustness curves:** success rate and grip error vs disturbance level, per technique, with confidence bands and the breaking point marked.

## 10. Pilot evidence (development observations, not confirmatory)

Observed while building v0.1–v0.2 on the development seeds. These motivate the hypotheses but are **single-stream or small-sample observations**.

| Component | Observation |
|---|---|
| Ridge-midpoint centre (lying cans) | Static test, 18 cans: max centre error 9.3 mm → 3.6 mm |
| Seal-instant snapshot | Grip-error bias along the belt ≈ 4 mm → ≈ 1 mm; one tilted placement eliminated |
| Touch-and-seal | One stalled stream (lid out of reach by 4.8 mm) recovered |
| Robot-occlusion mask | One ghost-track stall in 8 two-robot streams → 0 |
| Cobot speed limits | Arm contact during a ≈ 4 rad/s swing → none |
| Zone interlocks | Contacts and deadlocks in early variants → 8/8 streams with 0 contacts |
| Throughput | Two robots 6.6–7.6 s/can vs one robot (equal speed limits) 5.5–6.5 s/can, motivating RQ4 |

## 11. Study packages and milestones

```mermaid
flowchart LR
    P["Plan freeze<br/>tag research-plan-v1"] --> B0["Baseline on<br/>evaluation seeds"]
    B0 --> S1["Study 1<br/>Perception + grasp<br/>RQ1, RQ2"]
    B0 --> S2["Study 2<br/>Human safety<br/>RQ5"]
    S1 --> S3["Study 3<br/>Motion + coordination<br/>RQ3, RQ4"]
    S2 --> S3
    S3 --> S4["Study 4<br/>RL scheduling<br/>H4.4"]
    S4 --> W["Write-up<br/>benchmark + results"]
```

| Package | Cell | Builds on | Output |
|---|---|---|---|
| **B0 · Baseline re-measure** | C1, C2 | v0.2 | Baseline table on seeds 1000–1099 |
| **Study 1 · Perception and grasp** | C1 (spot-checks on C2) | v0.2 | Robustness curves, ablation table, breaking points |
| **Study 2 · Human safety** | C2 + enclosure, mat, scanner, operator model | v0.3 | Throughput vs separation Pareto, validation S1–S7 |
| **Study 3 · Motion and coordination** | C2 (+ 4-robot scaling variant) | v0.4 | Speed and scaling comparison, deadlock results, compute curves |
| **Study 4 · Learned scheduling** | C2 | Study 3 winner | RL vs heuristic, sample efficiency |

## 12. Threats to validity

| Type | Threat | Mitigation |
|---|---|---|
| Internal | Controller tuned on development seeds | Confirmatory results on held-out seeds only |
| Internal | Unequal tuning effort across techniques | Equal tuning budget per technique, documented; defaults from the literature where possible |
| Construct | Metrics don't capture what matters industrially | Metrics chosen with industrial equivalents (cycle time, OEE-style availability, ISO separation) |
| External | Simulation fidelity (vacuum lock, generic robot, rendered depth) | Conclusions stated as relative; disturbance sweeps bracket plausible real conditions; sim-to-real listed as future work |
| Conclusion | Multiple comparisons, small effects | Holm–Bonferroni, effect sizes, N = 100 paired seeds |
| Implementation | Bugs that favour one technique | Shared harness, a unit test per technique, a counterexample review for any surprising result |

## 13. Reproducibility and openness

| Published in this repo | Kept private |
|---|---|
| Benchmark definition (Section 3), seed lists, metric definitions | Controller and technique implementations |
| This plan, frozen before the runs (git tag `research-plan-v1`) | Scene generator and simulation harness |
| Per-run results data (CSV) and analysis notebooks' outputs | Tuning logs |
| Figures, videos, written results | |

Any deviation from this plan after the freeze is logged in the changelog with a reason.

## 14. Expected contributions and publication

1. **A benchmark problem:** vision-guided, random-pose (including lying cans), multi-robot conveyor packing with human safety, with fixed seeds and metrics.
2. **A systematic ablation and comparison** of perception, grasp, motion, coordination and safety techniques on that benchmark, combining analysis and paired simulation evidence.
3. **Practitioner guidance:** which technique to choose under which constraints (compute budget, noise level, required separation).

Candidate venues: an arXiv preprint first, then IEEE CASE / ETFA (conference) or an IEEE Robotics and Automation Letters-style journal paper.

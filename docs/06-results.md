# 06 · Results

[← Back to README](../README.md)

All results come from simulation over **randomised can streams**. A stream (seed) fixes each can's position across the belt, yaw, pose class and spacing. **Baseline (v0.1)** uses simulator ground truth for can poses; **vision-guided (v0.2)** uses only the camera and belt encoder.

## Summary

| | Single robot · 12-can tray | Two robots · 24-can tray |
|---|---|---|
| Streams fully packed (v0.1 → v0.2) | 10/10 → **10/10** | 8/8 → **8/8** |
| Suction misses (v0.2) | **0** | **0** |
| Robot-to-robot contacts | – | **0** in every run, both versions |
| Closest arm approach (v0.2) | – | 40–153 mm |
| Vision error at grip, mean per stream | 1.8–3.0 mm | 1.9–2.8 mm |
| Time per tray, v0.1 | 61.5–67.0 s (5.1–5.6 s/can) | 158.6–179.0 s (6.6–7.5 s/can) |
| Time per tray, v0.2 | 64.0–68.2 s (5.3–5.7 s/can) | 165.8–182.2 s (6.9–7.6 s/can) |

**Cost of switching to vision:** 0.6–4.2 s per tray in the single cell and 3.2–11.7 s in the two-robot cell (per-stream differences). The likely contributors are the short start-up delay while the first cans cross the camera window, the touch-and-seal search, and the higher retract that clears the belt; these have not been measured separately.

<img src="../media/charts/time_per_tray.png" alt="Time per tray, baseline vs vision"/>

## Single robot · per stream

| Stream | v0.1 time (s) | v0.2 packed | v0.2 misses | v0.2 time (s) | Grip error mean / worst (mm) |
|---|---|---|---|---|---|
| 0 | 62.9 | 12/12 | 0 | 66.4 | 2.5 / 5.4 |
| 1 | 61.5 | 12/12 | 0 | 64.0 | 2.2 / 4.6 |
| 2 | 61.9 | 12/12 | 0 | 64.5 | 2.0 / 5.0 |
| 3 | 62.1 | 12/12 | 0 | 64.9 | 1.8 / 5.1 |
| 4 | 61.6 | 12/12 | 0 | 64.2 | 1.9 / 3.0 |
| 5 | 64.0 | 12/12 | 0 | 68.2 | 2.2 / 4.5 |
| 6 | 61.8 | 12/12 | 0 | 64.5 | 2.6 / 4.6 |
| 7 | 62.2 | 12/12 | 0 | 64.9 | 2.0 / 3.6 |
| 8 | 67.0 | 12/12 | 0 | 67.6 | 3.0 / 5.9 |
| 9 | 61.6 | 12/12 | 0 | 64.0 | 1.8 / 3.3 |

## Two robots · per stream

| Stream | v0.1 time (s) | v0.1 closest approach (mm) | v0.2 packed | R1 / R2 | Contacts | v0.2 closest approach (mm) | v0.2 time (s) | Grip error mean / worst (mm) |
|---|---|---|---|---|---|---|---|---|
| 0 | 166.0 | 171 | 24/24 | 9 / 15 | 0 | 140 | 172.1 | 2.8 / 9.0 |
| 1 | 175.4 | 126 | 24/24 | 11 / 13 | 0 | 86 | 179.8 | 2.3 / 8.0 |
| 2 | 174.6 | 88 | 24/24 | 10 / 14 | 0 | 90 | 180.4 | 2.6 / 7.2 |
| 3 | 169.5 | 44 | 24/24 | 10 / 14 | 0 | 114 | 181.2 | 2.1 / 5.3 |
| 4 | 179.0 | 101 | 24/24 | 8 / 16 | 0 | 82 | 182.2 | 1.9 / 4.6 |
| 5 | 169.6 | 66 | 24/24 | 11 / 13 | 0 | 63 | 174.4 | 2.0 / 5.6 |
| 6 | 158.6 | 71 | 24/24 | 9 / 15 | 0 | 153 | 165.8 | 2.1 / 5.3 |
| 7 | 168.1 | 36 | 24/24 | 10 / 14 | 0 | 40 | 176.2 | 2.2 / 6.0 |

The R1/R2 split follows the side of the belt each can arrives on; logging confirmed that cans do not drift sideways.

<img src="../media/charts/arm_separation.png" alt="Closest arm approach per run"/>

<img src="../media/charts/grip_accuracy.png" alt="Vision error at grip"/>

## Throughput: an honest note

Under **equal cobot speed limits**, the single robot needs about 5.5–6.5 s per can (measured in v0.1 with the same limits applied) and the pair needs 6.6–7.6 s per can. **Two robots are safe and reliable, but not yet faster per can than one.** Three things cause this:

1. **The belt-zone interlock serialises picking.** The lock covers the lift, the stand-up of lying cans and the move off the belt.
2. **A rigid half-split causes idle time.** A run of cans on one half leaves the other robot idle.
3. **Own-side routing adds distance.** Every transfer goes via the staging point.

These were deliberate safety-first choices for the baseline. They are exactly what [Scenario B](08-roadmap.md) targets.

## Test methodology

- Headless runs of the full cell; a stream counts as passed when every can ends upright inside the tray footprint at floor height.
- The robot-to-robot contact count covers every robot geometry, including held cans.
- Vision error is the distance between the estimated and true can centre, relative to the tool, at the instant the vacuum trips.
- Note: the single-robot cell runs without cobot speed limits; the two-robot cell runs with them.

📄 Full v0.1 analysis: [Baseline technical report](../reports/baseline-report-v0.1.pdf)

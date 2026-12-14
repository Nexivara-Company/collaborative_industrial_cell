# Changelog

## Docs · Research plan v1.0 (draft for pre-registration)
- Added docs/00-research-plan.md: purpose, benchmark definition, seed sets (development / held-out evaluation / stress), research questions RQ1–RQ5 with falsifiable hypotheses, experiment matrix, metric definitions, analytical work, statistics plan, threats to validity, openness policy
- The plan will be frozen with the git tag `research-plan-v1` before confirmatory runs

## v0.2 · Vision-guided line tracking (Scenario A)
- Overhead depth camera on a gantry over the infeed, with noise, calibration error and latency
- Belt encoder (0.1 mm/count); detections stamped with encoder counts
- Classic pose estimation: standing vs lying classification, top-disc centre, ridge axis and midpoint
- Belt-frame tracker with class voting; robots pick only from tracks (no simulator ground truth)
- Touch-and-seal suction; placement fuses the vision lateral offset with the touch depth
- Robot-occlusion masking, ghost-track rejection, retry limits
- Fixes for timing issues that vision exposed: re-sync over the hover point before descending, higher retract after placing
- Validation: single robot 10/10 streams (12/12); two robots 8/8 streams (24/24), 0 contacts, 0 misses

## v0.1.1 · Two-robot collaborative cell
- Second identical robot facing the first across the belt; shared 4×6 tray
- Work division by belt half and tray half; belt-zone and tray-zone interlocks; own-side routing
- Speed and separation monitoring on a capsule model; cobot speed limits; deadlock back-off
- Full-geometry robot-to-robot contact audit
- Validation: 8/8 streams 24/24 upright, 0 contacts

## v0.1 · Single-robot baseline
- CRX-10iA-class arm, L-shaped vacuum tool, 50 cm moving belt, photo-eye, 3×4 tray
- Line tracking on simulator ground truth; lid pick and 90° stand-up for lying cans
- Validation: 10/10 streams 12/12 upright
- Baseline technical report (reports/baseline-report-v0.1.pdf)

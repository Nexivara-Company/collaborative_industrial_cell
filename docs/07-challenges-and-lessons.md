# 07 · Challenges and lessons

[← Back to README](../README.md)

Every row below is a failure observed in testing, traced to its root cause and fixed, then re-validated on fresh random streams. Most failures came from **geometry, timing and coordination**, not from control gains.

## Single-robot cell (v0.1)

| Symptom | Root cause | Fix |
|---|---|---|
| Cans did not move on the belt | The moving belt body was colliding with its own frame and rollers | Contact exclusion between belt and frame |
| Lying can carried horizontally instead of being stood up | A Cartesian rotation drove the wrist into its ±190° limit | Joint moves with multi-seed inverse kinematics that prefers an unwound wrist |
| Robot took folded, unnatural postures | Inverse kinematics converged to elbow-down branches | Realistic joint ranges and a posture-similarity preference |
| Far-side lids were unreachable | Joint limit stopped the arm from straightening | Corrected the working envelope |
| Lying cans pushed off the belt edge | The approach target chased the can as the cup pushed it | Final approach frozen in the belt frame |
| Can snagged during transfer | The joint-space swing sagged into the photo-eye post | Higher lift and a via point above the tray |
| Lying cans drifted and piled up | Cylinders had no rolling resistance | Rolling and torsional friction |

## Two-robot cell (v0.1)

| Symptom | Root cause | Fix |
|---|---|---|
| Arms crossed over the belt | Both robots could pick anywhere | Belt halves, pick spacing, then a belt-zone interlock |
| Near-contacts at the tray | Adjacent placements leave ~22 mm between cups | Exclusive tray zone with request/grant |
| The arm meant to give way stood still while the other drove into it | Only the lower-priority arm was ever slowed | Directional monitoring: slow whichever arm is closing the gap |
| Stop-go creeping and stale holds | Approach detection used realised motion, which is zero when stopped | Intent predicted from nominal motion at several horizons |
| Collision during a very fast swing | Unrealistic joint speeds | Cobot speed limits on every move |
| Releases 30–50 cm off target | Paths near a joint limit; a flipped elbow after a stand-up | Stand-up done in place; path validation with fallback |
| Deadlocks with both arms stopped | An idle robot parked over the belt; priority given while still moving | Off-belt waiting, make-way behaviour, right of way only when stationary |
| Help across the centreline caused conflicts | Crossing the centreline undid the safe split | Removed; a can is handed over only after two failed attempts |

## Vision-guided cell (v0.2)

| Symptom | Root cause | Fix |
|---|---|---|
| Lying-can centre biased by up to 9 mm | Perspective exposes one end-lid, skewing the blob centroid | Centre from the midpoint of the top ridge |
| Cup stopped short of a lying can's lid | Residual vision error along the can axis | Touch-and-seal: advance until the vacuum switch confirms |
| Cans placed off-centre, tilting on the tray wall | Can-in-tool pose sampled after the robot had lagged the belt | Capture tool pose and encoder at the instant of seal |
| Robot pushed a can it was approaching | Approach arrived late and cut diagonally down across the can | Re-sync over the live hover point before descending |
| Ghost tracks sent robots to empty belt | The robot's own tool was detected as a can | Mask detections near the robots' known tool positions |
| Robot chased a can that was no longer there | Stale track after a can was disturbed | Drop tracks predicted past the photo-eye; retry limit |
| Can knocked off the belt | Return swing from the tray dragged the cup at belt height | Retract high enough to clear standing cans |

## Lessons

- **Validate on many random streams.** Several bugs appeared in only one stream in ten.
- **Instrument before guessing.** Per-event traces (closest capsule pair, who was slowed and why, inverse-kinematics error per waypoint, can position history) found root causes quickly.
- **Vision exposes latent motion bugs.** Ground truth hid timing issues that real perception error revealed.
- **Safety by structure first, monitoring second.** Interlocks and own-side routing remove most conflicts; speed and separation monitoring catches the rest.

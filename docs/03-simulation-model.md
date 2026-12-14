# 03 · Simulation model

[← Back to README](../README.md)

Both cells are generated procedurally as MuJoCo scenes and simulated at a **2 ms physics step** (implicit integration, elliptic friction cone, multi-point convex collision). The motion controllers run at **100 Hz**; the vision system runs at **15 Hz**.

## Robot

No vendor MuJoCo model exists for this robot class, so each arm is built from primitive shapes with matching link proportions. Joints are driven by stiff, critically damped position servos with gravity compensation. Joint ranges are restricted to a realistic working envelope, which also rules out folded elbow-down solutions.

## Conveyor

MuJoCo has no native moving surface. The belt is modelled as a body whose **surface velocity** is imposed every step while its position is held fixed, so contact friction drags cans exactly like a real belt. The belt is excluded from contact with its own frame and rollers.

## Vacuum gripper

Suction is modelled as a constraint between the tool flange and the can. It is **enabled only when the bellows lip is within a few millimetres of the can surface** (an analogue of a vacuum switch), with the relative pose captured at that instant. Release disables it. It is a holding lock, not a pressure model: leaks and seal loss under acceleration are not simulated.

## Cans and contacts

Cans are cylinders with **torsional and rolling friction**. Without rolling resistance, cans lying on their side rolled backwards on the belt and caught up with the next can.

## Collision filtering and the safety audit

Robot links do not collide with the environment; only the suction cup and held cans do. In the two-robot cell, **every robot geometry** (links, wrist, tool and cup) is given collision bits that make it collide **only with the other robot**. Any real robot-to-robot contact, including through a held can, is therefore detected and counted. This contact count is the pass/fail safety metric.

## Sensors

| Sensor | Model |
|---|---|
| Photo-eye | Presence check at a fixed point near the end of the belt |
| Belt encoder | Quantised belt travel, 0.1 mm per count |
| Depth camera | Rendered depth image with Gaussian noise, a small extrinsic calibration error unknown to the system, and processing latency |

## Randomised test streams

Each test stream (seed) draws, per can: position across the belt, yaw, pose class (lying / upside-down / upright) and spacing along the belt. A change only counts as a fix if it holds across several unseen streams.

# 09 · Limitations

[← Back to README](../README.md)

This is a simulation study. Results show the method works and give relative performance; they are not a guarantee for a physical cell.

| Area | Limitation |
|---|---|
| **Robot model** | Link proportions match the CRX-10iA class, but masses, inertias, joint limits and the controller are generic. It is not the vendor's kinematic model or motion planner. |
| **Vacuum** | Suction is a holding lock enabled at a seal distance, with no pressure, leak or seal-loss dynamics. |
| **Vision** | Rendered depth with a simple noise, calibration and latency model. No lighting variation, reflections, label texture effects or motion blur, and a single camera over the infeed. |
| **Collisions** | Robot links don't collide with the environment, only with the other robot (for the safety audit) and through the cup and held can. |
| **Safety** | Speed and separation monitoring is a design model, not a certified safety function. A real cell would rely on safety-rated robot functions and a safety PLC. |
| **Coordination** | Zone interlocks guarantee separation but serialise access to shared areas, which caps throughput (see [Results](06-results.md)). |
| **Speed limits** | The two-robot cell runs at collaborative speed limits; the single-robot cell does not. |
| **Machine learning** | None yet. All behaviour is scripted and model-based; reinforcement learning is on the roadmap. |

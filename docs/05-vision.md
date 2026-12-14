# 05 · Vision and line tracking (v0.2)

[← Back to README](../README.md)

<p align="center"><img src="../media/gifs/vision_window.gif" width="520" alt="Camera window: tracked cans with class, axis and encoder count"/></p>

*Live camera window from the simulation. Green: tracked can; blue: being picked; amber: still confirming; white: raw detection. Lying cans show their estimated axis and yaw.*

In v0.1 the robots read can poses directly from the simulator. In v0.2 they **only** see what a real cell would: an overhead depth camera and a belt encoder. Simulator truth is used solely for physics, the photo-eye and scoring.

## Sensor model

| Parameter | Value |
|---|---|
| Image | 360×240 depth, 15 Hz |
| Field of view | ~0.9 m along the belt × ~0.6 m across, over the infeed |
| Depth noise | 1.5 mm (1σ) |
| Extrinsic calibration error | 1.8 mm offset + 0.3° yaw, unknown to the system |
| Processing latency | 40 ms |
| Encoder | 0.1 mm per count |

## Pipeline

```mermaid
flowchart LR
    D["Depth image"] --> H["Height map<br/>above the belt"]
    H --> S["Segment can-height pixels<br/>mask out the robots"]
    S --> B["Connected blobs"]
    B --> C{"Top height?"}
    C -- "about 80 mm" --> ST["Standing<br/>centre of top disc"]
    C -- "about 68 mm" --> LY["Lying<br/>axis = principal direction of the ridge<br/>centre = ridge midpoint"]
    ST --> T["Encoder-stamped detection"]
    LY --> T
    T --> TR["Tracker in belt frame<br/>associate, average, vote on class"]
    TR --> P["Predicted pose at any time<br/>= belt-frame pose + encoder travel"]
```

Classic, explainable and with no training data needed: a solid baseline for a learned detector to beat later.

## Robustness features

| Issue found in testing | Mitigation |
|---|---|
| Perspective exposes one end-lid of a lying can, biasing the blob centre | Centre taken from the top-ridge midpoint, not the blob centroid |
| The robot's own tool dips into view and is detected as a "ghost" can | Detections near the robots' tools are masked out using their known kinematics |
| A track whose can was disturbed after leaving the camera | Tracks predicted past the photo-eye are dropped: a real can there would have stopped the belt |
| Residual error along a lying can's axis stopped the cup short of the lid | Touch-and-seal: the cup advances until the vacuum switch confirms |
| Robot tracking lag corrupted the can-in-tool estimate | Tool pose and encoder are captured at the instant the vacuum trips |

## Accuracy

| | Single robot (10 streams) | Two robots (8 streams) |
|---|---|---|
| Mean error at grip, per stream | 1.8–3.0 mm | 1.9–2.8 mm |
| Worst single pick | 5.9 mm | 9.0 mm |
| Class errors (standing vs lying) | 0 | 0 |
| Lying-can axis error (static test) | median 0.5°, max 1.6° | – |

<img src="../media/charts/grip_accuracy.png" alt="Grip accuracy per stream"/>

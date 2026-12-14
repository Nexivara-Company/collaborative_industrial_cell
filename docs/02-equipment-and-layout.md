# 02 · Equipment and cell layout

[← Back to README](../README.md)

<img src="../media/diagrams/cell_layouts.png" alt="Top view of both cells to scale"/>

*Top view of both cells to scale. Dashed circles show the 1.25 m nominal reach. In the two-robot cell each robot owns its half of the belt and the matching half of the tray (blue = R1, orange = R2).*

## Equipment specification

| Item | Simulated equipment | Key values |
|---|---|---|
| **Robot arm** | 6-axis collaborative arm, CRX-10iA-class proportions, white food-grade finish (generic model, no vendor branding) | J2 axis at 245 mm, 540 mm upper arm, 540 mm forearm, offset wrist, ~1.25 m reach; position-controlled joints with gravity compensation |
| **Speed limits** *(two-robot cell)* | Collaborative speeds | Joints 1.6–2.8 rad/s; tool ≤ 1.0 m/s on linear moves |
| **End-of-arm tool** | Hygienic L-shaped stainless vacuum tool, blue (food-industry) silicone bellows cup | Cup Ø 48 mm; the L-shape keeps the wrist high when approaching a lying can's lid horizontally |
| **Conveyor** | Flat belt, stainless frame, end rollers | 500 mm wide, surface at 800 mm, 120 mm/s |
| **Photo-eye** | End-of-line presence sensor | Stops the belt if a can arrives unpicked |
| **Overhead camera** *(v0.2)* | Depth camera on a cantilever gantry over the infeed | 360×240 depth at 15 Hz, ~0.9 × 0.6 m field of view, ~2.5 mm/px at the belt |
| **Belt encoder** *(v0.2)* | Incremental encoder on the belt drive | 0.1 mm per count |
| **Product** | Jam can with label band and tinplate ends | Ø 68 mm × 80 mm, 380 g |
| **Tray** | Corrugated cardboard tray on a stainless table | Single cell 3×4 (12 cans); two-robot cell 4×6 (24 cans); 74 mm pitch, 50 mm walls |

## Layout notes

- **Single-robot cell.** The robot sits on a pedestal beside the belt, and the tray table sits next to the end of the line. The camera gantry is upstream of the robot's pick window.
- **Two-robot cell.** A second, identical robot is mounted directly opposite the first. The tray moves onto the belt centreline so both robots reach every slot. Each robot has its own **staging point** beside the tray, outside a shared **tray interlock zone**.

<p align="center">
<img src="../media/stills/single_cell.png" width="49%" alt="Single-robot cell"/>
<img src="../media/stills/dual_cell.png" width="49%" alt="Two-robot cell"/>
</p>

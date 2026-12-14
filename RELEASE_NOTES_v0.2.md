# v0.2 · Vision-guided line tracking

Both cells now pick using an overhead depth camera and a belt encoder instead of simulator ground truth.

**Highlights**
- Single robot: 10/10 random streams fully packed (12/12 upright), 0 suction misses
- Two robots: 8/8 random streams fully packed (24/24 upright), 0 robot-to-robot contacts, 0 misses
- Vision error at grip: 1.8–3.0 mm mean per stream

**Attached videos**
- `single_cell_vision.mp4`: single-robot cell, real time, with the camera pose-estimation window
- `dual_cell_vision_2x.mp4`: two-robot cell at 2× speed, with the camera window and the tray top view

See the [results](docs/06-results.md) and [vision](docs/05-vision.md) pages for details.

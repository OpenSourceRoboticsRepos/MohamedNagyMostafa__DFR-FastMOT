# CLAUDE.md

## What this is
DFR-FastMOT (Nagy, Khonji, Dias, Javed, ICRA 2023): a lightweight, non-learning
multi-object tracker that fuses camera (2D boxes) and LiDAR (3D boxes) detections.
Association is algebraic (IoU of Kalman-predicted 2D boxes + distance of
Kalman-predicted 3D boxes, greedy max-matching on the averaged score matrix),
objects are kept in memory for up to 30 frames without observation, and a
constant-acceleration Kalman filter predicts 2D and 3D box corners. Pure C++11.

## Layout
- `src/main.cpp` - full pipeline: streams KITTI images/velodyne (`streamer_module`),
  optional YOLOv3 (`object_detection_module`, OpenCV DNN) and projection
  (`calibration_module`), but by default loads pretrained detections via
  `Helper::addPretrainedDetection2D/3D` (`src/util.cpp`), then
  `association_module`, `memory_module`, `tracking_module` (KF), visualisation
  (`visualizer_module`, OpenCV + PCL viewer, blocks on `cv::waitKey(0)`), and
  `Helper::saveTrackingData` (KITTI tracking format).
- `src/advanced_detection/det_2d`, `det_3d` - bundled detections for the 21 KITTI
  training sequences (3D missing for 0017); `pointgnn*`, `testing`, `training` - other sets.
- `src/tracking/*.txt` - authors' tracking outputs for the training sequences;
  `test_result_69/` - KITTI test-set outputs; zips - older result sets.
- `test/KF_test.cpp` - Kalman filter unit test (`TestTracker3D` target).
- Paths to the dataset, detections and outputs are hard-coded absolute paths
  of the authors' machines (`main.cpp` BASE_DIR, `util.cpp`, `ObjectDetection.cpp`).

## Build (native)
Needs CMake >= 3.16, OpenCV >= 4.1, PCL 1.10, Eigen3 (Ubuntu 20.04 packages work):
`cmake -S . -B build && cmake --build build -j3` -> `Tracking_3D`, `TestTracker3D`.

## Docker (replication)
- `Dockerfile` (Ubuntu 20.04): builds the upstream targets plus `dfr_headless`
  (`docker/headless_main.cpp`, `docker/CMakeLists.txt`), a copy of the main loop
  without sensor streaming, YOLO and viewers, so it runs on the bundled detections only.
- The authors' absolute paths used in `src/util.cpp` are mapped by symlinks in the image.
- `docker/run_demo.sh` (default CMD): runs `TestTracker3D`, tracks the sequences in
  `DFR_SEQS` (default 0000-0020), prints frames/timing, and
  `docker/compare_tracks.py` compares the outputs with `src/tracking/*.txt`.
- `docker build -t osrr/mohamednagymostafa__dfr-fastmot:demo .`
  `docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/mohamednagymostafa__dfr-fastmot:demo`
- MOTA/HOTA evaluation needs KITTI tracking labels (registration required); not included.

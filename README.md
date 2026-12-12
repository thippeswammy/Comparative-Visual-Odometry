# Comparative Visual Odometry

[![IEEE Xplore](https://img.shields.io/badge/IEEE%20Xplore-11766505-00629B?logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/abstract/document/11766505/)
[![Dataset GitHub](https://img.shields.io/badge/Dataset-GITAM--Campus--AV-181717?logo=github)](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-SDVLab%2FGITAM--Campus--AV-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/datasets/SDVLab/GITAM-Campus-AV)
[![Lab Org](https://img.shields.io/badge/Org-GITAM--MURTI--SDVLab-007367?logo=github)](https://github.com/GITAM-MURTI-SDVLab)
[![Platform](https://img.shields.io/badge/Platform-NVIDIA%20Jetson%20Xavier%20NX-76B900?logo=nvidia&logoColor=white)](#hardware-platform--custom-gitam-dataset)

Official companion codebase and evaluation framework for our IEEE paper:

> **Vision-Based Odometry: Comparative Analysis on Standard and Custom Datasets for Resource-Limited Vehicle Platforms**  
> **Authors:** N Sai Pranay Kumar (*Virya Autonomous Technologies*, `sainagella2811@gmail.com`), [Thippeswamy K S](https://github.com/thippeswammy) (*GITAM University*, `tshivare@gitam.in`), Dr. Prithvi Sekhar Pagala (*GITAM University*, `prithvisekhar@gmail.com`)  
> **Paper:** [IEEE Xplore — Document 11766505](https://ieeexplore.ieee.org/abstract/document/11766505/)  
> **Dataset:** [GITAM-Campus-AV (GitHub)](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV) · [SDVLab/GITAM-Campus-AV (Hugging Face)](https://huggingface.co/datasets/SDVLab/GITAM-Campus-AV) · [GITAM-MURTI-SDVLab Organization](https://github.com/GITAM-MURTI-SDVLab)

---

## Overview & Research Philosophy

Visual Odometry (VO) enables continuous ego-motion estimation in GPS-denied or degraded environments using low-cost, compact camera sensors. While standard benchmarks such as KITTI provide structured, predictable driving conditions, real-world autonomous deployment on resource-constrained embedded hardware introduces uneven terrain, vegetation occlusion, variable lighting, low-texture pavement, and dynamic obstacles.

This repository provides a **unified comparative benchmark** of **five monocular VO paradigms**—spanning classical feature-based, sparse optical flow, deep learning-based, and map-enabled SLAM baselines—evaluated under a common 7DoF alignment protocol on:
1. **KITTI Odometry Benchmark** (`Seq-01` Highway & `Seq-09` Urban)
2. **Custom GITAM Dataset** (`Seq-G00` Easy & `Seq-G01` Hard) collected on an autonomous ground vehicle

### Key Takeaway
Classical frame-to-frame ($F_{n-1} \to F_n$) pipelines are lightweight ($<130\text{ MB}$ RAM) but suffer catastrophic, unrecoverable tracking failures in unstructured scenes. Deep learning (DPVO) improves resilience at a substantial memory cost ($2.79\text{ GB}$ RAM), while map-enabled tracking with loop closure (ORB-SLAM Mono) achieves the only sub-10 m ATE across datasets—motivating the transition from adjacent frame-to-frame VO to **frame-to-map** tracking over a sliding window of keyframes.

---

## Evaluated Monocular VO Methods

| # | Method | Paradigm | Description |
|---|---|---|---|
| 1 | **Feature-Based VO** | Classical Geometric | ORB keypoints + Brute-Force Hamming matcher + RANSAC Essential Matrix (5-point algorithm) |
| 2 | **Optical Flow VO** | Classical Optical Flow | GFTT keypoints tracked via pyramidal Lucas-Kanade + RANSAC Essential Matrix |
| 3 | **DPVO** | Deep Learning (Patch-Based) | Recurrent sparse patch tracking with differentiable bundle adjustment |
| 4 | **DF-VO** | Deep Learning (Flow + Depth) | Coupled deep optical flow and monocular depth with flow-depth consistency pose optimization |
| 5 | **ORB-SLAM (Mono)** | Map-Enabled SLAM Baseline | Full monocular SLAM with local map tracking, loop closure, and DBoW2 relocalization |

---

## Hardware Platform & Custom GITAM Dataset

All algorithms were profiled on an autonomous buggy developed at **GITAM University, Bengaluru**, powered by an **NVIDIA Jetson Xavier NX** (6-core Carmel CPU, 384-core Volta GPU, 8 GB LPDDR4x RAM, Ubuntu 20.04 `aarch64`).

<p align="center">
  <img src="assets/platform/autonomous_buggy.jpg" alt="Autonomous Ground Vehicle at GITAM University" width="520"/>
</p>

### Sensor Suite
| Sensor | Model | Role |
|---|---|---|
| **Camera** | Intel RealSense D435i | RGB stream ($640 \times 480$ @ 30 FPS, intrinsically calibrated) — **primary VO input** |
| **LiDAR** | Velodyne VLP-16 | 16-channel 3D structural capture (recorded synchronously, not used as VO input) |
| **GNSS** | CUAV C-RTK 2HP (Dual-Antenna) | Centimeter-level RTK position (converted to UTM) + full attitude (yaw/pitch/roll) for **ground truth** |

### Dataset Sequences
The full **Custom GITAM Dataset** (including extracted RGB/depth/LiDAR/GNSS folders, ROS 2 MCAP bags, C11 explorer API, and Python SDK) is publicly released at:
- **GitHub Repository:** [GITAM-MURTI-SDVLab/GITAM-Campus-AV](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV)
- **Hugging Face Dataset:** [SDVLab/GITAM-Campus-AV](https://huggingface.co/datasets/SDVLab/GITAM-Campus-AV)

The two odometry sequences evaluated in the paper map to the released drives as follows:
- **Seq-G00 (Easy)** → `2026_01_14_drive_0001_sb_circles`: Single-loop trajectory (~430.5 m, 3,447 frames) with varying path widths and non-uniform feature density.
- **Seq-G01 (Hard)** → `2026_01_14_drive_0002_main_gate_loop`: Multi-loop intersecting trajectory (~773.9 m, 5,519 frames) featuring long straight stretches, sharp turns, vegetation occlusion, and near-featureless pavement.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/platform/gitam_seq_g00_gt.png" alt="GITAM Seq-G00 Ground Truth" width="100%"/><br/>
      <sub><b>Seq-G00 (Easy)</b> — Single-loop (~430.5 m, 3,447 frames)</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/platform/gitam_seq_g01_gt.png" alt="GITAM Seq-G01 Ground Truth" width="100%"/><br/>
      <sub><b>Seq-G01 (Hard)</b> — Multi-loop (~773.9 m, 5,519 frames)</sub>
    </td>
  </tr>
</table>

---

## Evaluation & Computational Profiling Architectures

Because of conference page limits, the full trajectory evaluation pipeline diagram was omitted from the published IEEE paper. Both architectures used in our framework are documented below:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/architecture/evaluation_pipeline.png" alt="Odometry Evaluation Architecture" width="95%"/><br/>
      <sub><b>Trajectory Evaluation Architecture</b> (<code>kitti-odom-eval/</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/architecture/resource_monitor_pipeline.png" alt="Computational Resource Monitoring Architecture" width="95%"/><br/>
      <sub><b>Asynchronous Resource Monitoring Architecture</b> (<code>utils/monitor.py</code>)</sub>
    </td>
  </tr>
</table>

### 1. Trajectory Evaluation Pipeline (`kitti-odom-eval/`)
To resolve monocular scale ambiguity fairly across all five methods, each predicted trajectory is aligned once to ground truth using a **7DoF Umeyama similarity transform** (rotation, translation, scale), after which all metrics are computed on the aligned trajectory:
- **ATE (m):** Global translational Root Mean Square Error (RMSE).
- **$\text{RPE}_T$ (m) & $\text{RPE}_R$ (°):** Local-to-mid-range relative translation and rotation error over sub-trajectories of lengths $\{100, 200, \ldots, 800\}\text{ m}$.
- **$t_{rel}$ (%) & $r_{rel}$ (°/100 m):** Length-normalized KITTI relative translation and rotation errors.
- **Drift (m / %):** Residual endpoint deviation relative to ground truth.

### 2. Computational Resource Monitoring (`utils/monitor.py`)
Each VO runner spawns `utils/monitor.py` as an **asynchronous subprocess** attached to the VO process PID (`--pid`), sampling CPU%, RSS RAM (MB), and GPU utilization/memory/power (via `psutil` and `pynvml`) at 1 Hz. When the VO run finishes, it creates a `stop.txt` trigger file so the monitor cleanly aggregates and exports average statistics to `usage.json` with minimal runtime overhead.

---

## Quantitative Results

### Trajectory Accuracy (KITTI Benchmark vs. Custom GITAM Dataset)

| Method | KITTI ATE (m) | KITTI $\text{RPE}_T$ (m) | KITTI $\text{RPE}_R$ (°) | KITTI $t_{rel}$ (%) | KITTI $r_{rel}$ (°/100m) | KITTI Drift (m) | GITAM ATE (m) | GITAM $\text{RPE}_T$ (m) | GITAM $\text{RPE}_R$ (°) | GITAM $t_{rel}$ (%) | GITAM $r_{rel}$ (°/100m) | GITAM Drift (m) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **DPVO** | 105.55 | 0.18 | **0.03** | 10.71 | **0.21** | 154.11 | 38.60 | 0.18 | 0.55 | 43.07 | 43.51 | 35.47 |
| **DF-VO** | 188.97 | 1.06 | 0.64 | 45.21 | 11.81 | 150.45 | — | — | — | — | — | — |
| **Optical Flow VO** | 104.02 | 0.29 | 0.27 | 11.57 | 2.71 | 172.59 | 65.77 | 0.16 | 8.05 | 35.06 | 31.97 | 56.66 |
| **Feature-Based VO** | 103.86 | 0.55 | 0.22 | 13.74 | 1.97 | 142.96 | 66.20 | 0.24 | 7.01 | 44.59 | 45.45 | 65.08 |
| **ORB-SLAM (Mono)** | **17.10**† | **1.59**† | 0.14† | **5.97**† | 0.61† | **8.70**† | **7.98** | **0.17** | **0.78** | **58.67** | **62.88** | **11.27** |

<sub>† ORB-SLAM (Mono) KITTI results are reported on Seq-09 only (failed to initialize on high-speed feature-sparse Seq-01). DF-VO failed to track on both Custom GITAM Dataset sequences.</sub>

### Computational Efficiency (NVIDIA Jetson Xavier NX)

| Method | KITTI FPS | KITTI CPU (%) | KITTI RAM (MB) | GITAM FPS | GITAM CPU (%) | GITAM RAM (MB) |
|---|---:|---:|---:|---:|---:|---:|
| **DPVO** | 1.25 | 22.96 | 2792.60 | 1.84 | 21.81 | 2653.00 |
| **DF-VO** | 1.12 | 75.00 | 1800.00 | *Failed* | *Failed* | *Failed* |
| **Optical Flow VO** | 2.24 | 28.97 | 113.81 | 2.91 | 29.07 | 106.35 |
| **Feature-Based VO** | 2.36 | 38.80 | 126.81 | 3.66 | 39.18 | 127.90 |
| **ORB-SLAM (Mono)** | 2.51 | 45.95 | 1347.68 | 3.69 | 43.65 | 1280.00 |

<sub>Note: Due to Jetson Xavier NX's unified memory architecture, GPU memory consumed by DPVO and DF-VO is implicitly reflected in the RAM figures.</sub>

> **Raw Evaluation Data:** Full per-run estimated trajectories, per-segment error logs, `result.txt` summaries, and computational profiling matrices (`computational_matrix/`, `eval_matrix/`, `eval_matrix1/`, and `vo_data/`) are archived in [`evaluation_results/`](evaluation_results/README.md).

---

## Trajectory Comparison Plots

### KITTI Seq-01 (Highway — 1,101 frames, 2,453 m)
<table>
  <tr>
    <td align="center" width="25%"><img src="assets/plots/kitti_01_feature_based.png" width="100%"/><br/><sub>Feature-Based VO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/kitti_01_optical_flow.png" width="100%"/><br/><sub>Optical Flow VO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/kitti_01_dpvo.png" width="100%"/><br/><sub>DPVO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/kitti_01_dfvo.png" width="100%"/><br/><sub>DF-VO</sub></td>
  </tr>
</table>

### KITTI Seq-09 (Urban — 1,591 frames, 1,705 m)
<table>
  <tr>
    <td align="center" width="33%"><img src="assets/plots/kitti_09_feature_based.png" width="100%"/><br/><sub>Feature-Based VO</sub></td>
    <td align="center" width="33%"><img src="assets/plots/kitti_09_optical_flow.png" width="100%"/><br/><sub>Optical Flow VO</sub></td>
    <td align="center" width="33%"><img src="assets/plots/kitti_09_dpvo.png" width="100%"/><br/><sub>DPVO</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="assets/plots/kitti_09_dfvo.png" width="100%"/><br/><sub>DF-VO</sub></td>
    <td align="center" width="33%"><img src="assets/plots/kitti_09_orb_slam_mono.png" width="100%"/><br/><sub>ORB-SLAM (Mono)</sub></td>
    <td></td>
  </tr>
</table>

### Custom GITAM Dataset — Seq-G00 (Easy) & Seq-G01 (Hard)
<details open>
<summary><b>Seq-G00 (Easy — Single Loop, ~430.5 m)</b></summary>
<table>
  <tr>
    <td align="center" width="25%"><img src="assets/plots/gitam_g00_feature_based.png" width="100%"/><br/><sub>Feature-Based VO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/gitam_g00_optical_flow.png" width="100%"/><br/><sub>Optical Flow VO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/gitam_g00_dpvo.png" width="100%"/><br/><sub>DPVO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/gitam_g00_orb_slam_mono.png" width="100%"/><br/><sub>ORB-SLAM (Mono)</sub></td>
  </tr>
</table>
</details>

<details open>
<summary><b>Seq-G01 (Hard — Multi-Loop Intersecting, ~773.9 m)</b></summary>
<table>
  <tr>
    <td align="center" width="25%"><img src="assets/plots/gitam_g01_feature_based.png" width="100%"/><br/><sub>Feature-Based VO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/gitam_g01_optical_flow.png" width="100%"/><br/><sub>Optical Flow VO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/gitam_g01_dpvo.png" width="100%"/><br/><sub>DPVO</sub></td>
    <td align="center" width="25%"><img src="assets/plots/gitam_g01_orb_slam_mono.png" width="100%"/><br/><sub>ORB-SLAM (Mono)</sub></td>
  </tr>
</table>
</details>

---

## Repository Structure

```text
Comparative-Visual-Odometry/
├── assets/                                # Architecture diagrams, platform photos, and trajectory plots
│   ├── architecture/                      # Evaluation & resource monitoring pipeline diagrams
│   ├── platform/                          # Autonomous buggy photo & GITAM ground truth sketches
│   └── plots/                             # KITTI (Seq-01/09) & GITAM (Seq-G00/G01) trajectory plots
├── evaluation_results/                    # Archived raw .txt trajectories, error logs & computational matrices
│   ├── results/                           # Timestamped evaluation snapshots (Jul 31 & Sep 21, 2025)
│   └── vo_data/                           # Baseline per-method Seq-09 trajectories & error logs
├── visual-odometry(opticalFlow_dense)/    # Classical Feature-Based (ORB) & Optical Flow (GFTT+LK) VO
│   └── source/
│       ├── orb_feature_run.py             # ORB Feature-Based VO runner with resource monitoring
│       ├── opticalFlow_run.py             # Optical Flow VO runner with resource monitoring
│       └── ...
├── DF-VisualOdometry/                     # Deep Flow Visual Odometry (DF-VO) pipeline
├── DPVO/                                  # Deep Patch Visual Odometry saved trajectories & plots
├── vo_mono_camera(Taeyoung96)/            # Monocular VO implementation & map integration utilities
├── kitti-odom-eval/                       # Unified evaluation suite (7DoF Umeyama, ATE/RPE/t_rel/r_rel/Drift)
│   ├── eval_odom.py / Kitti_odometry2.py  # Evaluation entry points
│   ├── dataset/                           # Ground-truth poses
│   └── vo_data/                           # Per-method trajectory outputs
├── utils/
│   └── monitor.py                         # Asynchronous CPU/RAM/GPU resource monitor (psutil + pynvml)
├── System_conf.py                         # Host & NVIDIA Jetson hardware/tegrastats profiler
└── requirements_venv.txt                  # Base Python dependencies
```

---

## Quick Start

### 1. Inspect Hardware & System Configuration
```bash
python3 System_conf.py
```

### 2. Run Classical VO Pipelines (with Asynchronous Resource Monitoring)
```bash
# Optical Flow VO (GFTT + Pyramidal Lucas-Kanade)
cd "visual-odometry(opticalFlow_dense)/source"
python3 opticalFlow_run.py --data_dir_root /path/to/data/

# Feature-Based VO (ORB + Essential Matrix)
python3 orb_feature_run.py --data_dir_root /path/to/data/
```
Each script automatically launches `utils/monitor.py` in a background subprocess and writes averaged CPU, RAM, and GPU usage to `usage.json`.

### 3. Evaluate Estimated Trajectories
```bash
cd kitti-odom-eval
python3 eval_odom.py --result ./vo_data/<method_folder> --align 7dof
```

---

## Related Repositories & Contact

### Dataset & Lab Organization
- **Custom GITAM Dataset (Code, SDK & Tools):** [GITAM-MURTI-SDVLab/GITAM-Campus-AV](https://github.com/GITAM-MURTI-SDVLab/GITAM-Campus-AV)
- **Custom GITAM Dataset (Data Downloads):** [SDVLab/GITAM-Campus-AV on Hugging Face](https://huggingface.co/datasets/SDVLab/GITAM-Campus-AV)
- **Research Lab Organization:** [GITAM-MURTI-SDVLab](https://github.com/GITAM-MURTI-SDVLab) (*GITAM University, Bengaluru — MURTI-SDV Lab*)

### Companion VO / SLAM Repositories
- **DPVO:** [thippeswammy/DPVO](https://github.com/thippeswammy/DPVO)
- **ORB-SLAM2 (with Jetson & resource monitoring):** [thippeswammy/ORB_SLAM2](https://github.com/thippeswammy/ORB_SLAM2)
- **ORB-SLAM3:** [thippeswammy/ORB_SLAM3](https://github.com/thippeswammy/ORB_SLAM3)
- **KITTI Odometry Evaluation Toolbox:** [GITAM-MURTI-SDVLab/kitti-odom-eval](https://github.com/GITAM-MURTI-SDVLab/kitti-odom-eval) · [thippeswammy/kitti-odom-eval](https://github.com/thippeswammy/kitti-odom-eval)

### Authors & Contact
- **Thippeswamy K S** — [GitHub (@thippeswammy)](https://github.com/thippeswammy) · `tshivare@gitam.in`
- **N Sai Pranay Kumar** — *Virya Autonomous Technologies* · `sainagella2811@gmail.com`
- **Dr. Prithvi Sekhar Pagala** — *GITAM University* · `prithvisekhar@gmail.com`

---

## Citation

If you find this codebase, evaluation pipeline, or the Custom GITAM Dataset useful in your research, please cite our IEEE paper:

```bibtex
@inproceedings{kumar2026vision,
  title     = {Vision-Based Odometry: Comparative Analysis on Standard and Custom Datasets for Resource-Limited Vehicle Platforms},
  author    = {Kumar, N Sai Pranay and Thippeswamy, K S and Pagala, Prithvi Sekhar},
  booktitle = {IEEE},
  year      = {2026},
  url       = {https://ieeexplore.ieee.org/abstract/document/11766505/}
}
```

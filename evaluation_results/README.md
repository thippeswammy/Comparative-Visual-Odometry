# Evaluation Results & Raw Metrics Data

This directory archives the raw numerical outputs, estimated camera trajectories, per-segment error logs, and computational resource profiling logs generated during our comparative Visual Odometry & SLAM evaluation (480 `.txt` files total; interactive `.html` and `.png` plots are omitted to keep the repository lightweight—key plots are hosted in [`../assets/plots/`](../assets/plots/)).

---

## Directory Layout

```text
evaluation_results/
├── results/
│   ├── evaluation_snapshot_2025-06-26_to_2025-07-31/   # Earlier evaluation snapshot (226 .txt files)
│   │   ├── computational_matrix/                       # Per-run CPU, RAM, GPU, power, FPS logs
│   │   ├── eval_matrix/                                # Primary trajectory poses, errors/, and result.txt
│   │   └── eval_matrix1/                               # Alternate evaluation pass trajectories & errors
│   └── evaluation_snapshot_2025-06-26_to_2025-09-21/   # Latest complete snapshot (233 .txt files)
│       ├── computational_matrix/                       # Per-run CPU, RAM, GPU, power, FPS logs
│       ├── eval_matrix/                                # Primary trajectory poses, errors/, and result.txt
│       └── eval_matrix1/                               # Alternate evaluation pass trajectories & errors
└── vo_data/                                            # Baseline per-method Seq-09 trajectories & errors (21 .txt files)
    ├── _1_featureBasedVo/
    ├── _2_opticalFlowVo/
    ├── _3_DF_VO/
    ├── _4_DF_VisualOdometry/
    ├── _5_DPVO_VO/
    ├── _6_orb_slam2_mono/
    └── _6_orb_slam2_stereo/
```

---

## File Conventions

### 1. `computational_matrix/<method>/<seq>_<run>.txt`
Contains execution timing and asynchronous resource utilization summaries recorded by `utils/monitor.py`:
- `Total Time`, `Frames processed`, `FPS`
- `[AVERAGE USAGE]`: `avg_cpu`, `avg_cpu_overall`, `avg_gpu`, `avg_gpu_mem`, `avg_gpu_power`, `avg_ram`, `monitor_duration_seconds`

### 2. `eval_matrix/<method>/` and `eval_matrix1/<method>/`
- **`<seq>_<run>.txt`** (e.g., `01_1.txt`, `01_2.txt`, `01_3.txt`, `09_1.txt`, `09_2.txt`, `09_3.txt`): Estimated 3×4 camera poses in KITTI odometry format (12 space-separated floats per frame) across repeated trials (`_1`, `_2`, `_3`).
- **`errors/<seq>_<run>.txt`**: Sub-trajectory relative translation/rotation error samples computed by `kitti-odom-eval`.
- **`result.txt`**: Summary metrics (`t_rel`, `r_rel`, `ATE`, `Translational RMSE`, `RPE trans`, `RPE rot`, `GT Distance`, `Pred Distance`, `Drift`).

### 3. Evaluated Methods Included
| Folder Name | Method |
|---|---|
| `orb_feature_based_vo` / `_1_featureBasedVo` | Classical Feature-Based VO (ORB + Essential Matrix) |
| `optical_flow_based_vo` / `_2_opticalFlowVo` | Classical Optical Flow VO (GFTT + Lucas-Kanade) |
| `DFVO` / `_3_DF_VO` / `_4_DF_VisualOdometry` | Deep Flow Visual Odometry (DF-VO) |
| `DPVO` / `_5_DPVO_VO` | Deep Patch Visual Odometry (DPVO) |
| `mono` / `_6_orb_slam2_mono` | ORB-SLAM2 (Monocular) |
| `stereo` / `_6_orb_slam2_stereo` | ORB-SLAM2 (Stereo reference) |
| `droid_slam` / `droid_slam_indoor` / `droid_slam_outdoor` | DROID-SLAM (additional experimental runs) |

---

## Re-running Evaluation on Any Saved Trajectory

You can recompute full metrics or regenerate plots from any saved pose directory using `kitti-odom-eval`:

`eval_odom.py` opens `<seq>.txt` (e.g., `09.txt`) and writes `result.txt`, `errors/` and plots into the result folder. Copy the run you want to a scratch folder under that name first, so the archived files are not overwritten:

```bash
cd kitti-odom-eval
mkdir -p result/dpvo_09
cp ../evaluation_results/results/evaluation_snapshot_2025-06-26_to_2025-09-21/eval_matrix/DPVO/09_1.txt result/dpvo_09/09.txt
python3 eval_odom.py --result result/dpvo_09/ --align 7dof --seqs 9
```

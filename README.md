# Issac_Sim-CartPole
# Issac_Sim-CartPole

---

## Stage 2: Multi-Joint Robotic Arm Manipulation (Franka Panda 7-DOF)

### Stage 2A: 3D Target Reaching & Orientation Trade-Off (`Isaac-Reach-Franka-v0`)
Trained 4,096 parallel 7-DOF Franka Panda arms (`1,000` iterations, `98.3M` steps, `seed=42`) to track randomly teleporting 3D end-effector poses (`resampling_time_range = 4.0s`) and evaluated the trade-off between 3D position reach (`-0.2325`) and wrist orientation alignment:

| Orientation Weight | Position Error | Success Rate | Orientation Error | Engineering Takeaway |
| :--- | :--- | :--- | :--- | :--- |
| **`-0.10`** *(Baseline / Winner)* | **`1.69 cm`** (`0.0169 m`) | **`100.0%`** | `13.2°` (`0.2312 rad`) | **Optimal balance:** Sub-2cm accuracy with steady joint control (`action std: 0.04`). |
| **`-0.15`** *(Too Heavy)* | `25.6 cm` (`0.2557 m`) | `9.7%` | `3.5°` (`0.0621 rad`) | Radians scale (~10x meters) caused wrist alignment to dominate position reach. |
| **`-0.30`** *(Severe)* | `32.5 cm` (`0.3250 m`) | `1.5%` | `1.5°` (`0.0254 rad`) | Arm held wrist straight in mid-air rather than stretching out to touch the target. |

### Stage 2B: Physical Object Grasping & Lifting (`Isaac-Lift-Cube-Franka-v0`)
Trained 4,096 parallel Franka Panda arms (`1,500` iterations, `147.1M` steps, `seed=42`) using a multi-stage reward hierarchy (`reaching: 1.0` → `lifting: 15.0` → `goal_tracking: 16.0 + 5.0`):

* **Grasp & Retention:** `100.0%` success rate (`object_dropping: 0.0000` — zero cubes dropped across 4,096 environments).
* **Lift Performance:** `Episode_Reward/lifting_object: 13.42 / 15.0` (`Mean reward: 149.90`).
* **3D Placement Accuracy:** `Metrics/object_pose/position_error: 9.61 cm` (`0.0961 m`).

![Franka Lift TensorBoard Curves](franka-manipulation/images/franka_lift_tensorboard.png)
![Franka Lift 3D Viewer](franka-manipulation/images/franka_lift_viewer.png)

# Isaac Lab Reinforcement Learning Experiments

A hands-on robotics simulation and reinforcement learning (RL) portfolio built with **NVIDIA Isaac Lab** and **RSL-RL (PPO)**. This repository documents controlled experiments in reward shaping, telemetry diagnostics, policy evaluation, and multi-joint robot control.

---

## Repository Structure

```text
isaac-lab-rl-experiments/
├── cartpole/
│   ├── configs/
│   │   ├── cartpole_env_cfg.py       # Modified manager-based Cartpole configuration
│   │   └── env_cart_vel_005.yaml     # Verified runtime parameter snapshot
│   └── images/
│       ├── tensorboard_curves.png    # Learning curves (episode length, reward, action std)
│       └── cartpole_viewer.png       # Live 3D simulation playback
└── README.md
```

---

## Stage 1: Cartpole Reward Shaping & Regularization (`Isaac-Cartpole-v0`)

### Objective
Investigate how horizontal cart velocity regularization (`cart_vel` penalty weight) affects policy stability, convergence confidence, and physical motion efficiency without causing early termination or out-of-bounds drift.

### Experimental Setup
* **Environment:** `Isaac-Cartpole-v0` (Manager-Based Workflow)
* **Algorithm:** Proximal Policy Optimization (PPO via `rsl_rl`)
* **Parallel Environments:** `4,096`
* **Training Duration:** `150` iterations (`9,830,400` total environment steps)
* **Random Seed:** `42` (held constant across runs for deterministic comparison)

### Results: Velocity Penalty Sweep (`cart_vel` Weight)

| `cart_vel` Weight | Mean Episode Length | Success Rate | Termination Breakdown | Logged `cart_vel` Reward | Mean Action Std | Engineering Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`-0.01`** *(Default)* | `300.00 / 300` | `100.0%` | `100.0%` Time-out | `-0.0031` | `0.08` | Strong baseline; balances reliably for the full 5.0s episode. |
| **`-0.05`** *(Optimal)* | **`300.00 / 300`** | **`100.0%`** | **`100.0%` Time-out** | **`-0.0155`** | **`0.05`** | **Best balance:** Maintains 100% survival with tighter action confidence (`std: 0.05`) and zero failures. |
| **`-0.50`** *(Too Heavy)* | `283.28 / 300` | `90.4%` | `92.6%` Time-out / `7.4%` Out-of-Bounds | `-0.1611` | `0.04` | Hesitation penalty caused delayed recovery, forcing carts to chase falling poles off the track edge. |
| **`-2.00`** *(Severe)* | `36.36 / 300` | `0.0%` | `100.0%` Early Termination | — | `8.14` | **Over-penalization:** Movement cost outweighed survival reward, causing immediate episode failure. |

### Key Engineering Takeaways
1. **Balancing Primary Objectives vs. Regularization:** When a movement penalty is too large (`-2.00`), the policy discovers that terminating early yields a higher cumulative score than moving to catch the pole. A moderate penalty (`-0.05`) provides a clean regularization nudge without compromising task completion.
2. **Interpreting Scaled Telemetry:** Because logged reward terms equal `weight × unscaled_behavior`, comparing physical behavior across different weights requires dividing out the weight (`M = Logged Reward / weight`). Under `-0.05`, the unscaled velocity metric (`-0.0155 / -0.05 = 0.31`) matched the baseline (`-0.0031 / -0.01 = 0.31`), confirming the robot maintained optimal recovery speed while tightening policy variance (`Mean action std: 0.05`).
3. **Configuration Verification:** Always verify active parameters in the generated `params/env.yaml` log snapshot before interpreting TensorBoard curves.

### Visuals & Telemetry
<img width="960" height="504" alt="Screenshot 2026-11-30 134858" src="https://github.com/user-attachments/assets/f2b1f96f-9306-46a7-8903-3e3daa5fbc2b" />
<img width="960" height="504" alt="Screenshot 2026-11-30 134820" src="https://github.com/user-attachments/assets/a456b96c-4b3d-4891-af20-7dbab7f610e0" />
<img width="960" height="504" alt="Screenshot 2026-11-30 134913" src="https://github.com/user-attachments/assets/c8315530-48ba-4406-922d-52d235ea63b5" />



![TensorBoard Learning Curves](cartpole/images/tensorboard_curves.png)
![Cartpole 3D Simulation Viewer](cartpole/images/cartpole_viewer.png)

---

## Roadmap & Upcoming Stages

* [x] **Stage 1: Cartpole Control & Reward Shaping** — Baseline training, velocity penalty sweep, TensorBoard diagnostics, and `env.yaml` verification.
* [ ] **Stage 2: Multi-Joint Robotic Arm Manipulation (`Reach` & `Lift`)** — Scaling from 1-DOF planar control to 6/7-DOF 3D end-effector target tracking.
* [ ] **Stage 3: Quadruped Legged Locomotion (`ANYmal-C`)** — Velocity command tracking and terrain curriculum learning.
* [ ] **Stage 4: Perception & Sim-to-Real Readiness** — Camera/depth observations and domain randomization for real-world robustness.

# vein_bifurcation scans on the VATA 4-vein phantom (UR7e + Telemed MPRO-L40S) - README

---

## 📋 At a Glance

Teleoperated robotic ultrasound scans with a UR7e arm and a Telemed linear probe, finding and scanning the bifurcated vein of a VATA 4-vein phantom.

---

## 📖 Dataset Overview

The operator teleoperates the UR7e to place the probe on the phantom, find the bifurcated vein in the transverse view, centre it, and scan along it toward the branches or the trunk. The set has 2 successful scans, 2 recoveries (the probe starts on a non bifurcated vein and is moved back to the bifurcated vein) and 1 failure. Every frame carries a status (nominal, failure, recovery), a failure class, a segment description, a phase and a gesture.

| | |
| :--- | :--- |
| **Total Hours** | `0.04` (4,463 frames at 30 fps, about 2.5 minutes; each episode about 30 s) |
| **Total Trajectories** | `5` |
| **Data Type** | `[x] Phantom / Table-Top` |
| **License** | OpenMDW-1.1 |
| **Version** | `1.0` |

---

## 🎯 Tasks & Domain

### Domain

- [x] **Ultrasound Robotics**

### Demonstrated Skills

- Lowering the probe onto the phantom surface and making contact
- Finding the bifurcated vein in the transverse view and centring it
- Scanning along the vein toward the branches and toward the trunk
- Keeping both branches of the bifurcated vein in view
- Recovering when the probe is on a non bifurcated vein: sliding sideways back to the bifurcated vein
- Lifting the probe off the phantom

---

## 🔬 Data Collection Details

### Collection Method

- [x] **Human Teleoperation**

### Operator Details

| | Description |
| :--- | :--- |
| **Operator Count** | `1` |
| **Operator Skill Level** | `[x] Intermediate (e.g., Trained Researcher)` |
| **Collection Period** | From `2026-11-24` to `2026-11-25` |

### Recovery Demonstrations

- [x] **Yes**

**If yes, please briefly describe the recovery process:**

In 2 episodes (indices 2-3) the probe first scans a non bifurcated vein, so the bifurcated vein is not in view (failure class `target_view_loss`). The operator slides the probe sideways back to the bifurcated vein, centres it in the transverse view and then scans along it. The failure and recovery parts are marked frame by frame in `observation.meta.status`.

---

## 💡 Diversity Dimensions

- [x] **Task Execution**

Episodes differ in how the scan is carried out: the sweep goes toward the branches, toward the trunk, or both, and the probe starts either on the bifurcated vein or on a non bifurcated vein.

---

## 🛠️ Equipment & Setup

### Robotic Platform(s)

- **Robot 1:** Universal Robots UR7e (6-DOF arm), holding the ultrasound probe on a fixed mount

### Sensors & Cameras

| Type | Model/Details |
| :--- | :--- |
| **Medical Imager** | Telemed MPRO-L40S linear probe, B-mode, 12 MHz, 64 elements, 40 mm depth, 40.6 mm field of view; captured at 800 x 793, stored as `observation.images.ultrasound` at 640 x 480, 30 fps (AV1) |
| **Wrist Camera** | Intel RealSense D415, colour, 640 x 480 @ 30 fps (`observation.images.wrist_camera`) |
| **Room/3rd Person Camera** | Colour camera, 640 x 480 @ 30 fps (`observation.images.tpv_camera`); records the scene only, not calibrated |
| **Force/Torque Sensor** | UR7e built-in force/torque sensor (payload compensated), given at the probe tip in the probe frame (`observation.meta.force_torque`, N and Nm; pressing gives negative Fz) |

Camera intrinsics are not provided (no `meta/calibration/camera_intrinsics.json`). Extrinsics are per frame: `observation.meta.wrist_cali_mtx` (wrist camera in the robot flange frame), `observation.meta.probe_cali_mtx` (probe tip in the flange frame: [0, -0.03773, 0.22779] m, no rotation) and `observation.meta.tpv_cali_mtx` (zeros: not calibrated). Each is [tx, ty, tz, qx, qy, qz, qw].

---

## 🎯 Action & State Space Representation

This dataset uses the same `action` / `observation.state` layout as the published Open-H ultrasound data: `action` is the absolute probe-tip pose with roll/pitch/yaw, and `observation.state` holds the joint angles. It is not the quaternion layout listed under Standardized Representations.

### Action Space Representation

**Primary Action Representation:**
- [x] **Absolute Cartesian** (position/orientation relative to robot base)

**Orientation Representation:**
- [x] **Euler Angles** (roll, pitch, yaw)

**Reference Frame:**
- [x] **Robot Base Frame**

**Action Dimensions:**
```
action: [x, y, z, roll, pitch, yaw]
- x, y, z: absolute probe-tip position in the robot base frame (meters)
- roll, pitch, yaw: absolute probe-tip orientation (radians)
```

### State Space Representation

**State Information Included:**
- [x] **Joint Positions** (all articulated joints)
- [x] **Force/Torque Readings** (in `observation.meta.force_torque`)

**State Dimensions:**
```
observation.state: [shoulder_pan, shoulder_lift, elbow, wrist_1, wrist_2, wrist_3]
- the 6 joint angles of the UR7e (radians)

observation.meta.force_torque: [fx, fy, fz, tx, ty, tz]
- force (N) and torque (Nm) at the probe tip in the probe frame
```

---

## ⏱️ Data Synchronization Approach

The robot state, force/torque, ultrasound images and both camera streams were recorded on one workstation in a single ROS 2 bag per episode, each message with its time stamp. During export every stream is put on one 30 fps grid by time stamp; the `timestamp` column is relative to the start of each episode (0 s at the first frame). The time offsets between ultrasound, cameras and robot were not measured on this rig: the ultrasound is shifted by -20 ms and the cameras by 0 ms, so the synchronization between modalities is only as good as these defaults.

---

## 🗂️ Episodes and Features

| index | episode | outcome | failure class |
|---|---|---|---|
| 0 | bifur_episode_0000 | success | |
| 1 | bifur_episode_0001 | success | |
| 2 | bifur_episode_0002 | recovery | target_view_loss |
| 3 | bifur_episode_0003 | recovery | target_view_loss |
| 4 | bifur_episode_0004 | failure | target_view_loss |

Splits in `meta/info.json`: `train` = the successful episodes 0-1, `recovery` = 2-3, `failure` = 4.

Other columns:

- `observation.meta.probe_type`: Telemed_MPRO-L40S_linear
- `observation.meta.probe_acquisition_param`: centre frequency 12 MHz, 64 elements, 4 cm depth, 40.6 mm field of view
- `observation.meta.usimg_org_resolution`: ultrasound image size as captured, 800 x 793
- `instruction.text`: the operator's description of the episode; the vein being scanned is called the bifurcated vein, the other veins of the phantom non bifurcated veins
- `instruction.task`, `instruction.sub_task` (`scanning vein_bifurcation`), `instruction.phantom` (`VATA_4vein`), `instruction.cmd_sets`

Labels, one value per frame:

- `observation.meta.status`: nominal, failure or recovery (3,703 / 606 / 154 frames)
- `observation.meta.failure_class`: the Open-H failure class of the episode (empty in success episodes)
- `observation.meta.step_description`: what the probe is doing in this part of the episode (for example "Slide sideways from non bifurcated vein toward bifurcated vein to bring it to the middle."); in failure parts it says what went wrong
- `observation.meta.phase`: approach_and_contact, target_localisation, sweep_scan, view_acquisition, reacquisition_recovery (empty where no phase was found, mostly before and after the scan)
- `observation.meta.gesture`: slide, rock, compress or decompress (empty when none)

---

## 👥 Attribution & Contact

| | |
| :--- | :--- |
| **Principal Investigator** | Dr Deepak Raina (Assistant Professor) |
| **Dataset Lead** | Shivaraj Panishettar (Project Associate, data collection lead) |
| **Institution** | Centre for Artificial Intelligence and Robotics (CAIR), Indian Institute of Technology (IIT) Mandi, Himachal Pradesh, India |
| **Contact Email** | deepakraina@iitmandi.ac.in (PI), shivraj_panishettar@projects.iitmandi.ac.in (dataset lead) |
| **Citation (BibTeX)** | <pre><code>@misc{iitmandi_vein_bifurcation_2026,<br>  author = {Raina, Deepak and Panishettar, Shivaraj},<br>  title = {vein\_bifurcation scans on the VATA 4-vein phantom},<br>  year = {2026},<br>  publisher = {Open-H-Embodiment}<br>}</code></pre> |

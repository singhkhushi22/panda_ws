## 🐼 Franka Panda Color Sorting Robot

A **ROS 2 Jazzy**-based color-sorting system using the **Franka Emika Panda** robotic arm.
This project integrates **OpenCV** for vision, **MoveIt 2** for motion planning, and **Gazebo** for simulation.
The Panda robot automatically detects colored objects (Red / Green / Blue) and performs pick-and-place operations.

---

### 🚀 Quick Start — How to Use This Repository

#### 1️⃣ Clone the Repository

```bash
cd ~/panda_ws/src
git clone https://github.com/singhkhushi22/panda_ws.git
```

#### 2️⃣ Install Dependencies

```bash
cd ~/panda_ws
sudo apt install python3-rosdep -y
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

#### 3️⃣ Build the Workspace

```bash
colcon build
```

#### 4️⃣ Source the Setup File

```bash
source install/setup.bash
```

#### 5️⃣ Launch the Complete System

In **Terminal 1**, start the bringup (Gazebo + MoveIt + Vision):

```bash
ros2 launch panda_bringup pick_and_place.launch.py
```

In **Terminal 2**, run the pick-and-place node with a target color:

```bash
ros2 run pymoveit2 pick_and_place.py --ros-args -p target_color:=R
```

👉 Replace `R` with `G` or `B` for other colors.
Stop (Ctrl + C) and rerun to change the target color.

✅ The Panda arm will detect the chosen color and place the object in its assigned area.

---

### 🧩 Project Overview

A complete ROS 2 Jazzy color-sorting pipeline demonstrating:

* Franka Panda robot model and controllers
* MoveIt 2 for motion planning
* OpenCV-based color detection
* PyMoveIt2 for pick-and-place control
* Unified bringup for Gazebo + RViz + Vision

---

### 🏗️ Step-by-Step Development

#### **Step 1 — Robot Description**

```bash
ros2 pkg create --build-type ament_cmake panda_description
```

Add URDF, meshes, and configuration files.
Visualize:

```bash
ros2 launch panda_description display.launch.py
```

#### **Step 2 — Controllers**

```bash
ros2 pkg create --build-type ament_python panda_controller
```

Add `panda_controllers.yaml`, `controller.launch.py`, and test with:

```bash
ros2 launch panda_controller controller.launch.py
```

#### **Step 3 — MoveIt 2 Setup**

Use the MoveIt Setup Assistant:

```bash
ros2 run moveit_setup_assistant moveit_setup_assistant
```

Create `panda_moveit` package, add generated configs, and test:

```bash
ros2 launch panda_moveit moveit.launch.py
```

#### **Step 4 — Vision with OpenCV**

```bash
ros2 pkg create --build-type ament_python panda_vision
```

Implement `color_detector.py`:

* Subscribes to camera images
* Filters HSV colors (R/G/B)
* Publishes detected color position

#### **Step 5 — Pick & Place with PyMoveIt2**

Clone PyMoveIt2:

```bash
git clone https://github.com/AndrejOrsula/pymoveit2.git
```

Implement `pick_and_place.py` node to:

* Subscribe to color detections
* Plan motion via PyMoveIt2
* Control gripper and perform pick-and-place

---

### 📂 Package Summary

| Package               | Description                      |
| --------------------- | -------------------------------- |
| **panda_description** | URDF, meshes, robot model        |
| **panda_controller**  | Controllers and configurations   |
| **panda_moveit**      | MoveIt 2 motion planning         |
| **panda_vision**      | Color detection using OpenCV     |
| **panda_bringup**     | Launch files for complete system |
| **pymoveit2**         | Pick-and-place control node      |

---

### 🧠 Key Technologies

| Component       | Purpose                       |
| --------------- | ----------------------------- |
| **ROS 2 Jazzy** | Core framework                |
| **Gazebo**      | Simulation environment        |
| **RViz**        | Visualization tool            |
| **MoveIt 2**    | Motion planning & execution   |
| **PyMoveIt2**   | Python interface for MoveIt 2 |
| **OpenCV**      | Real-time color vision        |

---

### 🛠️ Dependencies

```bash
sudo apt install \
  ros-jazzy-moveit \
  ros-jazzy-ros2-control \
  ros-jazzy-ros2-controllers \
  ros-jazzy-ros-gz \
  ros-jazzy-cv-bridge \
  python3-opencv \
  python3-colcon-common-extensions
```
### 💡 Future Enhancements

* Integration with a real Franka Panda
* Depth-based grasping (ZED / RealSense)
* Multi-object sorting logic
* Adaptive color thresholds

---

### 📄 License

This project is licensed under the **MIT License**.

---

### 🤝 Acknowledgments

* **Franka Emika Panda ROS 2**
* **MoveIt 2 Community**
* **PyMoveIt2**
* **ROS 2 Contributors**



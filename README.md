# RoboFEI Humanoide

ROS 2 software developed by the RoboFEI team for its physical humanoid robots.

---

## Packages

The project is organized into the following packages:

| Package | Description |
|---|---|
| **control** | Robot motion control and movement parameters. |
| **custom_interfaces** | Custom ROS 2 interfaces used throughout the project. |
| **decision** | Decision-making algorithms for the robots. |
| **GC** | Communication with the GameController. |
| **localization_pkg** | Robot localization. |
| **robotis_ws** | Communication with the robot motors. |
| **start** | Launch files to start all nodes together. |
| **um7** | IMU data acquisition and processing. |
| **vision_pkg** | Robot vision system. |

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/RoboFEI/RoboFEI_Humanoide.git
cd RoboFEI_Humanoide
```

### 2. Install dependencies

Install **ROS 2 Humble** and the libraries required by the project:

```bash
./comandos.sh
```

### 3. Build the workspace

From the repository root, compile the packages:

```bash
colcon build --symlink-install
```

### 4. Source the environment

```bash
source install/setup.bash
```

## Running the Software

### Launch all nodes

To start all nodes together:

```bash
ros2 launch start start.launch.py
```

### Run individual nodes

The following commands allow you to run specific components independently.

| Component | Command |
|---|---|
| **Control** | `ros2 launch robot_bringup control_bringup.launch.py` |
| **Decision** | `ros2 run decision_pkg decision_node` |
| **GameController** | `ros2 run game_controller connect` |
| **IMU** | `ros2 run um7 um7_node` |
| **Motors** | `ros2 run motors_pkg motors_communication` |
| **Vision** | `ros2 launch robot_bringup vision_bringup.launch.py` |

---

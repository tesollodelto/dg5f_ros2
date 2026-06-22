> **⚠️ Experimental — ROS 2 Lyrical (work in progress)**
>
> This `lyrical` branch carries in-progress ROS 2 Lyrical compatibility changes
> (modern CMake target linking, and the updated `on_init` hardware-interface API
> in `delto_hardware`). **It has not been fully tested yet.** For stable use on
> ROS 2 Humble / Jazzy, use the `main` branch.

# DG5F ROS 2

[![CI](https://github.com/tesollodelto/dg5f_ros2/actions/workflows/ci.yml/badge.svg)](https://github.com/tesollodelto/dg5f_ros2/actions/workflows/ci.yml)
![ROS 2 Humble](https://img.shields.io/badge/ROS_2-Humble-blue?logo=ros)
![ROS 2 Jazzy](https://img.shields.io/badge/ROS_2-Jazzy-blue?logo=ros)

ROS 2 packages for the **Delto Gripper DG5F** (5-finger robotic hand, left/right).

## Packages

| Package | Description |
|---|---|
| `dg5f_description` | URDF/xacro model, meshes, and RViz display launch |
| `dg5f_driver` | ros2_control hardware driver and controller launch files |
| `dg5f_gz` | Gazebo simulation |
| `dg5f_moveit_config` | MoveIt 2 configuration (SRDF, planners, mock hardware) |

## Dependencies

This repository requires the following packages to build:

```bash
# Clone into your ROS 2 workspace src directory
git clone https://github.com/tesollodelto/dg_hardware.git
git clone https://github.com/tesollodelto/dg_tcp_comm.git
```

- [`delto_hardware`](https://github.com/tesollodelto/dg_hardware) — Unified hardware interface for Delto grippers
- [`delto_tcp_comm`](https://github.com/tesollodelto/dg_tcp_comm) — TCP communication library for Delto grippers

## Build

```bash
cd ~/ros2_ws
colcon build --packages-select dg5f_description dg5f_driver dg5f_gz dg5f_moveit_config
source install/setup.bash
```

## Launch

```bash
# RViz display
ros2 launch dg5f_description dg5f_right_display.launch.py
ros2 launch dg5f_description dg5f_left_display.launch.py

# Hardware driver
ros2 launch dg5f_driver dg5f_right_driver.launch.py
ros2 launch dg5f_driver dg5f_left_driver.launch.py

# Effort controller
ros2 launch dg5f_driver dg5f_right_effort_controller.launch.py
ros2 launch dg5f_driver dg5f_left_effort_controller.launch.py

# PID controller (20 individual controllers, one per joint)
ros2 launch dg5f_driver dg5f_right_pid_controller.launch.py
ros2 launch dg5f_driver dg5f_left_pid_controller.launch.py

# PID all controller (single multi-joint controller)
ros2 launch dg5f_driver dg5f_right_pid_all_controller.launch.py
ros2 launch dg5f_driver dg5f_left_pid_all_controller.launch.py
ros2 launch dg5f_driver dg5f_both_pid_all_controller.launch.py

# Gazebo simulation
ros2 launch dg5f_gz dg5f_right_gz.launch.py
ros2 launch dg5f_gz dg5f_left_gz.launch.py
ros2 launch dg5f_gz dg5f_both_gz.launch.py

# Mock hardware (no device required)
ros2 launch dg5f_driver dg5f_right_mock.launch.py
ros2 launch dg5f_driver dg5f_left_mock.launch.py

# MoveIt (mock hardware, default)
ros2 launch dg5f_moveit_config dg5f_right_moveit.launch.py
ros2 launch dg5f_moveit_config dg5f_left_moveit.launch.py

# MoveIt (real hardware)
ros2 launch dg5f_moveit_config dg5f_right_moveit.launch.py use_mock:=false delto_ip:=169.254.186.72
```

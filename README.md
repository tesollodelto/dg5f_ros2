# TESOLLO DG-5F-M ROS 2

[![CI](https://github.com/tesollodelto/dg5f_ros2/actions/workflows/ci.yml/badge.svg)](https://github.com/tesollodelto/dg5f_ros2/actions/workflows/ci.yml)
![ROS 2 Humble](https://img.shields.io/badge/ROS_2-Humble-blue?logo=ros)
![ROS 2 Jazzy](https://img.shields.io/badge/ROS_2-Jazzy-blue?logo=ros)
![ROS 2 Lyrical](https://img.shields.io/badge/ROS_2-Lyrical-orange?logo=ros)

Official ROS 2 packages for the **TESOLLO DG-5F-M**, a 5-finger dexterous robotic hand available in left- and right-hand variants.

This repository provides ROS 2 resources for simulation and real-hardware integration, including **URDF/Xacro robot descriptions, ros2_control hardware interfaces, Gazebo simulation, RViz visualization, and MoveIt 2 configurations**.

### Resources

- [DG-5F-M Product Page](https://www.tesollo.com/products/grippers/dg-5f-m)
- [TESOLLO ROS 2 Documentation](https://tesollodelto.github.io/tesollo_ros2/)
- [TESOLLO ROS 2 Repository](https://github.com/tesollodelto/tesollo_ros2)

## Packages

| Package | Description |
|---|---|
| `dg5f_description` | URDF/xacro model, meshes, and RViz display launch |
| `dg5f_driver` | ros2_control hardware driver and controller launch files |
| `dg5f_gz` | Gazebo simulation |
| `dg5f_moveit_config` | MoveIt 2 configuration (SRDF, planners, mock hardware) |

## Dependencies

This repository needs two shared packages. Note that the **package** names differ
from the **repository** names:

| Package (colcon) | Repository (git) | Description |
|---|---|---|
| `delto_hardware` | [`dg_hardware`](https://github.com/tesollodelto/dg_hardware) | Unified ros2_control hardware interface |
| `delto_tcp_comm` | [`dg_tcp_comm`](https://github.com/tesollodelto/dg_tcp_comm) | TCP communication library |

Where those packages live depends on how you cloned, so pick **one** of the two
layouts below. Do not mix them: two copies of `delto_hardware` in one workspace
makes `colcon` fail with a duplicate package name.

### Layout A — via the `tesollo_ros2` umbrella repo (recommended)

The shared packages are already included as submodules under `dg_common/`, so
**do not clone them separately**.

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/tesollodelto/tesollo_ros2.git
cd tesollo_ros2
git submodule update --init dg5f_ros2 dg_common/dg_tcp_comm dg_common/dg_hardware
```

```text
~/ros2_ws/src/
└── tesollo_ros2/
    ├── dg5f_ros2/
    └── dg_common/
        ├── dg_tcp_comm/     # package delto_tcp_comm
        └── dg_hardware/     # package delto_hardware
```

### Layout B — this repository standalone

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/tesollodelto/dg5f_ros2.git
git clone https://github.com/tesollodelto/dg_hardware.git
git clone https://github.com/tesollodelto/dg_tcp_comm.git
```

```text
~/ros2_ws/src/
├── dg5f_ros2/
├── dg_hardware/            # package delto_hardware
└── dg_tcp_comm/            # package delto_tcp_comm
```

## Build

Identical for both layouts — `--packages-up-to` resolves `delto_tcp_comm` and
`delto_hardware` from wherever they are in `src/`:

```bash
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-up-to dg5f_description dg5f_driver dg5f_gz dg5f_moveit_config
source install/setup.bash
```

> **Do not** use `--packages-select dg5f_description dg5f_driver dg5f_gz dg5f_moveit_config`. It skips `delto_hardware` and
> `delto_tcp_comm`, and the build then fails at `find_package(delto_hardware)`.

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

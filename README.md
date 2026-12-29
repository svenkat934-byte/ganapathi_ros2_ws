# 🕉️ Ganapathi ROS 2 Workspace

A custom ROS 2 workspace containing Python packages, robot description, bringup configurations, custom interfaces, and turtle controller implementations.

## 1. Workspace Creation

Create the workspace and its `src` directory.

```bash
mkdir -p ~/ganapathi_ros2_ws/src
cd ~/ganapathi_ros2_ws/src
```

### Workspace Structure

```text
ganapathi_ros2_ws/
└── src/
    ├── my_py_pkg/
    ├── my_robot_bringup/
    ├── my_robot_description/
    ├── my_robot_interfaces/
    └── turtle_controller_py/
```

---

## 2. ROS 2 Packages

### 2.1 my_py_pkg

**Package creation:**

```bash
ros2 pkg create my_py_pkg --build-type ament_python
```

**Purpose:**

Contains the main Python logic for implementing ROS 2 nodes and node communication methods.

**Main communication methods:**

- **Topics:** Publisher and Subscriber communication.
- **Services:** Client sends a request, and Server sends a response.
- **Actions:** Action Client sends a goal, while Action Server provides feedback and a final result.

**Connected to:** ROS 2 Python node development and communication.

**Code Documentation:**

➡️ [Click here to read Python Code Short Explanation](https://github.com/svenkat934-byte/ganapathi_ros2_ws/blob/main/src/my_py_pkg/my_py_pkg/code_short%20explationation.md)

---

### 2.2 my_robot_bringup

**Package creation:**

```bash
ros2 pkg create my_robot_bringup --build-type ament_cmake
```

**Folder structure:**

```text
my_robot_bringup/
├── config/
└── launch/
```

**Purpose:**

Contains configuration files and launch files required to start multiple ROS 2 nodes and robot-related processes.

#### config/

Contains configuration files (usually YAML) for passing parameters to ROS 2 nodes.

Examples:
- Node parameters
- Topic-related configurations
- Controller configurations
- Navigation configurations

**Connected to:** Node configuration and parameter management.

#### launch/

Contains Python launch files (`.launch.py`) used to launch multiple ROS 2 nodes and executables together.

Examples:
- Launching multiple nodes.
- Starting robot state publisher.
- Starting controllers.
- Launching Gazebo and RViz.

**Connected to:** ROS 2 launch system.

---

### 2.3 my_robot_description

**Package creation:**

```bash
ros2 pkg create my_robot_description --build-type ament_cmake
```

**Folder structure:**

```text
my_robot_description/
└── urdf/
```

#### urdf/

Contains robot description files written using URDF and Xacro (XML Macro) formats.

**Purpose:**

Defines the robot's physical and visual structure.

Examples:
- Robot links and joints.
- Visual and collision properties.
- Inertial properties.
- Sensor descriptions.
- Gazebo simulation plugins.

**Connected to:**
- RViz robot visualization.
- Gazebo robot simulation.
- Robot State Publisher.

---

### 2.4 my_robot_interfaces

**Package creation:**

```bash
ros2 pkg create my_robot_interfaces --build-type ament_cmake
```

**Folder structure:**

```text
my_robot_interfaces/
├── action/
├── msg/
└── srv/
```

#### action/

Contains custom ROS 2 action interface definitions.

**Action communication structure:**

```text
Goal
  |
  v
Feedback
  |
  v
Result
```

An action consists of three interface components:

- **Goal:** What the client wants the server to perform.
- **Feedback:** Continuous updates about the execution.
- **Result:** Final outcome after execution.

**Connected to:** Custom ROS 2 action communication.

#### msg/

Contains custom message definitions (`.msg`).

**Purpose:**

Defines custom data structures used for ROS 2 message communication, commonly through topics.

Examples:
- Sensor data.
- Robot status.
- Custom numerical data.
- Robot information.

**Connected to:** Custom topic message types.

#### srv/

Contains custom service definitions (`.srv`).

**Service communication structure:**

```text
Request
   |
   v
Response
```

- **Request:** Data sent by the service client.
- **Response:** Data returned by the service server.

**Connected to:** Custom ROS 2 service communication.

---

### 2.5 turtle_controller_py

**Package creation:**

```bash
ros2 pkg create turtle_controller_py --build-type ament_python
```

**Folder structure:**

```text
turtle_controller_py/
└── turtle_controller_py/
```

**Purpose:**

Contains Python code for controlling the turtlesim robot.

**Implemented tasks:**

- Drawing a circle.
- Drawing a square.
- Controlling turtle movement.
- Implementing movement logic using ROS 2 communication.

**Connected to:** TurtleSim robot control and Python-based ROS 2 applications.

---

## 3. Complete Workspace Architecture

```text
ganapathi_ros2_ws/
│
└── src/
    │
    ├── my_py_pkg/
    │   └── Python node logic
    │       ├── Topics
    │       ├── Services
    │       └── Actions
    │
    ├── my_robot_bringup/
    │   ├── config/
    │   │   └── YAML parameter files
    │   │
    │   └── launch/
    │       └── ROS 2 launch files
    │
    ├── my_robot_description/
    │   └── urdf/
    │       └── URDF and Xacro files
    │
    ├── my_robot_interfaces/
    │   ├── action/
    │   ├── msg/
    │   └── srv/
    │
    └── turtle_controller_py/
        └── turtle_controller_py/
            └── Turtle movement logic
```

---

## 4. Understanding ROS 2 Workspace as an Overlay

`ganapathi_ros2_ws` is a custom ROS 2 workspace that acts as an **overlay**.

An overlay allows you to add your own ROS 2 packages on top of the packages available in the installed ROS 2 environment.

For example:

```text
Underlay:
    /opt/ros/jazzy
          |
          v
Overlay:
    ~/ganapathi_ros2_ws
          |
          v
Your custom ROS 2 packages
```

This allows you to develop and use your own packages without modifying the original ROS 2 installation.

---

## 5. Build and Source Workspace

Navigate to the workspace:

```bash
cd ~/ganapathi_ros2_ws
```

Build all packages:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

Verify available packages:

```bash
ros2 pkg list
```

---

## 6. Important Package Relationships

| Package / Folder | Main Responsibility |
|---|---|
| `my_py_pkg` | Python ROS 2 node logic |
| `my_robot_bringup` | Robot startup and configuration |
| `config` | YAML parameter configuration |
| `launch` | Launch multiple ROS 2 nodes |
| `my_robot_description` | Robot model description |
| `urdf` | URDF and Xacro files |
| `my_robot_interfaces` | Custom ROS 2 interfaces |
| `action` | Goal, Feedback, Result |
| `msg` | Custom message definitions |
| `srv` | Request and Response |
| `turtle_controller_py` | Turtle movement implementation |

---

## 7. ROS 2 Communication Overview

| Communication | Components | Application |
|---|---|---|
| Topics | Publisher ↔ Subscriber | Sensor data, robot velocity |
| Services | Client ↔ Server | Request-response operations |
| Actions | Action Client ↔ Action Server | Navigation, robot movement |

---

**Project:** Ganapathi ROS 2 Workspace

**ROS 2 Distribution:** Jazzy

**Build System:** Colcon

**Supported Build Types:** `ament_python`, `ament_cmake`

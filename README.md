# ganapathi_ros2_ws


# ganapathi_ros2_ws

mkdir -p pkg ganapathi_ros2_ws/src

## src

### my_py_pkg

command :- ros2 pkg create my_py_pkg --build-type ament_python

#### my_py_pkg

### my_robot_bringup

command:- ros2 pkg create my_robot_bringup --build-type ament_cmake

#### config

#### launch

### my_robot_description

command:- ros2 pkg create my_robot_description --build-type ament_cmake

#### urdf

### my_robot_interfaces

command:- ros2 pkg create my_robot_interfaces --build-type ament_cmake

#### action

#### msg

#### srv

### turtle_controller_py

command: - ros2 pkg create turtle_controller_py --build-type ament_python

#### turtle_controller_py

# Sticky Notes

my_py_pkg folder contains the main python logic conditions for performing tasks like node creation and node communication methods like 
->topic(namely publisher and subscriber)
->server(client request and server response), 
->actions (client sends goal server sends feedback with result)

Connected to: my_py_pkg

ganapathi_ros2_Ws is custom workspace acts as an overlay. This overlay adds your own packages on top of the installed ros2 environment..

Connected to: ganapathi_ros2_ws

config folder contains code for parameters passing to node with topic name

Connected to: config

launch folder contains code for launching multiple ros execution files

Connected to: launch

action folder contains action interface data in form of :-
Goal
---
Result
---
Feedback

using this three interface msg data action node communication is done

Connected to: action

urdf folder contains code for launching robot in rviz and gazebo using xacro format xml code

Connected to: urdf

msg folder contains topic publisher message type and topic name

Connected to: msg

srv folder is used node server communication method message interface using request and response way .
form :-
request
---
response

Connected to: srv

contains code for how turtle bot is drawing circle and square

Connected to: turtle_controller_py

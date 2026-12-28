code file:- "robot_command.py" is showing the node server response execution like message robot movement
"robot_state_node.py" is showing the node server client request like robot state for every 5 seconds

---------------------------------
code file:- "turtle_draw_cricle.py" is showing how node is communication with turtlesim_node by using publisher to send velocity commands at queue size of 10,
subscribing turtle pose to estimate current position , and server client to change the robot moving path color and parameter to set color for path

passing command velocity linear and angular values with same value so that circle can be drawn
-------------------------------------

code file:- "turtle_draw_sqaure.py" is showing how node communicating with topic name "/turtle1/cmd_vel" to publish cmd_vel by subscription to "/turtle1/pose" to receive turtle position
and sending cmd_vel values by calculating distance and angle between them by using tolerance using state of robot 


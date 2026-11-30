# ROS2-study
https://docs.ros.org/en/lyrical/Get-Started/Installation/Windows-Install-Binary.html#system-requirements

## Activate ROS2:
Go to cmd

cd D:\pixi\bin\ros2-windows

pixi shell

call D:\pixi\bin\ros2-windows\local_setup.bat

## Turn on turtlesim:
### 1. turtlesim_node

**Activate ROS2**

ros2 run turtlesim turtlesim_node

### 2. turtle_teleop_key

Open a new terminal

**Activate ROS2**

ros2 run turtlesim turtle_teleop_key


## To turn on rqt:

Open a new terminal

**Activate ROS2**

.\\local_setup.ps1

rqt



## To control 2nd turtle:

Open a new terminal

**Activate ROS2**

cmd

call setup.bat

ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel


## Change turtle name:
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=**my_turtle**


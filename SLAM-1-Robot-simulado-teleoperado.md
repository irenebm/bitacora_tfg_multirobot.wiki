# [Tutorial](https://navigation.ros.org/tutorials/docs/navigation2_with_slam.html)  
## Requerimientos
Instalamos slam:
```
sudo apt install ros-foxy-slam-toolbox
```
Instalamos nav2 y turtlebot3:
```
sudo apt install ros-foxy-navigation2
sudo apt install ros-foxy-nav2-bringup
sudo apt install ros-foxy-turtlebot3*
```
Probamos que se ha instalado correctamente:
```
export TURTLEBOT3_MODEL=waffle
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/opt/ros/foxy/share/turtlebot3_gazebo/models
ros2 launch nav2_bringup tb3_simulation_launch.py
```
Y obtenemos:
![](https://github.com/irenebm/tfg_multirobot_evolucion/blob/main/wiki/test_nav2turtlebot3.png)
## Pasos
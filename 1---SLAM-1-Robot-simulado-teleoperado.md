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
Existen dos maneras de hacerlo:
### Lanzando cada cosa individualmente
Inicia la interfaz del robot y el editor del estado del robot:
```
ros2 launch turtlebot3_bringup robot.launch.py
```
En este paso he obtenido el siguiente error:
![](https://github.com/irenebm/tfg_multirobot_evolucion/blob/main/wiki/test_slamerror.png)  
debido a que trata de lanzar el robot físico y no el simulado.  
Lanzamos nav2:
```
ros2 launch nav2_bringup navigation_launch.py
```
Lanzamos slam:
```
ros2 launch slam_toolbox online_async_launch.py
```
Movemos el robot:
1. Con rviz 
```
rviz2
```
2. Con ros2 client:
```
ros2 topic pub /goal_pose geometry_msgs/PoseStamped "{header: {stamp: {sec: 0}, frame_id: 'map'}, pose: {position: {x: 0.2, y: 0.0, z: 0.0}, orientation: {w: 1.0}}}"
```
Guardamos el mapa:
```
ros2 run nav2_map_server map_saver_cli -f ~/map
```
### Lanzando todo a la vez
```
ros2 launch nav2_bringup tb3_simulation_launch.py slam:=True
```
Guardamos el mapa:
```
ros2 run nav2_map_server map_saver_cli -f ~/map
```
## Ejecución
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/E1SzPmoIwTw/0.jpg)](https://www.youtube.com/watch?v=E1SzPmoIwTw)  
Obtenemos el siguiente mapa:  
![](https://github.com/irenebm/tfg_multirobot_evolucion/blob/main/wiki/map.png)
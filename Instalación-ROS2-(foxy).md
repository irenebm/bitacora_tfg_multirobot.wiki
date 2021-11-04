## Instalamos ROS2:
[Pagina de instalación](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html)
```
locale
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
sudo apt update && sudo apt install curl gnupg2 lsb-release
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo sh -c 'echo "deb [arch=$(dpkg --print-architecture)] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros2-latest.list'
sudo apt update
sudo apt install ros-foxy-desktop
sudo apt install ros-foxy-ros-base
```
## Configuramos el entorno:
[Página de configuración](https://docs.ros.org/en/foxy/Tutorials/Configuring-ROS2-Environment.html)  
Añadimos en bashrc:
```
source /opt/ros/foxy/setup.bash
```
Instalamos colcon:
[Página de instalación](https://docs.ros.org/en/foxy/Tutorials/Colcon-Tutorial.html)
```
sudo apt install python3-colcon-common-extensions
```
Instalamos rosdep:
[Página de instalación](https://wiki.ros.org/rosdep#Installing_rosdep)
```
sudo apt-get install python3-rosdep
sudo rosdep init
rosdep update
```
## Creamos el espacio de trabajo:
[Página de creación del workspace](https://docs.ros.org/en/foxy/Tutorials/Workspace/Creating-A-Workspace.html)
```
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```
Probamos un ejemplo para ver si hemos realizado todo bien:
```
git clone https://github.com/ros/ros_tutorials.git -b foxy-devel
cd ..
```
Instalamos todas las dependencias del nuevo repositorio:
```
rosdep install -i --from-path src --rosdistro foxy -y
```
Añadimos a bashrc:
```
source /home/irenebm/ros2_ws/install/setup.bash
```
Compilamos:
```
colcon build o colcon build --symlink-install
```

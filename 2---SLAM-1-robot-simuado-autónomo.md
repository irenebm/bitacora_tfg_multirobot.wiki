Dos maneras diferentes de hacerlo:
![](https://github.com/irenebm/tfg_multirobot_evolucion/blob/main/wiki/bloques.png)  

Comienzo creando un nodo, border_points.cpp, que encuentra los puntos límite del mapa, es decir, los puntos frontera entre la parte que conocemos y tenemos en el mapa y la parte que desconocemos y nos gustaría almacenar en el mapa. 

Para probarlo, necesitamos ejecutar:

```
ros2 launch nav2_bringup tb3_simulation_launch.py slam:=True
ros2 run multi_nav2 border_points 
```

Con este nodo obtengo el siguiente resultado:

[![](https://img.youtube.com/vi/8fjsNyxSius/0.jpg)](https://www.youtube.com/watch?v=8fjsNyxSius)  

El robot se mueve a las posiciones que le mandamos en rviz, no autónomamente, pero podemos apreciar como los puntos frontera se van actualizando según se va moviendo.

Teniendo esto el siguiente paso es que el robot elija uno de estos puntos frontera y se vaya moviendo hacia ellos. Para conseguirlo he organizado el software como podemos ver en la siguiente imagen:

![](https://github.com/irenebm/tfg_multirobot_evolucion/blob/main/wiki/bloques2.png)  

* check_pf: similar a nuestro nodo previo, border_points, localiza los puntos frontera y los publica como MarkerArray, para poder visualizarlos en rviz, y como PoseArray, para que los demás nodos puedan suscribitse y conocer sus valores.
* Explorer
> - Explored: se suscribe a los puntos que publica el nodo check_pf para comprobar si siguen existiendo puntos frontera. Si siguen existiendo devuelve SUCCESS para que el robot se siga moviendo a ellos, si no, devuelve FAILURE para que el programa termine.
> - SelectPF: se suscribe a los puntos que publica el nodo check_pf y a la posición del robot. Teniendo esto, elije el punto frontera más lejano al robot para pasárselo al nodo move como goal por puertos.
> - Move: mediante la acción navigate_to_pose, se mueve al punto goal que le pasa por puertos el nodo SelectPF.
* patrolling_main: se encarga de la ejecución del behavior tree.

Con este planteamiento ejecutamos lo siguiente:

```
ros2 launch nav2_bringup tb3_simulation_launch.py slam:=True
ros2 run multi_nav2 check_pf 
ros2 run multi_nav2 patrolling_main 
```

y obtenemos:

[![](https://img.youtube.com/vi/TnXAI_2YebU/0.jpg)](https://www.youtube.com/watch?v=TnXAI_2YebU) 

TODO

[![](https://img.youtube.com/vi/r6fh2iz8o88/0.jpg)](https://youtu.be/r6fh2iz8o88)

TODO
 
[![](https://img.youtube.com/vi/V5DHwIdyzVM/0.jpg)](https://youtu.be/V5DHwIdyzVM)
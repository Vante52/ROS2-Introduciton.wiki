Esta wiki reúne únicamente la parte práctica de la clase de **Introducción a ROS 2**.

Aquí encontrarás comandos básicos para explorar el sistema usando **turtlesim**, `rqt` y la CLI de `ros2`.

## Contenido

1. [Preparación](#preparación)
2. [Crear workspace](#crear-workspace)
3. [Crear paquete](#crear-paquete)
4. [rqt graph](#rqt-graph)
5. [Nodos](#nodos)
6. [Tópicos](#tópicos)
7. [Services](#services)
8. [Parámetros](#parámetros)
9. [ROS Domain ID](#ros-domain-id)

## Nota

Los ejemplos están escritos para **ROS 2 Jazzy**.  
Si usas **Humble**, reemplaza `jazzy` por `humble` en los comandos de instalación.

---

# Preparación

## Instalar rqt

Instala las herramientas gráficas de `rqt`.

```bash
sudo apt update
sudo apt install '~nros-jazzy-rqt*'
```

---

# Crear workspace

## Crear la carpeta del workspace

Crea un workspace básico con su carpeta `src`.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

## Compilar el workspace

Genera las carpetas de compilación e instalación del workspace.

```bash
colcon build
```

## Cargar el workspace

Activa el overlay del workspace en la terminal actual.

```bash
source ~/ros2_ws/install/setup.bash
```

## Agregar el workspace al bashrc

Hace que el workspace se cargue automáticamente en nuevas terminales.

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

# Crear paquete

## Ir a la carpeta `src`

Los paquetes nuevos se crean dentro de `src`.

```bash
cd ~/ros2_ws/src
```

## Crear un paquete Python

Crea un paquete usando `ament_python`.

```bash
ros2 pkg create --build-type ament_python --license Apache-2.0 my_py_pkg
```

## Crear un paquete C++

Crea un paquete usando `ament_cmake`.

```bash
ros2 pkg create --build-type ament_cmake --license Apache-2.0 my_cpp_pkg
```

## Crear un paquete con nodo de ejemplo

También puedes crear un paquete con un nodo inicial.

```bash
ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name my_node my_demo_pkg
```

## Volver a compilar el workspace

Compila el workspace para que el nuevo paquete quede disponible.

```bash
cd ~/ros2_ws
colcon build
source ~/ros2_ws/install/setup.bash
```

## Instalar turtlesim

Instala la demo de `turtlesim`.

```bash
cd ~/ros2_ws/src
git clone -b jazzy https://github.com/ros/ros_tutorials.git
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash

```

---

# rqt graph

## Ejecutar turtlesim

Abre la ventana principal de la simulación.

```bash
ros2 run turtlesim turtlesim_node
```

## Ejecutar el teleop

Permite mover la tortuga con el teclado.

```bash
ros2 run turtlesim turtle_teleop_key
```

## Ver listas del sistema

Muestra las entidades activas del sistema ROS 2.

```bash
ros2 node list
ros2 topic list
ros2 service list
ros2 action list
```

## Abrir rqt

Abre la interfaz gráfica general de `rqt`.

```bash
rqt
```

## Remap de control

Envía el comando de velocidad de `turtle1` a `turtle2`.

```bash
ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel
```

---

# Nodos

## Ejecutar un nodo

Lanza el nodo principal de `turtlesim`.

```bash
ros2 run turtlesim turtlesim_node
```

## Renombrar un nodo

Ejecuta el nodo con otro nombre.

```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```

## Listar nodos

Muestra los nodos actualmente activos.

```bash
ros2 node list
```

## Ver información de un nodo

Muestra publishers, subscribers, services y acciones asociadas al nodo.

```bash
ros2 node info /my_turtle
```

---

# Tópicos

## Preparación

Ejecuta la simulación y el teclado.

```bash
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
```

## Abrir rqt_graph

Muestra gráficamente las conexiones entre nodos y tópicos.

```bash
ros2 run rqt_graph rqt_graph
```

## Listar tópicos

Muestra los tópicos activos.

```bash
ros2 topic list
```

## Listar tópicos con tipo

Muestra cada tópico junto con su tipo de mensaje.

```bash
ros2 topic list -t
```

## Escuchar un tópico

Muestra en consola los mensajes que circulan por un tópico.

```bash
ros2 topic echo /turtle1/cmd_vel
```

## Ver información de un tópico

Muestra cantidad de publishers y subscribers.

```bash
ros2 topic info /turtle1/cmd_vel
```

## Ver información detallada de un tópico

Muestra información más completa del tópico y su QoS.

```bash
ros2 topic info /turtle1/cmd_vel --verbose
```

## Tipo de mensaje usado

El tópico de velocidad usa el siguiente tipo:

```bash
geometry_msgs/msg/Twist
```

## Publicar manualmente en un tópico

Envía una velocidad lineal y angular a la tortuga.

```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
```

Versión abreviada:

```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.8}}"
```

## Publicar en un tópico a una tasa fija

Envía mensajes repetidamente una vez por segundo.

```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --rate 1
```

## Publicar en formato multilinea

Otra forma de escribir el mensaje usando YAML inline.

```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist 'linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0
'
```

## Escuchar la pose de la tortuga

Muestra en tiempo real la posición y orientación de la tortuga.

```bash
ros2 topic echo /turtle1/pose
```

---

# Services

## Preparación

Ejecuta la simulación y el teclado.

```bash
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
```

## Listar services

Muestra los servicios disponibles.

```bash
ros2 service list
```

## Listar services con tipo

Muestra cada servicio con su tipo de interfaz.

```bash
ros2 service list -t
```

## Ver el tipo de un service

Muestra qué interfaz usa un servicio específico.

```bash
ros2 service type /clear
```

## Ver información de un service

Muestra información básica del servicio.

```bash
ros2 service info /clear
```

## Ver la definición de una interfaz

Muestra la estructura del request y response del servicio.

```bash
ros2 interface show turtlesim/srv/Spawn
```

## Llamar un service vacío

Limpia las líneas dibujadas por la tortuga.

```bash
ros2 service call /clear std_srvs/srv/Empty
```

## Llamar un service con argumentos

Crea una nueva tortuga con posición y orientación inicial.

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2, y: 2, theta: 0.2, name: ''}"
```

Cambia el color del lapiz de la tortuga
```bash

ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 13, g: 19, b: 244, width: 5, off: 0}"
```
## Ejemplo adicional de introspección

Lanza una demo para observar services en ROS 2.

```bash
ros2 launch demo_nodes_cpp introspect_services_launch.py
```

---

# Parámetros

## Listar parámetros

Muestra todos los parámetros disponibles en los nodos activos.

```bash
ros2 param list
```

## Leer un parámetro

Consulta el valor actual de un parámetro.

```bash
ros2 param get /turtlesim background_g
```

## Modificar un parámetro

Cambia el valor de un parámetro en tiempo de ejecución.

```bash
ros2 param set /turtlesim background_r 150
```

## Exportar parámetros

Muestra todos los parámetros del nodo.

```bash
ros2 param dump /turtlesim
```

## Guardar parámetros en YAML

Guarda los parámetros del nodo en un archivo.

```bash
ros2 param dump /turtlesim > turtlesim.yaml
```

## Cargar parámetros desde un archivo

Carga parámetros previamente guardados.

```bash
ros2 param load /turtlesim turtlesim.yaml
```

## Ejemplo de archivo YAML

Formato básico de un archivo de parámetros para ROS 2.

```yaml
/turtlesim:
  ros__parameters:
    background_r: 150
    background_g: 86
    background_b: 255
```

---

# ROS Domain ID

## Ver variables de entorno ROS

Muestra las variables relacionadas con ROS en la terminal actual.

```bash
printenv | grep -i ROS
```

## Definir un dominio

Configura el `ROS_DOMAIN_ID` para separar este sistema ROS 2 de otros en la misma red.

```bash
export ROS_DOMAIN_ID=7
```

## Nota básica

Dos sistemas ROS 2 solo se descubren entre sí si comparten el mismo `ROS_DOMAIN_ID`.

---

# BONUS - Subir el contenido del workspace a GitHub

Si quieres inicializar Git en tu workspace actual y subir **solo lo que tienes en `src`** al repositorio remoto, puedes hacerlo así.

## Inicializar Git y conectar el remoto

Ubícate en la raíz del workspace:

```bash
cd ~/ros2_ws/src/
git init
git branch -M main
git remote add origin https://github.com/Vante52/ROS2-Introduciton.git
```
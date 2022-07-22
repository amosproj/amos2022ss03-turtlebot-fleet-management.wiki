![Block drawio](https://user-images.githubusercontent.com/92729241/172575315-6a446f7f-347f-421e-923d-1e7bfe096d65.png)

The project consists of two main components, the Fleet Management System (FMS) running on a Raspberry Pi and the Turtlebot Control System running directly on the robots. 
The two systems are interconnected by a wifi which is powered by OpenWRT and communicate which each other over MQTT by using VDA5050 messages.

# Fleet Management

The fleet management system is built as a web application and consists of a frontend and backend.

## Backend 
The fleet management backend is written in Python

The fleet management backend coordinates a fleet of up to five turtlebots by:
* receiving requests from a user from the fleet managment frontend already shown before
* planning global routes from station A to B
* sending global routes to turtlebots
* scheduling turtlebots to fulfill tasks and recharge
* keeping track where the turtlebots are and what their current state is

It consists of x main modules:
* **Main** ([main.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/main.py)) <br>
Starting point of the whole Fleet Management. Reads in the config file, creates the graph using [vmap_importer](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/vmap_importer.py), creates the AGVs based on the config and starts all the threads.

* **Webserver** ([webserver.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/webserver.py)) <br>
Runs in his own designated thread and is responsible for starting the webserver and receiving and executing requests from the frontend.

* **VMap Importer** <br>
Reads vmap file created with Sick SMET and converts it to a graph

* **Graph** <br>
Contains classes for graph storage and traversal

* **MQTT** <br> 
Establishes MQTT connection with broker. Receives VDA5050 packets and forwards them to worker module. Sends outgoing VDA5050 packets.

* **Worker** <br>
Fulfills requests, plans and manages everything

* **Order** <br>
...

## Frontend

The fleet management frontend displays ... and gives ... options. <br>
Is Build with ....


# Turtlebot

The Turtlebot part of the software is build using ROS2 nodes which are written in Python and consists of two main modules:

* **MQTT Module** ([mqtt_bridge](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/tree/main/TurtleBot/dev_ws/mqtt_bridge))<br>
The MQTT module establishes a MQTT connection with the broker using [mqtt_bridge](https://github.com/groove-x/mqtt_bridge) and de/encode messages using [vda5050_msgs](https://github.com/ipa320/vda5050_msgs).

* **Worker Module**  ([worker_node](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/tree/main/TurtleBot/dev_ws/worker_node)) <br>
The worker module fulfills incoming orders and sends position and status updates back to the FMS.


![Block drawio](https://user-images.githubusercontent.com/66016784/180813926-471eda8f-7ffa-4e4a-ac08-8a859a0cf4d6.png)

The project consists of two main components, the Fleet Management System (FMS) running on a Raspberry Pi and the Turtlebot Control System running directly on the robots. 
The two systems are interconnected by a wifi which is powered by OpenWRT and communicate which each other over MQTT by using VDA5050 messages.

# Fleet Management

The Fleet Management System is built as a web application and is divided into a frontend and a backend.

## Backend 

The Fleet Management backend coordinates a fleet of up to five turtlebots by:
* Receiving driving requests from a user
* Planning global routes from station A to B
* Avoiding collisions between two robots 
* Sending order updates to the turtlebots 
* Scheduling turtlebots to fulfill tasks and recharge
* Keeping track of the turtlebots positions and current state

The Fleet Management backend is completely written in Python3. All the additional used python packages are listed in the [requirements.txt](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/requirements.txt).

The most important modules are:
* **Main** ([main.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/main.py)) <br>
Starting point of the whole Fleet Management. Reads in the config file, creates the graph using [vmap_importer](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/vmap_importer.py), creates the AGVs based on the config and starts all the threads.

* **Webserver** ([webserver.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/webserver.py)) <br>
Starts the webserver and receive and executes requests from the frontend. Uses [Flask](https://flask.palletsprojects.com/en/2.1.x/) for building the webserver.

* **MQTT** ([mqtt.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/mqtt.py)) <br> 
Establishes the MQTT connection with the broker, receives and handles incoming VDA5050 packets and sends outgoing ones. Uses [Paho MQTT](https://www.eclipse.org/paho/) for building up the MQTT connection.

* **Worker** ([worker.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/worker.py))<br>
Distributes pending orders to the AGVs and provides functions to get the needed informations for the UI.

* **Graph** ([TurtleGraph.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/models/TurtleGraph.py)) <br>
Provides the structure for the driving course and all the required functions which are related to that.

* **Order** ([Order.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/models/Order.py)) <br>
Provides the structure for a driving order and does the main part of avoiding collisions between different orders.

* **AGV** ([AGV.py](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/FleetMgmnt/models/AGV.py)) <br>
Provides the structure for an AGV and handles the correct execution of the orders assigned to the AGVs.

## Frontend

The Fleet Management frontend displays the driving course with the locations of the different AGVs and their routes to drive. Also it shows two tables. One with all the Orders and associated informations and one with all the AGVs and their statuses. <br>
Also the Frontend gives the user the options to create an order for an AGV and to cancel orders.

The Frontend is build with HTML and JavaScript. It also uses [Vue.js](https://vuejs.org) as a framework, [Bootstrap](https://getbootstrap.com) for a good looking UI and [Chart.js](https://www.chartjs.org) for the graph.


# Turtlebot

The Turtlebot part of the software is build using ROS2 nodes which are written in Python and consists of two main modules:

* **MQTT Module** ([mqtt_bridge](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/tree/main/TurtleBot/dev_ws/mqtt_bridge))<br>
The MQTT module establishes a MQTT connection with the broker using [mqtt_bridge](https://github.com/groove-x/mqtt_bridge) and de/encode messages using [vda5050_msgs](https://github.com/ipa320/vda5050_msgs).

* **Worker Module**  ([worker_node](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/tree/main/TurtleBot/dev_ws/worker_node)) <br>
The worker module fulfills incoming orders and sends position and status updates back to the FMS.


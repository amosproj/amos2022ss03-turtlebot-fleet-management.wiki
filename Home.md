# Build/deploy documentation

## Fleet management software

Requirement: Linux distribution such as Ubuntu with python3 including pip preinstalled

1. Clone repo

    git clone https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management
2. Install dependencies

    cd amos2022ss03/FleetMgmnt

    pip3 install -r /requirements.txt
3. Run tests
 
    python3 test.py
4. Start fleet management

    python3 main.py
    
    open 127.0.0.1:8080 in browser
## Turtlebot

Requirement: Turtlebot with ROS2 preinstalled

1. Connect

    ssh username@IP (sick@192.168.0.102 for turtlebot 2 in our case)
2. Clone repo again
3. Replace our ROS module

    rm -rf dev_ws/src/worker_node

    cp -r amos2022ss03/TurtleBot/dev_ws/worker_node dev_ws/src
4. Build ROS packages
    
    colcon build --cmake-args " -DROS_VERSION=2" --event-handlers console_direct+ --symlink-install 

    Wait a few minutes, it's faster on subsequent calls but we wanted to show the complete build process from a clean state.
5. Start our ROS node

    source install/setup.bash
    sh src/worker_node/launch/amos.launch.sh

A full walkthrough of this step can be seen in our build process video https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/Deliverables/sprint-05/build-process-video.mkv.

# User documentation

## Fleet management software
![Fleet_management_frontend](https://user-images.githubusercontent.com/92729241/172390627-136cfba1-492a-4561-a7ae-71f69ff26c6a.png)

The fleet management software fronend can be accessed by the user in a browser at 127.0.0.1:8080. The map shows the available stations like pick_up or storage and the paths between them. The user can specify a source and destination through two drop down menus and generate an order to the Turtlebot with the green button. The path to be driven is visualized in red.

## Turtlebot
The map of the room created with the Sick Map Engineering Tool (SMET) must be loaded into Sick LiDAR-LOC. Furthermore the initial position of the robot in the room has to be set. For legal reasons, these instructions can be found on the Sick extranet https://extranet.sick.com/ instead of in this public Github repo. 

# Design documentation

The software consists of two components, the fleet management software and the turtlebot control software.

![Block drawio](https://user-images.githubusercontent.com/92729241/172575315-6a446f7f-347f-421e-923d-1e7bfe096d65.png)

The fleet management backend coordinates a fleet of up to five turtlebots by:
* receiving requests from a user from the fleet managment frontend already shown before
* planning global routes from station A to B
* sending global routes to turtlebots
* scheduling turtlebots to fulfill tasks and recharge
* keeping track where the turtlebots are and what their current state is

It consists of five modules:
* vmap ingress module reads vmap file created with Sick SMET and converts it to a graph
* graph contains classes for graph storage and traversal
* VDA5050 creates VDA5050 JSON strings from Python dicts, reads VDA5050 packets to dict
* webserver receives and executes web requests from the frontend
* mqtt establishes MQTT connection with broker. Receives VDA5050 packets and forwards them to worker module. Sends outgoing VDA5050 packets
* worker fulfills requests, plans and manages everything

The turtlebot control software fullfils orders by:
* determining the direction of the next node and turning the robot in the right direction
* driving straight between nodes

It consists of two modules:
* mqtt establishes MQTT connection with broker using [mqtt_bridge](https://github.com/groove-x/mqtt_bridge) and de/encode msgs using [vda5050_msgs](https://github.com/ipa320/vda5050_msgs)
* worker fulfills orders as described before

![Block drawio](https://user-images.githubusercontent.com/92729241/172575315-6a446f7f-347f-421e-923d-1e7bfe096d65.png)

The project consists of two main components, the Fleet Management System and the Turtlebot Control System.

# Fleet Management

The fleet management system is built as a web application and consists of a frontend and backend.

## Backend 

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

## Frontend

The fleet management frontend displays ... and gives ... options. <br>
Is Build with ....


# Turtlebot Control Software

The turtlebot control software fullfils orders by:
* determining the direction of the next node and turning the robot in the right direction
* driving straight between nodes

It consists of two modules:
* mqtt establishes MQTT connection with broker using [mqtt_bridge](https://github.com/groove-x/mqtt_bridge) and de/encode msgs using [vda5050_msgs](https://github.com/ipa320/vda5050_msgs)
* worker fulfills orders as described before

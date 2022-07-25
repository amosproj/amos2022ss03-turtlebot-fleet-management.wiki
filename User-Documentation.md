# Fleet Management

![Capture1](https://user-images.githubusercontent.com/93055603/180780969-25c11072-5017-413b-9cf6-34f7ea3a8fac.JPG)


The Fleet Management fronend can be accessed by the user in the browser at [127.0.0.1:8080](http://127.0.0.1:8080). The map shows the driving course with the available stations like "pick_up" or "dropoff".

## Order Creation
To create an order, click on the "Create order" button.

![Create order](https://user-images.githubusercontent.com/93055603/180779824-337a8cc0-4d72-4066-9a2c-51037a21c91a.JPG)

The user can specify a source (From Station), destination (From Destination) through two drop down menus and enter the AGV number. The order will be generated once the user clicks on the "Create order" button. The path to be driven is highlighted.


## Orders Table
Once an order has been created, it is listed in the Orders Table.

1. The ID (Update) consists of two ID's. ID refers to the order id that uniquely identifies an order. Update refers to the update id in the particular order.
2. AGV is the serial number of the assigned AGV.
3. Type refers to Order Type being either "Normal" nor "Relocation".
4. Status can show 4 different messages. When an order has just been created & it's not under execution yet, it will show as "Created". Once the order has started to execute, it will show as "Active", "Completed" once it's finished and "Cancelled", if a user stops order by pressing the "Cancel" button.
5. Start -> End shows the path that for the order that was selected during order creation.
6. Route provides information about the Base and Horizon of the order path.
7. Resend button allows a user to resend the order.
8. Cancel button will terminate the current order.

## AGVs Table
All the AGVs are listed in the AGVs Table

1. AGV ID is the unique serial number of the AGV.
2. If the worker node is running on Turtlebot, the Connection Status shows "Connected" otherwise it would show "Offline". 
3. Battery Status shows the battery percentage dynamically.
4. If the Turtlebot is not powered in and is driving, "Charging Status" will show "Discharging". When it's plugged in, it will show "Charging".
5. Velocity shows the current velocity of Turtlebot.


![Capture 3JPG](https://user-images.githubusercontent.com/93055603/180784124-5461b9e8-cbe1-440d-aa24-5adc181feb93.JPG)


# Turtlebot
The map of the room created with the Sick Map Engineering Tool (SMET) must be loaded into Sick LiDAR-LOC. Furthermore the initial position of the robot in the room has to be set. For legal reasons, these instructions can be found on the Sick extranet https://extranet.sick.com/ instead of in this public repository. 
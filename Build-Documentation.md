# Fleet Management Software

Requirement: Linux distribution such as Ubuntu with python3 including pip preinstalled

### 1. Clone Repository
```
git clone https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management
```
and navigate to the fleet management folder
```
cd amos2022ss03-turtlebot-fleet-management/FleetMgmnt
```

### 2. Install Dependencies

```
pip3 install -r requirements.txt
```

### 3. Run Unit-Tests
 
```
python3 test.py
```
    
### 4. Start Fleet Management
``` 
python3 main.py 
```
Now you can open 127.0.0.1:8080 in your browser.


# Turtlebot

Requirement: Turtlebot with ROS2 preinstalled

### 1. Connect to Turtlebot via SSH
```
ssh username@IP
```
(In our case: `sick@192.168.0.10x` with x is 1 or 2 based on the turtlebot you want to use)

### 2. Clone Repository again
```
git clone https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management
```

### 3. Replace our ROS module
```
rm -rf dev_ws/src/worker_node
```
```
cp -r amos2022ss03-turtlebot-fleet-management/TurtleBot/dev_ws/worker_node dev_ws/src
```

### 4. Build ROS packages
```
colcon build --cmake-args " -DROS_VERSION=2" --event-handlers console_direct+ --symlink-install 
```
Wait a few minutes, it's faster on subsequent calls but we wanted to show the complete build process from a clean state.

### 5. Start our ROS node
```
source install/setup.bash
```
```
sh src/worker_node/launch/amos.launch.sh
```

# Tutorial
A full walkthrough of this documentation can be seen in our [build process video](https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management/blob/main/Deliverables/sprint-05/build-process-video.mkv).
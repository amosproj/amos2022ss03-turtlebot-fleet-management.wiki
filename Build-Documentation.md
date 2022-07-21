# Fleet Management Software

You can run the fleet management system with either Python or Docker. <br>
After following these steps, you can access the Fleet Management over [127.0.0.1:8080](http://127.0.0.1:8080) in your browser.

### 1. Clone Repository
```
git clone https://github.com/amosproj/amos2022ss03-turtlebot-fleet-management
```
and navigate to the fleet management folder
```
cd amos2022ss03-turtlebot-fleet-management/FleetMgmnt
```

## Using Python
Requirement: Python3 including pip installed

### 2. Install required Dependencies

```
pip3 install -r requirements.txt
```
    
### 3. Run the main File
``` 
python3 main.py 
```

## Using Docker
Requirement: Docker installed

### 2. Create and start the Docker Container
```
docker compose up
```


# Turtlebot

Requirement: Turtlebot with ROS2 installed

### 1. Connect to Turtlebot via SSH
```
ssh username@IP
```
(In our case: `sick@192.168.0.10x` with x is 1 or 2 based on the turtlebot you want to use)

### 2. Clone Repository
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
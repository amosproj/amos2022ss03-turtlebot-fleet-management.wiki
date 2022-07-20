## Fleet Management Software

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
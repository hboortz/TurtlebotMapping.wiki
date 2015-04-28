###Starting the TurtleBot
First, the basic system must be launched. This will start the backend and begin publishing data to the relevant topics: 
`roslaunch turtlebot_bringup minimal.launch`

####Keyboard Teleop  
Keyboard teleop which can be used for moving the TurtleBot around in order to collect map data can be started with:  
`roslaunch turtlebot_teleop keyboard.launch`  

####Kinect data:  
In order to start just the Kinect data, launch the OpenNI drivers.  
`roslaunch openni_launch openni.launch`  

####Gmapping demo:  
The collection of map data can be run with:  
`roslaunch turtlebot_navigation gmapping_demo.launch`  
In order to view the map generation in realtime, launch rviz:  
`roslaunch turtlebot_rviz_launchers view_navigation.launch`  
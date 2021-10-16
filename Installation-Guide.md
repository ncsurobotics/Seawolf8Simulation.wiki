# Installing Unity
## Manual UnityHub option
* Download & Run [UnityHub](https://unity3d.com/get-unity/download)
* Activate a Personal license for Unity
* Download the latest version of Unity 
* Create an Empty Project and launch the Editor
* Close the editor and return to UnityHub
## Importing the project
* Run `git clone https://github.com/ncsurobotics/Seawolf8Simulation` in a directory of your choice
* `git submodule update --init --recursive` in the newly cloned repository
* Now in the project view in UnityHub "add" an existing project, and select that cloned repo
* It will tell you that this project is using an old version of Unity, you have two options
    * Download the older version of Unity which is an option give in the prompt after you click on the old project HIGHLY RECOMMENDED OPTION
    * Upgrade the project by clicking the drop down menu next to the project name and selecting your currently installed Unity version
* The project will now launch, go the top of your screen and hit the Robotics tab and click ROS Settings
* Change the ROS IP address to be your computers IP, if you don't know what that is you can do `hostname -I` on Linux to get it
## Getting the ROS project ready for simulation
* This assumes you have already installed the Seawolf 8 ROS software stack on your computer
* In the `src` directory of your seawolf catkin workspace, do `git clone https://github.com/Unity-Technologies/ROS-TCP-Endpoint`
* Go to the top level of your workspace and run `catkin_make` and `source devel/setup.bash`
* Go back to the Unity Editor and run the project
* Go to your terminal where you sourced setup.bash and run `roslaunch wolf_bringup simulate_mission.launch`
* You should now see the robot moving around!
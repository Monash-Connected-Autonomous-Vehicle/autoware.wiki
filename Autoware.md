# Autoware 
## Docker Installation
The easiest way to install Autoware is through their [Docker Installation](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation-devel/).

Autoware is currently installed on:
* The Beast
* The Beauty

## Running
Run the simulator first. Then:

`rocker --nvidia --x11 --user --volume $HOME/autoware --volume $HOME/autoware_map -- ghcr.io/autowarefoundation/autoware-universe:latest-cuda`

`cd ~/autoware && source install/setup.bash`

`ros2 launch autoware_launch e2e_simulator.launch.xml vehicle_model:=sample_vehicle sensor_model:=awsim_sensor_kit map_path:=/home/mcav/autoware_map/`

Make sure:
* The launch file is correct for the simulator you are running. 
* the map directory is correct

# Simulators
## AWSIM
### [Quick Start Demo](https://tier4.github.io/AWSIM/GettingStarted/QuickStartDemo/)
The Beauty has AWSIM installed with the Quick Start Demo.

`cd AWSIM`

`./AWSIM_Demo_x86`

### [Unity Project](https://tier4.github.io/AWSIM/GettingStarted/SetupUnityProject/)
The Beast has AWSIM installed with the Unity Project. This allows for more customized development rather than the Quick Start demo.

To run:
`~/Unity/Hub/Editor/2021.1.7f1/Editor/Unity -projectPath .` with the `projectPath` is the location of the `AWSIM` directory.
Then, press play.
Make sure to not source ROS2 first!

## CARLA
WIP. See this [issue](https://github.com/orgs/Monash-Connected-Autonomous-Vehicle/projects/8/views/15?pane=issue&itemId=44231187).

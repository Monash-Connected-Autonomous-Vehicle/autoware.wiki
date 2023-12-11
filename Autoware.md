# Docker Installation
The easiest way to install Autoware is through their [Docker Installation](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation-devel/).

Autoware is currently installed on:
* The Beast
* The Beauty

# Running Autoware inside Simulation
## Run the simulator first:
### AWSIM
[**Quick Start Demo**](https://tier4.github.io/AWSIM/GettingStarted/QuickStartDemo/)

The Beauty has AWSIM installed with the Quick Start Demo.

`cd awsim`

`./AWSIM_Demo.x86_64`

[**Unity Project**](https://tier4.github.io/AWSIM/GettingStarted/SetupUnityProject/)

The Beast has AWSIM installed with the Unity Project. This allows for more customized development rather than the Quick Start demo.

To run:
`~/Unity/Hub/Editor/2021.1.7f1/Editor/Unity -projectPath ~/AWSIM`
Make sure to not source ROS2 first!

### CARLA
WIP. See this [issue](https://github.com/orgs/Monash-Connected-Autonomous-Vehicle/projects/8/views/15?pane=issue&itemId=44231187).

***

## Now, run Autoware.

**_Enter the docker container (skip this if you are on The Beast)_**

`rocker --nvidia --x11 --user --volume $HOME/autoware --volume <map_path> -- ghcr.io/autowarefoundation/autoware-universe:latest-cuda`

Note: 
* `<map_path>` will vary depending on what map you are trying to load and what simulator you are trying to use. For instance, if you are using AWSIM, then `<map_path>` will be `$HOME/maps/awsim_map`. The `<map_path>` directory should contain a .osm and .pcd file.


Once inside the docker container, you should see a `~/autoware` directory and a directory for the map which you mounted.

>[!Note]
>For The Beast, remember to source ROS only in the terminal that you are running Autoware on \
>`source /opt/ros/humble/setup.bash`

_**After that, source the workspace:**_

`cd ~/autoware && source install/setup.bash`

_**Run Autoware:**_

`ros2 launch autoware_launch <launch_file> vehicle_model:=<vehicle_model> sensor_model:=<sensor_model> map_path:=<map_path>`

Parameters
------

| arg                | values                                    | default           | description                                |
|--------------------|-------------------------------------------|-------------------|--------------------------------------------|
| launch_file        | {autoware.launch.xml,e2e_simulator.launch.xml, logging_simulator.launch.xml, planning_simulator.launch.xml, pointcloud_container.launch.py}                            | autoware.launch.xml            | The launch file to launch.                  |
| vehicle_model         | {sample_vehicle}                        | sample_vehicle              | The vehicle model to use.                           |
| sensor_model    | {sample_sensor_kit, awsim_sensor_kit} | sample_sensor_kit | The suite of sensors to use.                        |
| map_path | {$HOME/maps/autoware_map, $HOME/maps/awsim_map}                             | null             | The _absolute_ path to the map you want to use. |

# Troubleshooting

**There is no map visible in RVIZ??**

This is most likely because the map directory is invalid. Make sure that `<map_path>` points to an absolute directory which contains a .osm file (vector map) and a .pcd file (pointcloud map).

**I am getting errors with ROS2 and missing dependencies??**

This is probably because you are trying to run autoware outside of the docker container. Make sure to first complete this step:
`rocker --nvidia --x11 --user --volume $HOME/autoware --volume <map_path> -- ghcr.io/autowarefoundation/autoware-universe:latest-cuda`


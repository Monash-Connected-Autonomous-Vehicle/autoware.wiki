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
`~/Unity/Hub/Editor/2021.1.7f1/Editor/Unity -projectPath .` with the `projectPath` is the location of the `AWSIM` directory.
Then, press play.
Make sure to not source ROS2 first!

### CARLA
WIP. See this [issue](https://github.com/orgs/Monash-Connected-Autonomous-Vehicle/projects/8/views/15?pane=issue&itemId=44231187).

***

## Now, run Autoware.

**_Enter the docker container_**

`rocker --nvidia --x11 --user --volume $HOME/autoware --volume <map_path> -- ghcr.io/autowarefoundation/autoware-universe:latest-cuda`

Note: 
* `<map_path>` will vary depending on what map you are trying to load and what simulator you are trying to use. For instance, if you are using AWSIM, then `<map_path>` will be `$HOME/maps/awsim_map`. The `<map_path>` directory should contain a .osm and .pcd file.


Once inside the docker container, you should see a `~/autoware` directory and a directory for the map which you mounted.

_**Source the workspace:**_

`cd ~/autoware && source install/setup.bash`

_**Run Autoware:**_

`ros2 launch autoware_launch <launch_file> vehicle_model:=<vehicle_model> sensor_model:=<sensor_model> map_path:=<map_path>`

Parameters
------

| arg                | values                                    | default           | description                                |
|--------------------|-------------------------------------------|-------------------|--------------------------------------------|
| launch_file        | {autoware.launch.xml,e2e_simulator.launch.xml, logging_simulator.launch.xml}                            | env200            | The vehicle under control                  |
| sd_gps_imu         | {oxts, peak, none}                        | oxts              | The GPS/IMU used                           |
| sd_speed_source    | {vehicle_can_speed, imu_speed, ndt_speed} | vehicle_can_speed | Input vehicle speed                        |
| sd_simulation_mode | {true, false}                             | false             | Use on the car or on the Gazebo simulation |


Note: 
* `<launch_file>` will vary depending on what simulator you are using. For instance, if you using AWSIM, `<launch_file>` will be `e2e_simulator.launch.xml`.
* `<map_path>` will vary depending on what map you are trying to use and what the path is. As of 05-12-23 on the Beast using AWSIM, `<map_path>` should be `/home/mcav/maps/awsim_map`.
* `<vehicle_model>` will vary depending on what vehicle setup you are trying to use. Default is `sample_vehicle`.
* `<sensor_model>` will vary depending on what sensor kit you are trying to use. For AWSIM, use `awsim_sensor_kit`.

# Troubleshooting

**There is no map visible in RVIZ??**

This is most likely because the map directory is invalid. Make sure that `<map_path>` points to an absolute directory which contains a .osm file (vector map) and a .pcd file (pointcloud map).

**I am getting errors with ROS2 and missing dependencies??**

This is probably because you are trying to run autoware outside of the docker container. Make sure to first complete this step:
`rocker --nvidia --x11 --user --volume $HOME/autoware --volume <map_path> -- ghcr.io/autowarefoundation/autoware-universe:latest-cuda`


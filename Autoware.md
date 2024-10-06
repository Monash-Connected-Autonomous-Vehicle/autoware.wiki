# Docker Installation
The easiest way to install Autoware is through their [Docker Installation](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation-devel/).

Autoware is currently installed on:
* The Beast
* The Beauty
* Twizy's Alienware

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

Based on this [tutorial](https://autoware.org/running-multiple-autoware-powered-vehicles-in-carla-using-zenoh/)

**How to set up CARLA-Autoware Zenoh Bridge**

If you haven't already, install both docker and rocker

`$ sudo apt install docker.io python3-rocker`

You will also need to download CARLA. The version used in this tutorial is 0.9.13, but using the latest should have too much problem so far (Post an issue if you find any)

Once you have installed CARLA, clone the code from Github

`$ git clone https://github.com/evshary/autoware_carla_launch.git -b humble`

`$ cd autoware_carla_launch`

For the build process, there are two parts. One is our bridge, and the other is Autoware packages. You can run them on different machines, but in this tutorial I will show you how to run it all on host (aka your own pc).

Let’s build the bridge first. You’ll be in the container after running `run-bridge-docker.sh`. It might take some time to download the docker image for the first time (It takes REALLY long). Create a terminal, and navigate to `autoware_carla_launch` if you haven't yet.

`$ ./container/run-bridge-docker.sh`

`# Inside the container`

`$ cd autoware_carla_launch`

`$ source env.sh`

`$ make prepare_bridge`

`$ make build_bridge`

In another terminal, navigate to `autoware_carla_launch`, and then build the autoware packages. You’ll be in the container after running `run-autoware-docker.sh`. It might take some time to download the docker image for the first time (Seeing a pattern here? HELP).

`$ ./container/run-autoware-docker.sh`

`# Inside the container`

`$ cd autoware_carla_launch`

`$ source env.sh`

`$ make prepare_autoware`

`$ make build_autoware`

**How to run Zenoh**

Once you've already built both the bridge and autoware dockers, we can run this either with one "player" or two (usually you can only have one present, but the people behind Zenoh made it so that they can run multiple). Let's just assume for now we want two vehicles.

If you want to run CARLA without the GUI (probably might save your pc some strain on running a lot of graphical stuff), you can run this command to create a "headless" CARLA container.

`docker run  -p 2000-2002:2000-2002  --cpuset-cpus="0-5"  --runtime=nvidia  --gpus 'all,"capabilities=graphics,utility,display,video,compute"'  -e DISPLAY=$DISPLAY  -v /tmp/.X11-unix:/tmp/.X11-unix  -it  carlasim/carla  ./CarlaUE4.sh -opengl $1 -RenderOffScreen -quality-level=Epic`

**NOTE:** If the CARLA-Autoware setup is being run on The Beast, for THE LOVE OF GOD please don't make any new CARLA docker containers UNLESS you have some custom setup or version you want to work with. There is already one that you can spot in Visual Studio Code. Just head find this docker icon:
<img width="22" alt="image" src="https://github.com/Monash-Connected-Autonomous-Vehicle/autoware/assets/47382093/4f8143fa-976d-46a4-8b8f-1f7d64203880"> and then right click on the container named "headless_chicken_epic" and click Start.

Once you have CARLA running, open a new terminal (this assumes you closed the ones from setup or coming back and running it again).

`$ cd autoware_carla_launch`

`$ ./container/run-bridge-docker.sh`

`# Inside the container`

`$ cd autoware_carla_launch`

`$ source env.sh`

`$ ./script/run-bridge-two-vehicles.sh`

or if you want one vehicle only

`$ ./script/run-bridge.sh`

In a second and third new terminal, we'll run two different Autoware agents, or "players" in those. We’ve already set the environmental variables ROS_LOCALHOST_ONLY so they will not conflict with each other. Note that you’ll be in the container after running `run-autoware-docker.sh`. While running `./script/run-autoware.sh`, you need to add the vehicle name (“v1” in this case) and the IP address of host 1 for Zenoh to connect.

**Note**:In regards to the host1_IP, you can find this by typing in `hostname -I`. Once you do, you will see two IP addresses, one being your pc's IP and the other the CARLA docker IP. Likely it'll be 172.16.0.1 or something similar, so replace that into `<host1_IP>`.

In a new terminal:

`# First vehicle v1`

`$ cd autoware_carla_launch`

`$ ./container/run-autoware-docker.sh`

`# Inside the container`

`$ cd autoware_carla_launch`

`$ source env.sh`

`$ ./script/run-autoware.sh v1 <host1_IP>`

In another new terminal:

`# First vehicle v2`

`$ cd autoware_carla_launch`

`$ ./container/run-autoware-docker.sh`

`# Inside the container`

`$ cd autoware_carla_launch`

`$ source env.sh`

`$ ./script/run-autoware.sh v2 <host1_IP>`

The end result is that you should see two RViz windows pop up for each vehicle or "player" that you can control.

![image](https://github.com/Monash-Connected-Autonomous-Vehicle/autoware/assets/47382093/0bc8b5f7-c04d-43aa-9a3b-20be791da298)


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


# Docker Installation
We have a working docker setup to build Autoware. Autoware can then be run from outside or within the docker container.
It is currently set up on the Beast. See this [issue](https://github.com/orgs/Monash-Connected-Autonomous-Vehicle/projects/8/views/13?pane=issue&itemId=39596743).

To set it up on another computer follow these [instructions](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation-devel/).

# Running Autoware with Simulators
## AWSIM
Follow [these](https://tier4.github.io/AWSIM/GettingStarted/QuickStartDemo/#start-the-demo) steps for installing and launching AWSIM.

### Running Autoware
`cd ~/autoware && source install/setup.bash
ros2 launch autoware_launch e2e_simulator.launch.xml vehicle_model:=sample_vehicle sensor_model:=awsim_sensor_kit map_path:=/home/mcav/autoware_map/`

(the e2e_simulator.launch.xml file is specifically for AWSIM)

## CARLA
Still a work in progress. See this [issue](https://github.com/orgs/Monash-Connected-Autonomous-Vehicle/projects/8/views/15?pane=issue&itemId=44231187).

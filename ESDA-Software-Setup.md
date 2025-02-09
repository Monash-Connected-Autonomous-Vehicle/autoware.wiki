# Zed2i Camera
## ROS2 Setup
If you haven't already, make a workspace with a src folder (or tbh any folder that is designated as the source folder)

`mkdir -p ~/ros2_ws/src/`

Navigate to the source folder

`cd ~/ros2_ws/src/`

Clone the Zed2i ROS2 Package (The --recurse-submodules command essentially just clones repos that are dependencies for the package)

`git clone --recurse-submodules https://github.com/stereolabs/zed-ros2-wrapper.git`

`cd ..`

'sudo apt update`

Install the required dependencies (Different thing this time)

`rosdep install --from-paths src --ignore-src -r -y`

Build the packages in the workspace

`colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release`

Setup the environment variables by adding them into your bashrc, which makes sure a new terminal has it sourced when opened

`echo source $(pwd)/install/local_setup.bash >> ~/.bashrc`

`source ~/.bashrc`

## Running Zed ROS2 Node

In order to run the node, we run the following command `ros2 launch zed_wrapper zed_camera.launch.py camera_model:=<camera model>`. For our case, since we use the Zed2i Camera, we replace <camera model> with Zed2i as so:

`ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i`

## References
Instructions based off this [tutorial](https://www.stereolabs.com/docs/ros2)

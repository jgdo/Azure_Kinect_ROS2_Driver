# Azure Kinect ROS 2 Driver (Lyrical)

> **Note:** This repository is a fork of [microsoft/Azure_Kinect_ROS_Driver](https://github.com/microsoft/Azure_Kinect_ROS_Driver) (from the archived `humble` branch), ported to **ROS 2 Lyrical** on **Ubuntu 26.04** (`lyrical` branch).

This project is a ROS 2 node which publishes sensor data from the [Azure Kinect Developer Kit](https://azure.microsoft.com/en-us/services/kinect-dk/) to the [Robot Operating System (ROS 2)](https://www.ros.org/). Developers working with ROS 2 can use this node to connect an Azure Kinect Developer Kit to an existing ROS 2 workspace.

This repository uses the [Azure Kinect Sensor SDK](https://github.com/microsoft/Azure-Kinect-Sensor-SDK) (`libk4a1.4`) to communicate with the Azure Kinect DK.

## Porting Changes (ROS 2 Lyrical / Ubuntu 26.04)

- Updated `CMakeLists.txt` to C++17, CMake 4 compatibility (`CMAKE_POLICY_VERSION_MINIMUM 3.5` for `libk4a1.4-dev` targets), and modern `target_link_libraries` targets (replacing the removed `ament_target_dependencies`).
- Migrated deprecated/removed `.h` headers to `.hpp` (`cv_bridge/cv_bridge.hpp`, `tf2/LinearMath/*.hpp`, `tf2/convert.hpp`, `tf2_ros/static_transform_broadcaster.hpp`).
- Updated `image_transport::ImageTransport` construction to use `image_transport::RequiredInterfaces(*this)` and replaced deprecated `rclcpp::spin_some` with `SingleThreadedExecutor::spin_some`.
- Declared missing `depth_unit` and `tf_prefix` node parameters, guarded thread joins and device-open failures, and ensured `driver.launch.py` flushes the generated URDF file before reading it.

## Features

This ROS 2 node outputs a variety of sensor data, including:

- A `PointCloud2`, optionally colored using the color camera
- Raw color, depth, and infrared `Image` streams with `CameraInfo` calibration messages
- Rectified depth images in the color camera resolution (`depth_to_rgb`)
- Rectified color images in the depth camera resolution (`rgb_to_depth`)
- The IMU sensor stream (`imu`)
- A TF2 tree representing the extrinsic calibration of the camera

The camera is configurable via ROS 2 parameters in launch files or on the command line.

However, this node does ***not*** expose all sensor data from the Azure Kinect Developer Kit hardware. It does not provide access to:

- Microphone array

For more information about how to run and configure the node, see the [usage guide](docs/usage.md).

## Building

The Azure Kinect ROS 2 Driver uses `colcon` to build. For full SDK installation, udev setup, and build instructions on Ubuntu 26.04 / ROS 2 Lyrical, see the [building guide](docs/building.md).

## License

[MIT License](LICENSE)

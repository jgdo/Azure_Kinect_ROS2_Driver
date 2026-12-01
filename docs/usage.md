# Azure Kinect ROS 2 Driver Usage

The Azure Kinect ROS 2 Driver node exposes Azure Kinect DK sensor streams to ROS 2.

## Setup and Building

Please see the [building guide](building.md).

## Running the Driver

Source ROS 2 Lyrical and your workspace, then launch the driver:

```bash
source /opt/ros/lyrical/setup.bash
source ~/colcon_ws/install/setup.bash
ros2 launch azure_kinect_ros_driver driver.launch.py
```

You can override launch arguments on the command line, for example:

```bash
ros2 launch azure_kinect_ros_driver driver.launch.py \
  fps:=15 depth_mode:=NFOV_UNBINNED color_resolution:=720P
```

> **Running over SSH:** The Azure Kinect depth engine requires a local OpenGL 4.4+ GLX context. If launching over SSH, set `DISPLAY` and `XAUTHORITY` to the local desktop display (see [Troubleshooting](building.md#troubleshooting)).

### Visualization in RViz2

In another terminal:

```bash
source /opt/ros/lyrical/setup.bash
rviz2
```

Once RViz2 launches, change **Fixed Frame** to `camera_base` (or `camera_body`) and add the topics published by the driver (such as `/rgb/image_raw`, `/depth/image_raw`, `/points2`, and `TF`).

### Parameters

The Azure Kinect ROS 2 Driver node accepts the following ROS 2 parameters (configurable via launch arguments or `--ros-args -p name:=value`):

- `sensor_sn` (`string`, default `""`): Serial number of the Azure Kinect DK to open. If empty, the first detected sensor is selected.
- `depth_enabled` (`bool`, default `true`): Enable or disable the depth camera.
- `depth_unit` (`string`, default `"16UC1"`): Depth image encoding. Valid options are `"16UC1"` (16-bit unsigned integer in millimeters) or `"32FC1"` (32-bit float in meters).
- `depth_mode` (`string`, default `"NFOV_UNBINNED"` in node, `"WFOV_UNBINNED"` in `driver.launch.py`): Depth camera operating mode. Valid options: `"NFOV_2X2BINNED"`, `"NFOV_UNBINNED"`, `"WFOV_2X2BINNED"`, `"WFOV_UNBINNED"`, `"PASSIVE_IR"`.
- `color_enabled` (`bool`, default `false` in node, `true` in `driver.launch.py`): Enable or disable the color camera.
- `color_format` (`string`, default `"bgra"`): Color image format. Valid options: `"bgra"`, `"jpeg"`.
- `color_resolution` (`string`, default `"720P"` in node, `"1536P"` in `driver.launch.py`): Color camera resolution. Valid options: `"720P"`, `"1080P"`, `"1440P"`, `"1536P"`, `"2160P"`, `"3072P"`.
- `fps` (`int`, default `5`): Frame rate for both cameras. Valid options: `5`, `15`, `30`. Note that some resolutions/depth modes do not support 30 FPS (e.g. `WFOV_UNBINNED` and `3072P` are limited to 15 FPS).
- `point_cloud` (`bool`, default `true`): Generate a `sensor_msgs/msg/PointCloud2` from depth data. Requires `depth_enabled:=true` and cannot be used with `depth_mode:=PASSIVE_IR`.
- `rgb_point_cloud` (`bool`, default `false` in node, `true` in `driver.launch.py`): Colorize the point cloud using the color camera. Requires `point_cloud:=true`, `color_enabled:=true`, and `color_format:=bgra`.
- `point_cloud_in_depth_frame` (`bool`, default `true` in node, `false` in `driver.launch.py`): Render the RGB point cloud in the depth frame (`true`) or RGB frame (`false`).
- `tf_prefix` (`string`, default `""`): Prefix prepended to TF frame IDs.
- `recording_file` (`string`, default `""`): Absolute path to a `.mkv` recording file to play back instead of opening a live device.
- `recording_loop_enabled` (`bool`, default `false`): Rewind the recording file to the beginning at EOF.
- `body_tracking_enabled` (`bool`, default `false`): Publish body tracking markers (requires building with the Azure Kinect Body Tracking SDK).
- `body_tracking_smoothing_factor` (`float`, default `0.0`): Temporal smoothing factor between `0.0` (none) and `1.0` (maximum).
- `rescale_ir_to_mono8` (`bool`, default `false`): Rescale the 16-bit IR image to `mono8`.
- `ir_mono8_scaling_factor` (`float`, default `1.0`): Scaling factor applied when `rescale_ir_to_mono8` is `true` (use `0.5`–`1.0` with active illumination, `10.0` for `PASSIVE_IR`).
- `imu_rate_target` (`int`, default `0`): Desired IMU publish rate in Hz (`0` = full sensor rate, ~1.6 kHz).
- `wired_sync_mode` (`int`, default `0`): External sync mode (`0`: standalone/off, `1`: master, `2`: subordinate).
- `subordinate_delay_off_master_usec` (`int`, default `0`): Delay subordinate camera off master camera in microseconds (recommended minimum `160`).

#### Parameter Restrictions

- `rgb_point_cloud:=true` requires `depth_enabled:=true`, `color_enabled:=true`, `point_cloud:=true`, and `color_format:=bgra`.
- Incompatible combinations of `depth_mode`, `color_resolution`, and `fps` will cause the Azure Kinect Sensor SDK to throw an exception and exit.
- Enabling `rgb_point_cloud` restricts the point cloud to the overlapping field-of-view between the depth and color cameras.
- `recording_file` requires an absolute path.

## Topics

The node publishes the following topics (image topics are published via `image_transport`, so compressed transports are also available):

- `points2` (`sensor_msgs/msg/PointCloud2`): Point cloud generated from depth data (colorized if `rgb_point_cloud:=true`).
- `rgb/image_raw` (`sensor_msgs/msg/Image`): Raw color camera image in `bgra8` format (when `color_format:=bgra`), or `rgb/image_raw/compressed` (`sensor_msgs/msg/CompressedImage`) when `color_format:=jpeg`.
- `rgb/camera_info` (`sensor_msgs/msg/CameraInfo`): Color camera calibration (`rational_polynomial` distortion model).
- `depth/image_raw` (`sensor_msgs/msg/Image`): Raw depth camera image (`16UC1` in millimeters by default, or `32FC1` in meters when `depth_unit:=32FC1`).
- `depth/camera_info` (`sensor_msgs/msg/CameraInfo`): Depth camera calibration (`rational_polynomial` distortion model).
- `depth_to_rgb/image_raw` (`sensor_msgs/msg/Image`): Depth image transformed into the color camera frame and resolution.
- `depth_to_rgb/camera_info` (`sensor_msgs/msg/CameraInfo`): Camera info for `depth_to_rgb/image_raw`.
- `rgb_to_depth/image_raw` (`sensor_msgs/msg/Image`): Color image transformed into the depth camera frame and resolution.
- `rgb_to_depth/camera_info` (`sensor_msgs/msg/CameraInfo`): Camera info for `rgb_to_depth/image_raw`.
- `ir/image_raw` (`sensor_msgs/msg/Image`): Raw infrared image (`mono16` by default, or `mono8` when `rescale_ir_to_mono8:=true`).
- `ir/camera_info` (`sensor_msgs/msg/CameraInfo`): Infrared camera calibration (matches depth camera intrinsics).
- `imu` (`sensor_msgs/msg/Imu`): Intrinsics-corrected IMU stream.
- `body_tracking_data` (`visualization_msgs/msg/MarkerArray`): Body tracking skeleton joint markers (when built and enabled with body tracking SDK).
- `body_index_map/image_raw` (`sensor_msgs/msg/Image`): Body segmentation index map (`mono8`, background = `255`).

## Azure Kinect DK Calibration

The node decodes the factory calibration from the device and publishes:

- **TF2 (`/tf_static`):** Relative transforms between `camera_base`, `depth_camera_link`, `rgb_camera_link`, and `imu_link`.
- **`CameraInfo`:** Intrinsics and distortion parameters for both the depth/IR and RGB cameras, compatible with `image_proc` and `depth_image_proc`.

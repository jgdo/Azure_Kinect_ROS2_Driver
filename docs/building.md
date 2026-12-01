# Building the Azure Kinect ROS 2 Driver (ROS 2 Lyrical)

## Prerequisites

Before building `azure_kinect_ros_driver`, install the following dependencies:

- **Ubuntu 26.04 (Resolute)** with **ROS 2 Lyrical**
- **Azure Kinect Sensor SDK (`libk4a1.4`, `libk4a1.4-dev`)**

### 1. ROS 2 Lyrical Dependencies

Follow the [ROS 2 Lyrical installation instructions](https://docs.ros.org/en/lyrical/Installation.html) and install the required ROS 2 packages:

```bash
sudo apt update
sudo apt install -y \
  ros-lyrical-angles \
  ros-lyrical-cv-bridge \
  ros-lyrical-geometry-msgs \
  ros-lyrical-image-transport \
  ros-lyrical-joint-state-publisher \
  ros-lyrical-robot-state-publisher \
  ros-lyrical-sensor-msgs \
  ros-lyrical-std-msgs \
  ros-lyrical-tf2 \
  ros-lyrical-tf2-geometry-msgs \
  ros-lyrical-tf2-ros \
  ros-lyrical-visualization-msgs \
  ros-lyrical-xacro
```

### 2. Azure Kinect Sensor SDK (Ubuntu 26.04)

Microsoft only published Ubuntu 18.04 `.deb` packages for the Azure Kinect Sensor SDK (`1.4.1`), which includes the proprietary `libdepthengine.so.2.0` binary. Those `.deb` packages still install cleanly on Ubuntu 26.04 (together with `libsoundio1` if you also want `k4a-tools` such as `k4aviewer` and `k4arecorder`):

```bash
mkdir -p /tmp/azure_kinect_debs && cd /tmp/azure_kinect_debs

curl -fLO https://packages.microsoft.com/ubuntu/18.04/prod/pool/main/libk/libk4a1.4/libk4a1.4_1.4.1_amd64.deb
curl -fLO https://packages.microsoft.com/ubuntu/18.04/prod/pool/main/libk/libk4a1.4-dev/libk4a1.4-dev_1.4.1_amd64.deb
curl -fLO https://packages.microsoft.com/ubuntu/18.04/prod/pool/main/k/k4a-tools/k4a-tools_1.4.1_amd64.deb
curl -fLO http://ftp.de.debian.org/debian/pool/main/libs/libsoundio/libsoundio1_1.1.0-1_amd64.deb
curl -fLO https://raw.githubusercontent.com/microsoft/Azure-Kinect-Sensor-SDK/develop/scripts/99-k4a.rules

# Install SDK packages (accepting the Microsoft EULA)
sudo ACCEPT_EULA=Y apt-get install -y \
  ./libsoundio1_1.1.0-1_amd64.deb \
  ./libk4a1.4_1.4.1_amd64.deb \
  ./libk4a1.4-dev_1.4.1_amd64.deb \
  ./k4a-tools_1.4.1_amd64.deb

# Install udev rules to access the device without root
sudo cp 99-k4a.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and replug the Azure Kinect DK after installing the udev rules so permissions take effect. Ensure the camera is connected to a **USB 3.0+ (SuperSpeed)** port using a USB 3 cable and its external power supply.

#### Alternate SDK Installation (`ext/sdk`)

Instead of installing the SDK system-wide, you can place the extracted SDK files (including `libdepthengine.so.*`) into `./ext/sdk` inside this package with `bin/`, `include/`, and `lib/` subdirectories.

## Compiling

Clone the `lyrical` branch into your ROS 2 workspace's `src/` folder and build with `colcon`:

```bash
cd ~/colcon_ws/src
git clone -b lyrical git@github.com:jgdo/Azure_Kinect_ROS2_Driver.git

cd ~/colcon_ws
source /opt/ros/lyrical/setup.bash
colcon build --packages-select azure_kinect_ros_driver
source install/setup.bash
```

> Note: You may need `colcon build --packages-select azure_kinect_ros_driver --cmake-clean-cache` if you change where the K4A SDK is installed.

## Troubleshooting

- **USB speed / device not streaming:** Run `lsusb -t` and verify the Azure Kinect DK is enumerated at `5000M` (USB 3.0 SuperSpeed) with `045e:097a` (Generic Superspeed Hub). If it only shows `480M` (`045e:097b`), switch to a USB 3.0 port or USB 3 data cable.
- **USB permissions:** Run `ls -la /dev/bus/usb/<bus>/<dev>` for the `045e:097*` devices and confirm they are `crw-rw-rw-` (`plugdev`). Replug the camera if rules were just installed.
- **OpenGL 4.4 context error (`error code: 207`):** `libdepthengine.so.2.0` requires a local OpenGL 4.4+ GLX context. Running over SSH with X11 forwarding (`DISPLAY=localhost:...`) or without `DISPLAY` will fail to initialize the depth/transform engine. Run from a local desktop session, or over SSH point `DISPLAY` and `XAUTHORITY` to the local display:
  ```bash
  DISPLAY=:0 XAUTHORITY=$(ls /run/user/$(id -u)/.mutter-Xwaylandauth.* | head -n 1) \
    ros2 launch azure_kinect_ros_driver driver.launch.py
  ```
- **Graphics drivers:** If `k4aviewer` fails to display streams locally, check `glxinfo -B` to verify OpenGL 4.4+ support and update your graphics drivers if needed.

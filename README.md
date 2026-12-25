<div align="center">
  <h1>QRB ROS Interfaces</h1>
  <p align="center">
  </p>
  <p>ROS interfaces for Qualcomm robotics platforms</p>

  <a href="https://ubuntu.com/download/qualcomm-iot" target="_blank"><img src="https://img.shields.io/badge/Qualcomm%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Qualcomm Ubuntu"></a>
  <a href="https://docs.ros.org/en/jazzy/" target="_blank"><img src="https://img.shields.io/badge/ROS%20Jazzy-1c428a?style=for-the-badge&logo=ros&logoColor=white" alt="Jazzy"></a>

</div>

> [!NOTE]
> This repository is currently migrating to ROS 2 Lyrical. Documentation may still reference Jazzy, and some features may not be fully supported yet.

---

## Overview

`qrb_ros_interfaces` is a **collection of ROS 2 interface packages** designed to define and consolidate **custom message, service, and action types** specifically tailored for robust communication within the `QRB ROS` ecosystem. This collection serves as a **centralized repository** for all QRB ROS related communication interfaces, ensuring standardization and consistency across various QRB ROS nodes.

Each package within this collection provides specific interface definitions crucial for enabling seamless interoperability and efficient data exchange between components interacting with QRB hardware or software.

## 🔎 Table of Contents
- [Overview](#overview)
- [🔎 Table of Contents](#-table-of-contents)
- [📦 Custom Interface Definitions](#-custom-interface-definitions)
- [🎙 Audio service interfaces 3.0.0](#-audio-service-interfaces-300)
- [🎯 Supported Targets](#-supported-targets)
- [✨ Installation](#-installation)
  - [  Prerequisites](#--prerequisites)
  - [Add Qualcomm IOT PPA repository](#add-qualcomm-iot-ppa-repository)
  - [Install qrb\_ros\_interfaces packages](#install-qrb_ros_interfaces-packages)
- [🚀 Usage](#-usage)
- [👨‍💻 Build from Source](#-build-from-source)
  - [Prerequisites](#prerequisites)
  - [Dependencies](#dependencies)
  - [Build Steps](#build-steps)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

## 📦 Custom Interface Definitions
The following table lists the interface packages currently included in this collection:

| Interface Package Name | Status          |Description                       | Interface Types (Contains) |
|------------------------| ----------------|----------------------------------|-----------------------------|
| `qrb_ros_amr_msgs` | **Active** | QRB AMR ROS msg                       | message, service, action |
| `qrb_ros_audio_service_msgs` | **Active** | QRB ROS Audio Service MSGS  | message, service         |
| `qrb_ros_navigation_msgs` | **Active** | QRB Navigation ROS msg         | message, service         |
| `qrb_ros_robot_base_msgs` | **Active** | QRB ROS robot base msgs        | message, service         |
| `qrb_ros_sensor_service_msgs` |  **Deprecated** | QRB ROS Sensor Service Interfaces | message, service  |
| `qrb_ros_slam_msgs` | **Active** | Messages ROS Package for QRB SLAM Service call | message, service |
| `qrb_ros_system_monitor_msgs`  | **Active** | System monitor interfaces | message, service         |
| `qrb_ros_tensor_list_msgs` | **Active** | Msgs for model inference      | message                  |
| `qrb_ros_vision_msgs` | **Active** | Messages for computer vision pipelines | message              |

## 🎙 Audio service interfaces 3.0.0

> [!IMPORTANT]
> The 3.0.0 interface update is currently under review. It changes ROS type
> hashes, so an audio service and all of its clients must use the same version
> of `qrb_ros_audio_service_msgs`.

The 3.0.0 update adds capture timing, stream diagnostics, per-stream capture
overrides, and typed VAD output needed by the audio service processing path.
`AudioInfo.msg` is unchanged.

| Interface | 3.0.0 change |
| --- | --- |
| `srv/AudioRequest` | Adds `need_timestamp`, `device`, and `fragment_duration_ms` to create requests; adds `error_code` and `error_message` to responses. |
| `msg/AudioData` | Adds `std_msgs/Header`, a per-stream `sequence`, and `FLAG_DROPPED`, `FLAG_SILENCE`, and `FLAG_BYPASSED` metadata. |
| `msg/AudioVadState` | New typed VAD result containing the matching PCM header, stream handle, sequence, and speech decision. |
| `msg/AudioStreamStatus` | New stream state and fault event report with the effective device and transfer/drop counters. |

### Compatibility and upgrade notes

- Existing source code that accesses fields by name can normally keep its old
  behavior: new request fields default to false, zero, or an empty string.
  Callers should still rebuild against the 3.0.0 definitions.
- The wire format is not compatible with 2.x. A 2.x binary cannot exchange the
  changed request or message types with a 3.0.0 binary. Upgrade the service and
  all clients together; old rosbag data must be replayed with its original type
  definitions or migrated.
- The VAD topic remains `<topic_name><vad_topic_suffix>`, but its type changes
  from the interim `std_msgs/Bool` output to `AudioVadState` once the service
  adopts this interface version.
- Consumers must ignore unknown flag bits, status states/events, and error-code
  strings so later compatible additions do not break them.

`AudioData.header.stamp` is the capture time of the first sample in the chunk.
When timestamps are disabled or unavailable it is zero. `AudioData.sequence`
starts at zero for each stream and increments for every published chunk;
transport loss appears as a sequence gap, while loss inside the service is
reported with `FLAG_DROPPED`. `AudioVadState` copies the corresponding header
and sequence so applications can pair VAD and PCM without relying only on topic
arrival order.

`AudioRequest.error_code` is intended for program logic; clients must treat an
unknown non-empty value as `internal_error`. `error_message` is for diagnostics
and must not be parsed. `AudioStreamStatus` is designed for the node-relative
`audio_stream_status` topic, shared by all streams and distinguished by
`stream_handle`.

Companion implementation: [qrb_ros_audio_service PR #1](https://github.com/dustyheart/qrb_ros_audio_service/pull/1).
That service PR must migrate from its interim timestamp and VAD fields before
the two PRs form a buildable 3.0.0 integration baseline.


## 🎯 Supported Targets

<table >
  <tr>
    <th>Development Hardware</th>
    <td>Qualcomm Dragonwing™ IQ-9075 EVK</td>
  </tr>
  <tr>
    <th>Hardware Overview</th>
    <th><a href="https://www.qualcomm.com/products/internet-of-things/industrial-processors/iq9-series/iq-9075"><img src="https://s7d1.scene7.com/is/image/dmqualcommprod/dragonwing-IQ-9075-EVK?$QC_Responsive$&fmt=png-alpha" width="160"></a></th>
  </tr>
</table>

---

## ✨ Installation
This section details how to install the `qrb_ros_interfaces` packages. Packages are available from the Qualcomm PPA repository where available. For the latest release, consider [building from source](#-build-from-source).

### <a name="prereq"></a>  Prerequisites
- [Install ROS 2 Jazzy](https://docs.ros.org/en/jazzy/index.html)
- [Ubuntu image installation instructions for your target platform](https://ubuntu.com/download/qualcomm-iot)

### Add Qualcomm IOT PPA repository
```shell
sudo add-apt-repository -y ppa:ubuntu-qcom-iot/qcom-ppa
sudo add-apt-repository -y ppa:ubuntu-qcom-iot/qirp
sudo apt update
```

### Install qrb_ros_interfaces packages
Install the qrb_ros_interfaces packages using `sudo apt install <package name>`:

```shell
# Example: Install qrb_ros_tensor_list_msgs package
sudo apt install ros-jazzy-qrb-ros-tensor-list-msgs
```
>**Note:**
>- The exact package names (`ros-<distro>-<package-name>`) are determined during the release process.
>- If you encounter issues finding a package, it might not yet be released as a binary or the repository might not be correctly added. Use `apt search <part_of_package_name>` (e.g., `apt search ros-jazzy-qrb-ros-vision-msgs`) to discover available packages.
>- PPA packages are periodically synced from GitHub releases and may not reflect the latest version. If you need the most recent interfaces, build from source instead.

## 🚀 Usage

```shell
source /opt/ros/jazzy/setup.sh
ros2 interface package qrb_ros_tensor_list_msgs
```
Output:
```shell
qrb_ros_tensor_list_msgs/msg/Tensor
qrb_ros_tensor_list_msgs/msg/TensorList
```

```shell
ros2 interface show qrb_ros_tensor_list_msgs/msg/Tensor
```
>**Note:** The output below reflects the latest source release. If installed from PPA, the output may differ depending on the synced version.

Output:
```shell
# Copyright (c) 2024 Qualcomm Innovation Center, Inc. All rights reserved.
# SPDX-License-Identifier: BSD-3-Clause-Clear

# name of tensor
string name

# type of tensor data
# 0: "uint8"
# 1: "int8"
# 2: "float32"
# 3: "float64"
# 4: "uint16"
# 5: "float16"
# 6: "uint32"
# 7: "uint64"
# 8: "int32"
int32 data_type

# shape of tensor
uint32[] shape

# data buffer
uint8[] data

# DMA-BUF file descriptor that contains tensor bytes. -1 means invalid / not used.
int32 dmabuf_fd

# DMA-BUF size in bytes.
uint32 dmabuf_size

# Optional byte offset within the DMA-BUF for this tensor.
uint64 dmabuf_offset

# pointer to DAM-BUF
uint64 dmabuf_ptr
```

---

## 👨‍💻 Build from Source
This section provides instructions for building the `qrb_ros_interfaces` packages from source. This approach is suitable for developers who want to contribute to the project or customize the packages.

### Prerequisites
>Refer to [Prerequisites](#prereq) section for installation instructions.

#### rosdep installation
`rosdep` is the recommended command-line tool in the ROS ecosystem for idenifying and installing package dependencies required for building or running a package.
```shell
sudo apt install ros-dev-tools
sudo rosdep init
rosdep update
```

### Build Steps

1. Clone the repository:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/qualcomm-qrb-ros/qrb_ros_interfaces.git
```

2. Resolve dependencies
```shell
source /opt/ros/jazzy/setup.sh
cd ~/ros2_ws
rosdep install -i --from-path src --rosdistro jazzy -y
```

3. Build and run
```shell
colcon build
```
Open a new terminal, navigate to ros2_ws, and source the setup files:
```shell
source install/setup.bash
ros2 interface package qrb_ros_tensor_list_msgs
ros2 interface show qrb_ros_tensor_list_msgs/msg/Tensor
```

## 🤝 Contributing

We would love to have you as a part of the QRB ROS community. Whether you are helping us fix bugs, proposing new features, improving our documentation, or spreading the word, please refer to our [contribution guidelines](./CONTRIBUTING.md) and [code of conduct](./CODE_OF_CONDUCT.md).

- Bug report: If you see an error message or encounter failures, please create a [bug report](../../issues)
- Feature Request: If you have an idea or if there is a capability that is missing and would make development easier and more robust, please submit a [feature request](../../issues)


## 📜 License

This project is licensed under the [BSD-3-clause License](https://spdx.org/licenses/BSD-3-Clause.html). See [LICENSE](./LICENSE) for the full license text.

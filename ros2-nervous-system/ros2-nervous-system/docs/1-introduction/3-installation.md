---
title: Installation
---

# Installation

This guide will walk you through the steps to install the ROS2 Nervous System on your machine.

## Prerequisites

- **ROS2 Humble Hawksbill:** You must have a working installation of ROS2 Humble. If you don't, please follow the [official ROS2 Humble installation guide](https://docs.ros.org/en/humble/Installation.html).
- **Colcon:** The ROS2 build tool. It is installed with the `ros-dev-tools` package.
- **Git:** To clone the repository.

## Installation Steps

1.  **Create a Colcon Workspace:**

    If you don't have one already, create a new Colcon workspace:

    ```bash
    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws
    ```

2.  **Clone the Repository:**

    Clone the ROS2 Nervous System repository into your workspace's `src` directory:

    ```bash
    git clone https://github.com/your-github-username/ros2-nervous-system.git src/ros2-nervous-system
    ```
    *(Note: Replace the URL with the actual repository URL)*

3.  **Install Dependencies:**

    Install the dependencies of the packages:

    ```bash
    rosdep install -i --from-path src -y --rosdistro humble
    ```

4.  **Build the Workspace:**

    Build the packages using Colcon:

    ```bash
    colcon build
    ```

5.  **Source the Workspace:**

    Source your workspace to make the packages available in your environment:

    ```bash
    source install/setup.bash
    ```

After these steps, you should have a working installation of the ROS2 Nervous System.
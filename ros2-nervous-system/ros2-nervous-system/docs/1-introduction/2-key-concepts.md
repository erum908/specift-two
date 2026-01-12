---
title: Key Concepts
---

# Key Concepts

The ROS2 Nervous System is based on a few key concepts that are important to understand before you start building your application.

## Digital Nervous System

The core analogy of the ROS2 Nervous System is the "digital nervous system". This is a way of thinking about the software architecture of your robot in a way that is analogous to a biological nervous system. It helps to create a system that is:

- **Hierarchical:** Components are organized in a clear hierarchy, from high-level behaviors to low-level drivers.
- **Decentralized:** Each component is responsible for its own function, and communicates with other components through well-defined interfaces.
- **Resilient:** The system is designed to be robust to failures, with mechanisms for error detection and recovery.

## State Management

A key aspect of the ROS2 Nervous System is state management. The state of the robot is represented as a tree of state machines, which allows for a clear and predictable way of managing the robot's behavior.

## Lifecycle Management

The ROS2 Nervous System uses the ROS2 lifecycle management system to control the startup, shutdown, and transitions of your nodes. This ensures that your system starts up and shuts down in a clean and predictable way.
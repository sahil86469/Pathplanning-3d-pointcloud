# Mobile Robot Navigation and Point-Cloud Integration

A ROS 1 simulation workspace combining a mobile-robot description, differential-drive control, mapping and navigation configuration.

This repository builds on the **DelyBot** project referenced in its original documentation. The robot framework and inherited material should not be represented as entirely original work.

## Repository guide

| Folder | Contents |
|---|---|
| [delybot_description](delybot_description/) | Xacro/URDF models, sensor descriptions, Gazebo worlds and launch files |
| [delybot_control](delybot_control/) | Differential-drive, joint-state and EKF configuration |
| [delybot_slam](delybot_slam/) | Gmapping configuration and launch files |
| [delybot_navigation](delybot_navigation/) | AMCL, Move Base, costmaps, DWA/trajectory rollout and waypoint tools |
| [MEDIA](MEDIA/) | Robot and simulation images |

## Workflow

Robot/sensor model → simulated odometry and point clouds → localisation or mapping → navigation goal → drive commands.

Start by reading [the Gazebo launch file](delybot_description/launch/gazebo.launch), then the [navigation launch file](delybot_navigation/launch/delybot_navigation.launch) and [waypoint script](delybot_navigation/scripts/waypoint_spawner.py).

## Environment and setup

The original workflow targets **ROS Noetic, catkin, Gazebo and RViz**. This is a ROS 1 project; ROS 2 launch commands are not interchangeable.

Place the packages in a catkin workspace, resolve their manifest dependencies and build with `catkin_make`. The existing launch entry point is:

```bash
roslaunch delybot_description gazebo.launch
```

This is an entry point found in the repository, not a newly verified working setup. The launch also references packages including `sgm_lidar_clustering`, `point_cloud_assembler`, `feature_based_mapping` and `gazebo_simulator` that are not included here. Provide those dependencies or review the launch configuration first.

## Scope and verification

The repository contains simulation configuration and navigation tools. It does not by itself establish road-ready delivery operation, dynamic-obstacle safety or a measured navigation improvement. No build or simulation was run for this documentation update.

## Attribution

The previous README references [gmeidk/DelyBot](https://github.com/gmeidk/DelyBot). Preserve original copyright and licence terms for reused packages and assets.

## Author

[Sahil Ahamed Shaik](https://github.com/sahil86469) · [Robotics portfolio](https://sahil86469.github.io/)

[Previous README and original media links](README.previous.md) are retained for reference. Historical claims and instructions have not been revalidated.

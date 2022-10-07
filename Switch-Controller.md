To see available controllers that have been loaded, use:
```bash
ros2 control list_controllers
```

If you want to switch to a controller, for example, from `joint_trajectory_controller` to `forward_velocity_controller`, then you can do:
```bash
ros2 control switch_controllers --deactivate joint_trajectory_controller --activate forward_velocity_controller --start
```

To test `forward_velocity_controller`, run:
```bash
ros2 launch ur_cb2_bringup test_forward_velocity_controller.launch.py
```
The velocity cmds are defined in [test_goal_publishers_config.yaml](https://github.com/jhu-bigss/Universal_Robots_CB2_ROS2_Driver/blob/main/ur_cb2_bringup/config/test_goal_publishers_config.yaml) under `publisher_forward_velocity_controller`

To see available controllers that have been loaded, use:
```bash
ros2 control list_controllers
```

If you want to switch to a controller, for example, from `joint_trajectory_controller` to `forward_velocity_controller`, then you can do:
```bash
ros2 control switch_controllers --deactivate joint_trajectory_controller --activate forward_velocity_controller --start
```





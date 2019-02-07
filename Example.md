# Example

To run the example:

```bash
roslaunch asv_joy_gazebo asv_joy_demo_world.launch verbose:=true
```

You should see an world containing two blocks connected by a revolute joint. This world loads the `JoySDLPlugin`, `TeleopTwistJoyPlugin` and a model containing the `LinkJointControllerPlugin`. A joystick can be used to change the position of the joint and move the blocks about.

[[images/asv_joy_demo_world.gif]]
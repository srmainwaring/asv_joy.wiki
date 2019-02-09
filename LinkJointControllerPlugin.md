This is a Gazebo model plugin that controls the movement of
a Link and Joint based upon an `ignition::msgs::CmdVel2D` message.
A pair of PID controllers are used to set either the `velocity`
or `force` for a single link and either the `position`, `velocity` or `force`
for a single joint.

## Usage

Add the SDF for the plugin to the `<model>` element of your Gazebo model:

```xml
<sdf version="1.6">
  <model name="model">

    <!-- Model plugins -->
    <plugin name="link_joint_controller" filename="libLinkJointControllerPlugin.so">
      <input_topic>/cmd_vel</input_topic>
      <link_name>thruster_link</link_name>
      <link_scale>2</link_scale>
      <link_type>velocity</link_type>
      <link_pid>1000 0 10</link_pid>
      <joint_name>thruster_joint</joint_name>
      <joint_scale>0.8</joint_scale>
      <joint_type>position</joint_type>
      <joint_pid>1000 0 10</joint_pid>
    </plugin>

    <!-- Other Model elements... -->

  </model>
</sdf>  
```

## Subscribed Topics

1. `/cmd_vel` ([`ignition::msgs::CmdVel2D`](https://bitbucket.org/ignitionrobotics/ign-msgs))

### Parameters

1. `<input_topic>` (`string`, default: `/cmd_vel`) \
The name of the topic to subscribe to `ignition::msgs::CmdVel2D` messages.

2. `<link_name>` (`string`, default: `link`) \
The name of the link to control.

3. `<link_scale>` (`double`, default: `1`): \
A scale factor to apply to the value of `ignition::mgs::CmdVel2D.velocity` that sets the target motion of the link.

4. `<link_type>` (`string`, default: `velocity`) \
The type of motion or action applied to the link. Options are `velocity` or `force`.

5. `<link_pid>` (`Vector3D`, default: `(1000 0 10)`) \
PID gains (kp, ki, kd) for the link PID controller. Only applied when the motion type is `velocity`.

2. `<joint_name>` (`string`, default: `joint`) \
The name of the joint to control.

3. `<joint_scale>` (`double`, default: `1`): \
A scale factor to apply to the value of `ignition::mgs::CmdVel2D.theta` that sets the target motion of the joint.

4. `<joint_type>` (`string`, default: `position`) \
The type of motion or action applied to the joint. Options are `position`, `velocity` or `force`.

5. `<joint_pid>` (`Vector3D`, default: `(1000 0 10)`) \
PID gains (kp, ki, kd) for the joint PID controller. Only applied when the motion type is `position` or `velocity`.

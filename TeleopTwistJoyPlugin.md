This is a Gazebo world plugin that maps joystick messages into
command messages and publishes them to an Ignition transport topic.
It's behaviour and usage are similar to the ROS [`teleop_twist_joy`](http://wiki.ros.org/teleop_twist_joy)
package on which it is based.

## Usage

Add the SDF for the plugin to the `<world>` element of your world file:

```xml
<sdf version="1.6">
  <world name="world">

    <!-- World plugins -->
    <plugin name="teleop_twist_joy" filename="libTeleopTwistJoyPlugin.so">
      <input_topic>/joy</input_topic>
      <output_topic>/cmd_vel</output_topic>
      <enable_button>10</enable_button>
      <axis_linear>3</axis_linear>
      <scale_linear>1.0</scale_linear>
      <axis_angular>0</axis_angular>
      <scale_angular>1.0</scale_angular>
    </plugin>

    <!-- Other world elements... -->

  </world>
</sdf>  
```

## Subscribed Topics

1. `/joy` ([`ignition::msgs::Joy`](https://bitbucket.org/ignitionrobotics/ign-msgs))

## Published Topics

1. `/cmd_vel` ([`ignition::msgs::CmdVel2D`](https://bitbucket.org/ignitionrobotics/ign-msgs))

### Parameters

1. `<input_topic>` (`string`, default: `/joy`) \
The name of the topic to subscribe to `ignition::msgs::Joy` messages.

2. `<output_topic>` (`string`, default: `/cmd_vel`) \
The name of the topic to which `ignition::msgs::CmdVel2` messages are published.

3. `<enable_button>` (`int`, default: `0`): \
The index of the button that must be held for command messages to be published (deadman switch).

4. `<axis_linear>` (`int`, default: `3`) \
The index of the joystick axis that is used to set the value of `ignition::msgs::CmdVel2D.velocity`.

5. `<scale_linear>` (`double`, default: `1.0`) \
A scale factor to apply to the value of the linear joystick axis (which is in the range -1 to 1).

6. `<axis_angular>` (`int`, default: `0`) \
The index of the joystick axis that is used to set the value of `ignition::msgs::CmdVel2D.theta`.

7. `<scale_angular>` (`double`, default: `1.0`) \
A scale factor to apply to the value of the angular joystick axis (which is in the range -1 to 1).

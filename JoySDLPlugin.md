This is a version of the Gazebo `JoyPlugin` for OSX (it should work on other platforms too).
It registers button presses and joystick movement and has a user configurable
deadzone region, but does not support the 'sticky-button' feature of the Linux
version.

## Usage

Add the SDF for the plugin to the `<world>` element of your world file:

```xml
<sdf version="1.6">
  <world name="world">

    <!-- World plugins -->
    <plugin name="joy" filename="libJoySDLPlugin.so">
      <joy_id>0</joy_id>
      <topic>/joy</topic>
      <rate>50</rate>
      <dead_zone>0.1</dead_zone>
    </plugin>

    <!-- Other world elements... -->

  </world>
</sdf>  
```

## Published Topics

1. `/joy` ([`ignition::msgs::Joy`](https://bitbucket.org/ignitionrobotics/ign-msgs))

## Parameters

1. `<joy_id>` (`int`, default: `0`) \
The joystick identifier.

2. `<output_topic>` (`string`, default: `/joy`) \
The name of the topic to which `ignition::msgs::Joy` are published.

3. `<rate>` (`double`, default: `50.0`): \
The rate in Hz at which joystick messages are published.

4. `<dead_zone>` (`double` between `0` and `0.9`, default: `0.1`) \
The amount by which the joystick has to move to register a value.

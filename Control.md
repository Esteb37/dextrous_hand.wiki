# How do I control the hand?

The `hand_node.py` already has everything you need. Just running it and publishing a /hand_config topic from somewhere else should work.

## If you need to create another topic to control the hand, keep these things in mind

This is the object that interfaces with our fingers, wrist and arm.
```python
from dextrous_hand.Hand import HAND
```

The only way you should ever read and write information to the HAND is through
```python
from dextrous_hand.utils.HandConfig import HandConfig

# This sets the target configuration. THIS DOES NOT APPLY THE MOVEMENT, see below for more info.
HAND.write_target(config)

# This gets the last read position of all the joints. THIS DOES NOT READ FROM THE DYNAMIXELS OR THE ARM, se below for more info.
config = HAND.read_current_config()
```

## How do I actually move to the target positions and read the current positions?

### Motors

This is the object that does the ACTUAL connection to the motors. It is the only one that can communicate with them and only one node at a time should be connected at the same time. Nodes can take turns to communicate with the client if needed.
```python
from dextrous_hand.motors.DynamixelClient import DynamixelClient

"""Inside a node"""
self.motor_bridge = DynamixelClient()`

# This needs to be run only once before trying to send or read data.
self.motor_bridge.connect()

# If you want to move the fingers freely, do
self.motor_bridge.disable_torque()
```

This is what will actually read the positions from the motors and update the HandConfig accordingly
It is quite slow so preferrably do it in another thread.
```python

"""Preferably in a separate thread"""
self.motor_bridge.update_positions()

config = HAND.read_current_config() # Now the positions will be updated
```

To move the motors to a target position, first set the target and then update the bridge
```python
HAND.write_target(config) # Does nothing physically

self.motor_bridge.write_targets() # Actually sends the command
```

## Arm
The arm is controlled through ROS2 topics
```python
self.arm_subscription = self.create_subscription(PoseStamped,'/franka/end_effector_pose',self.arm_config_callback,10)
self.arm_publisher = self.create_publisher(PoseStamped, '/franka/end_effector_pose_cmd', 10)
```
Similarily to the motors, reading and writing to `HAND` will not actually do anything

To write to the Franka, you can do 
```python
self.arm_publisher.publish(HAND.pose_msg())
```

And to update the actual position
```python
def arm_config_callback(self, msg):
        HAND.update_arm_pose(self.msg)
```
Welcome to the dextrous_hand wiki!

# Finger notation

## Finger IDS
Thumb = 0

Index = 1

Middle = 2

Ring = 3

Pinky = 4

## Sending positions to fingers
### Dictionary

```
positions = {

THUMB: [joint_1, joint_2, joint_3],

INDEX: [joint_1, joint_2, joint_3],

MIDDLE: [joint_1, joint_2, joint_3],

RING: [joint_1, joint_2, joint_3],

PINKY: [joint_1, joint_2, joint_3],

}
```

### Matrix
```
positions = [
thumb_joint_1, thumb_joint_2, thumb_joint_3,
index_joint_1, index_joint_2, index_joint_3,
middle_joint_1, middle_joint_2, middle_joint_3,
ring_joint_1, ring_joint_2, ring_joint_3,
pinky_joint_1, pinky_joint_2, pinky_joint_3
]
```
## Subsystems

Any class that is a representation of a moving part of the robot, i.e. any class that has access to motors.

### Joint
Represents a single motor
Takes positional arguements
Sends positional data to controller
* Abduction Joint
* Wrist Joint
* All finger joints

### Finger
Collection of three Joints
* THUMB
* INDEX
* MIDDLE
* RING
* PINKY

### Hand
Interface for controlling all Fingers and the Abduction and Wrist joints


## Singleton Instances

All Subsystem classes should only be instantiated ONCE. This is to ensure there is only one source of communication between the software and the motor controller. Therefore:
```
from dextrous_hand.Finger import Finger, THUMB
new_thumb = Finger(IDS.THUMB)
print(THUMB == new_thumb)
'True'
```

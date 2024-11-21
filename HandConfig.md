# What is HandConfig?
```python
from dextrous_hand.utils.HandConfig import HandConfig
```

HandConfig is the way to read, write and send the configuration of the fingers, wrist and arm in a compact way.

# Creating a HandConfig

Default (Everything at Zero)
```python
config = HandConfig()

# Or

config = HandConfig.default()
```

Custom
```python
config = HandConfig(PINKY = [0.0, 0.0, 0.0],
                    RING=[0.0, 0.0, 0.0],
                    MIDDLE=[0.0, 0.0, 0.0],
                    INDEX=[0.0, 0.0, 0.0],
                    THUMB=[0.0, 0.0, 0.0, 0.0],
                    WRIST=[0.0],
                    POSITION=[0.0, 0.0, 0.0],
                    ORIENTATION=[0.0, 0.0, 0.0])
```

From configs.yaml
```python
config = HandConfig("SPOCK")
```

From a matrix. The vectors in the matrix will be assigned according to [the order of Subsystem IDs](https://github.com/Esteb37/dextrous_hand/blob/1654ea2eacc3539b8fb22c48ddc61255843c3772/dextrous_hand/utils/ids.py#L32C1-L47C1).

The vectors can be of any width but only the first n_joints values will be used.
```python
config = HandConfig.from_matrix(matrix)
```

From a /hand_config topic
```python

def hand_config_callback(self, msg):
     self.config = HandConfig.from_msg(msg)
```

# Sending a HandConfig topic

As easy as

```python
"""Publishing node"""
self.publisher = self.create_publisher(Float32MultiArray, 'hand_config', 10)
...
self.publisher.publish(config.as_msg())
```
```python
"""Receiving node"""
self.subscriber = self.create_subscription(Float32MultiArray, 'hand_config', self.hand_config_callback, 10)
...

def hand_config_callback(self, msg):
    self.config = HandConfig.from_msg(msg)
```

# Reading a HandConfig

After updating the motors and arm positions (see [Control](https://github.com/Esteb37/dextrous_hand/wiki/Control), you can get the current configuration
```python
config = HandConfig.read_current()
```

To read the vector of joint positions, any of these will work
```python
pinky_joints = config.PINKY
pinky_joints = config[ids.SUBSYSTEMS.PINKY]
pinky_joints = config["PINKY"]
pinky_joints = config[0] # Following the order of Subsystem IDs
```

To read a specific joint
```python
pinky_abd = config[ids.JOINTS.PINKY_ABD]
pinky_abd = config[ids.SUBSYSTEMS.PINKY][0] # Following the structure architecture.py
```

To print the info
```python
print(config)
```

# Modifying a HandConfig
The same accesses work for setting values

config.PINKY = pinky_joints 
config[ids.SUBSYSTEMS.PINKY] = pinky_joints 
config["PINKY"] = pinky_joints 
config[0] = pinky_joints  # Following the order of Subsystem IDs

You can also read a single joint through its ID
```python
config[ids.JOINTS.PINKY_ABD] = pinky_abd
```

## WARNING
Do not do this because it will not activate the triangle restriction

```python
config.PINKY[0] = pinky_abd
```

If you do, you will manually have to run afterwards

```python
config.restrict()
```
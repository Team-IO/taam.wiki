# ![Motion Sensor](images/motion_sensor.png) Motion Sensor

Any living entity inside the detection range of the motion sensor will cause it to emit a full strength redstine signal. The sensor can face any direction, but always away from the face it is attached to. When detecting something, the red indicator on the sensor will light up, else it will blink periodically signalling functionality. The sensor will push a block update to all six directly adjacent blocks when the redstone state changes.

The range in which the sensor operates can be adjusted in the config.

Todo: describe behaviour of boundaries when facing up or down, is the sensor block included yes/no.
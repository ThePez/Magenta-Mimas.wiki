### Sensor Hardware
1. sensors used on each peripheral node — IMU (accelerometer + gyroscope) and hall effect sensor\\
2. nRF52840 Sense -> onboard IMU (LSM6DS3)\\
3. what each sensor contributes\\
4. possibly also mention the units and/or tpyes produced by these sensors

### Data Pipeline
1. Describe the end-to-end flow\\
2. Probably just reference the Wireless Coms section here (otherwise we are repeating ourselves)\\
3. data rate requirements — how frequently does Unity need an update to feel responsive to a visitor?

### Sensor Fusion
1. Fusion is needed — two asynchronous streams from separate nodes, raw IMU data is noisy\\
2. How timestamps in each packet are used to align the two data streams before fusion\\
3. Describe the Kalman filter implementation\\
4. What are the outputs from the Kalman?

### Integration with Unity
1. This section will mostly be empty for now, until source code is provided...
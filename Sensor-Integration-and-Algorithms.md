### Sensor Hardware

Each peripheral/mobile node is a Seeed Studio XIAO nRF52840 Sense microcontroller equipped with an onboard **LSM6DS3TR IMU**, providing **three-axis accelerometer** and three-axis gyroscope measurements. Due to the nature of the ship helm, both the accelerometer output and the gyroscope output are considered. Moreover, an **external hall effect sensor (AH1815)** is also connected to each node, counting the number of rotations using an N42 neodymium magnet attached to the helm's base. Together, these two forms of sensing provide complementary information about helm motion and user input. **The IMU captures continuous rotational dynamics** (angular velocity and acceleration), while the hall effect sensor provides discrete, highly reliable rotation-count events.

The accelerometer outputs are used to derive the rotational speed of the helm through the centripetal acceleration experienced. The gyroscope outputs are used to derive the direction of rotation of the helm through the centripetal acceleration experienced. Hall effect pulses serve as an absolute reference, allowing the sensor fusion algorithm to correct accumulated drift in the IMU-derived position estimate over time. All sensors produce data in SI units: accelerometer and gyroscope readings in meters per second squared, and hall effect events as binary pulse counts.

Additionally, the XIAO comes equipped with a built-in battery charging circuit and in-built battery voltage measurement circuit. These can be used to monitor the current state of the mobile nodes (in case one of the nodes needs charging/maintenance), and the data is sent off to the base node for processing. In this case, the measurement units are volts, as processing to find the actual charge percentage is done on the base node.

---

### Data Pipeline

The end-to-end data flow begins at the two peripheral/mobile nodes, each of which wakes from sleep and samples the IMU at 400Hz. The hall effect sensors are connected to a pin interrupt, waking the device from sleep whenever a full rotation is detected. Alongside the battery voltage measurements (which are sampled less frequently), the peripheral node constructs a fixed-length BLE packet, and transmits it to the central node via the Nordic UART Service (NUS). 

The full details of the wireless link, packet format, and connection management are described in the [Wireless Network Communications](https://github.com/ThePez/Magenta-Mimas/wiki/Wireless-Network-Communications) section. At the central node, incoming packets from both peripherals are received asynchronously, time-aligned using per-packet millisecond timestamps, and passed to the sensor fusion pipeline (described below). The fused usage output is then serialised as a JSON packet and forwarded to the museum mini-PC over a wired USB serial connection, where it is logged on the cloud database server via the GUI. Moreover, the fused rotational data specifically can be used to control the system using USB HID as a composite device, allowing for interaction with the Unity project.

To ensure responsivity to a visitor turning the helm, the Unity application requires updates at a sufficient rate. A target output rate of **10 Hz** (one HID output every **100 ms**) has been selected as a balance between responsiveness and the power budget of the peripheral nodes. This rate will be validated by testing with the physical installation.

---

### Sensor Fusion

Sensor fusion is required for two reasons. First, the two peripheral nodes operate independently and transmit asynchronously, so their data streams must be temporally aligned before any joint processing. Second, raw IMU data is inherently noisy, and direct use of accelerometer readings to derive helm position would produce an unstable and jittery visitor experience.

On receipt of a packet from either peripheral, the central node records its millisecond timestamp and buffers it until a corresponding packet from the other node is available. A simple timestamp-based interpolation scheme is used to align the two streams to a common time base before fusion, mitigating the effect of non-simultaneous transmissions.

A signal from the base to trigger the updates from the peripherals was also used.

An Unscented Kalman filter is then applied to the IMU data to produce smooth, low-latency estimates of helm angular position and angular velocity. The filter treats the accelerometer-derived speed as the measurement, allowing for the removal of gaussian noise (both electrical and mechanical) which is experienced by the mobile nodes. The outputs of the Kalman filter — helm angular velocity (degrees per second) — are fused with the pulses recieved from the hall-effect sensors, to ensure that the rate of ticks received by the sensor align to within 10% of the calculated speed. Moreover, the hall-effect's permanent location on the helm are used to find the approximate current angle of the helm.

> State vector, process noise Q and measurement noise R matrices to be determined during firmware testing.

---

### Integration with Unity

The central node delivers the fused helm state to the museum mini-PC as a JSON packet over USB serial at 10 Hz. Each packet contains the current helm angular position, angular velocity, and a timestamp.

A separate JSON packet format is used for battery status notifications from the peripheral nodes, allowing museum staff to monitor node battery levels through the web dashboard without interrupting the primary data stream.

As previously stated, control of the Unity project is expected to be accomplished by setting the base/central node as a USB HID class device - this means that the base can act essentially as a keyboard/gamepad, mimicking arrow keys to move in the virtual environment. Moreover, it is possible to consider rotation sequences on the helm to act similarly to "cheat codes", as an optional extension - e.g. moving the wheel clockwise-anticlockwise-clockwise in rapid succession could trigger an "easter egg".

> Full integration with the Unity application is pending receipt of its source code from the museum. The USB HID device emitting keyboard or gamepad input may not be possible, depending on how the code accepts user input.  In that case, the serial input may be used, if it suits the existing system more easily.
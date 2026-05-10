### Sensor Hardware

Each peripheral/mobile node is a Seeed Studio XIAO nRF52840 Sense microcontroller equipped with an onboard **LSM6DSL IMU**, providing **three-axis accelerometer** and three-axis gyroscope measurements. Due to the nature of the ship helm, only the accelerometer output are considered. Moreover, an **external hall effect sensor (AH1815)** is also connected to each node, counting the number of rotations using an N42 neodymium magnet attached to the helm's base. Together, these two forms of sensing provide complementary information about helm motion and user input. The IMU captures continuous rotational dynamics (angular velocity and acceleration), while the hall effect sensor provides discrete, highly reliable rotation-count events.

The accelerometer outputs are used to derive the rotational speed of the helm through the centripetal acceleration experienced. Hall effect pulses serve as an absolute reference, allowing the sensor fusion algorithm to correct accumulated drift in the IMU-derived position estimate over time. Both sensors produce data in SI units: accelerometer readings in meters per second squared, and hall effect events as binary pulse counts.

> **Placeholder:** Confirm exact LSM6DS3 output ranges and configured ODR once we start testing.

---

### Data Pipeline

The end-to-end data flow begins at the two peripheral nodes, each of which wakes from sleep, samples the IMU and hall effect sensor, constructs a fixed-length BLE packet, and transmits it to the central node via the Nordic UART Service (NUS). The full details of the wireless link, packet format, and connection management are described in the [Wireless Network Communications](#wireless-network-communications) section. At the central node, incoming packets from both peripherals are received asynchronously, time-aligned using per-packet millisecond timestamps, and passed to the sensor fusion pipeline. The fused output is then serialised as a JSON packet and forwarded to the museum mini-PC over a wired USB serial connection, where it is consumed by the Unity front-end application.

To feel responsive to a visitor turning the helm, the Unity application requires updates at a sufficient rate that steering lag is imperceptible. A target output rate of **10 Hz** (one fused packet every **100 ms**) has been selected as a balance between perceived responsiveness and the power budget of the peripheral nodes. This rate will be validated during integration testing with the physical installation, or updated should the front end have different requirements.

---

### Sensor Fusion

Sensor fusion is required for two reasons. First, the two peripheral nodes operate independently and transmit asynchronously, so their data streams must be temporally aligned before any joint processing. Second, raw IMU data is inherently noisy, and direct use of accelerometer readings to derive helm position would produce an unstable and jittery visitor experience.

On receipt of a packet from either peripheral, the central node records its millisecond timestamp and buffers it until a corresponding packet from the other node is available. A simple timestamp-based interpolation scheme is used to align the two streams to a common time base before fusion, mitigating the effect of non-simultaneous transmissions.

> **Placeholder:** We may use a signal from the base to trigger the updates from the peripherals.

A Kalman filter is then applied to the IMU data to produce smooth, low-latency estimates of helm angular position and angular velocity. The filter treats the gyroscope angular rate as the process input and the accelerometer-derived orientation as the measurement, fusing the two to exploit the gyroscope's good short-term dynamic response and the accelerometer's freedom from long-term drift.

The outputs of the Kalman filter — helm angular position (degrees) and angular velocity (degrees per second) — are included in each outbound JSON packet alongside a millisecond timestamp, providing the Unity application with the information needed to drive ship steering and on-screen animations.

> **Placeholder:** State vector, process noise Q and measurement noise R matrices to be determined during firmware testing.

---

### Integration with Unity

The central node delivers fused helm state to the museum mini-PC as a JSON packet over USB serial at 10 Hz. Each packet contains the current helm angular position, angular velocity, and a timestamp.

A separate JSON packet format is used for battery status notifications from the peripheral nodes, allowing museum staff to monitor node battery levels through the web dashboard without interrupting the primary data stream.

> **Placeholder:** Full integration with the Unity application is pending receipt of its source code from the museum. The serial interface may alternatively be implemented as a USB HID device emitting keyboard or gamepad input if that better suits the Unity input system in use.
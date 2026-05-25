## Overview
Bluetooth Low Energy (BLE) was selected as the wireless communication protocol for the Making Waves installation due to its low power consumption, sufficient data throughput for sensor data, and strong support within the Zephyr RTOS ecosystem. Nordic UART Service (NUS) was chosen as the application-layer protocol given the team's existing familiarity with it and its simplicity for streaming small packets of sensor data. NUS provides a straightforward serial-like abstraction over BLE that is well suited to the periodic, low-volume data transmissions required by this system.
 
## Network Topology
The system uses a three-node BLE network consisting of two peripheral nodes and one central node. The two peripheral nodes are Xiao nRF52840 Sense microcontrollers mounted on the ship's helm, each equipped with an onboard IMU (accelerometer) and connected to separate hall effect sensors. These peripherals advertise an NUS service and transmit sensor data to the central node. The central node is a third Xiao nRF52840 acting as a BLE central, responsible for scanning, connecting to, and receiving data from both peripherals simultaneously. The central maintains two concurrent BLE connections, supported by setting the Kconfig option `CONFIG_BT_MAX_CONN=2`. Once processed, the fused sensor data is passed from the central node to the GUI application over a wired serial connection.
 
## Connection Management
To ensure reliable and secure connections within a public museum environment, several deliberate connection management strategies have been implemented.
 
All three nodes are configured with static MAC addresses. By default, the nRF52840 uses Resolvable Private Addresses (RPA), which rotate periodically and would break MAC-based filtering and whitelisting over time. Setting static addresses in Zephyr eliminates this issue, ensuring that MAC filtering and whitelisting remain effective across power cycles and long-term deployment without requiring re-pairing or reconfiguration by museum personnel.
 
With static addresses in place, the central node filters discovered devices by MAC address during the scan phase, ensuring it only attempts to connect to the two known peripheral XIAOs and ignores unrelated BLE devices that may be present in the museum space. Each peripheral node maintains a whitelist containing only the MAC address of the central node, meaning connection requests from any other device are rejected. This prevents unintended or unauthorised connections to the installation.
 
## Packet / Message Protocol
Each peripheral node transmits a fixed-length NUS notification packet upon waking from sleep.
 
### BLE Packet
| Field | Size | Description |
|---|---|---|
| Packet ID | 1 byte | Identifies what packet the XIAO is transmitting |
| Node number | 1 byte | Identifies which sensor node data is being transmitted |
| CRC16 | 2 bytes | A CRC16 checksum to ensure the packet data has not been corrupted |
| BLE data | 24 bytes | A struct which is either IMU data or Battery data (both of which are given below) |
 
### IMU data struct:
| Field | Size | Description |
|---|---|---|
| Timestamp | 8 bytes | Identifies when the sensor was sampled |
| Gyroscope reading | 8 bytes | The current value sampled from the gyroscope (rad / s) |
| Accelerometer reading | 8 bytes | The current value sampled from the accelerometer ( m / s^2) |
 
### Battery data struct:
| Field | Size | Description |
|---|---|---|
| Timestamp | 8 bytes | Identifies when the sensor was sampled |
| Battery Voltage | 8 bytes | The current battery charge (mV) |
| Battery Charge | 4 bytes | The current battery charge as a percentage |
| Padding | 4 bytes | Trailing padding to match IMU data struct size |
 
> Note that both the IMU data struct and the battery data struct are the same size (24 bytes). The battery data struct includes 4 bytes of trailing padding after the `bat_charge` field to achieve this.
 
The sequence of operations for each peripheral is as follows:
1. Block waiting for a sync pulse from the central (semaphore)
2. On receipt, read the latest IMU sample from the message queue (already populated continuously by the 416 Hz data-ready trigger)
3. Construct and transmit a sensor NUS packet to the central
4. If more than 9 seconds have elapsed since the last battery reading, also read battery voltage and transmit a battery packet
5. Return to blocking on the semaphore

The central node receives notifications from either peripheral asynchronously and processes them as they arrive. The central drives the overall transmission rate by sending a periodic sync pulse to both peripheral nodes simultaneously, which triggers each peripheral to transmit its latest buffered IMU reading. Because the two BLE connections may deliver these responses at slightly different times, each packet includes a timestamp so that the sensor fusion algorithm can correctly align data from both nodes before processing. The sync pulse rate defaults to 100 ms (10 Hz) and is adjustable at runtime via UART command — see [Power Considerations](#power-considerations) for discussion of this trade-off.
 
Once the central node has completed sensor fusion, results are forwarded to the museum mini-PC over USB serial as JSON packets. This provides a human-readable, easily parseable format that simplifies integration with the existing GUI application and assists museum personnel with debugging.
 
### JSON Packet
```json
{
    "time": 1779379640, 
    "nodeA": {
        "imu": {
            "timestamp": 1779379639, 
            "gyro_rads": -14, 
            "accel_ms2": 8037
        }, 
        "bat": {
            "timestamp": 1779379635, 
            "bat_mv": 3997, 
            "bat_charge": 80
        }, 
        "connection_status": 1, 
        "id": 0
    }, 
    "nodeB": {
        "imu": {
            "timestamp": 1779379640, 
            "gyro_rads": -12, 
            "accel_ms2": -8248
        }, 
        "bat": {
            "timestamp": 1779379634, 
            "bat_mv": 4017, 
            "bat_charge": 85
        }, 
        "connection_status": 1, 
        "id": 1
    }, 
    "speed": 1245, 
    "direction": -1
}
```

## Downstream Integration
 
### Web Dashboard
The web dashboard will receive the current helm angular velocity in radians per second, as well as the previous measured angular velocity. The angular velocity is determined by combining the angular speed and direction from the helm. From each node the connection status, battery voltage, and battery charge percentage are displayed.
 
## Power Considerations
The two peripheral XIAOs are the power-constrained nodes in this system, mounted on the ship's helm and powered by small rechargeable lithium-ion batteries. The central node is powered via USB from the museum mini-PC and remains active continuously.
 
Each peripheral's power consumption is governed by its connection state. When no central connection is present, the IMU is suspended via Zephyr's device runtime PM API, putting the sensor hardware into a low-power state. The CPU remains in Zephyr's tickless idle between events, waking only to handle BLE advertising intervals. Once a connection is established, the IMU is resumed and runs continuously at 416 Hz, with the CPU returning to tickless idle between incoming sync pulses from the central. Transmission rate is determined entirely by how frequently the central sends sync pulses — the peripheral is purely event-driven and does not run on a local timer.
 
The primary power trade-off is therefore the central's sync pulse rate. A higher rate improves the temporal resolution of the sensor data and the perceived responsiveness of the installation, but increases the radio duty cycle on all three nodes and reduces peripheral battery life. This rate will be tuned empirically during testing to find an acceptable balance for the expected museum session lengths.
 
## Trade-offs & Future Tuning
 
Several design decisions in this system involve trade-offs that may warrant revisiting as the project evolves.
 
**Sync pulse rate** is the primary tuning parameter for balancing power consumption against installation responsiveness. A higher rate delivers more timely sensor data but shortens peripheral battery life. The optimal value will be determined empirically during testing against expected museum session lengths.
 
**NUS vs. a custom GATT profile** was a deliberate choice in favour of simplicity and development speed. A custom profile would allow finer control over notification characteristics and could reduce per-packet overhead, but NUS is sufficient for the low-volume, periodic data this system produces and the team's existing familiarity with it reduces implementation risk.
 
**MAC-based filtering and whitelisting vs. bonding/pairing** was chosen to avoid the complexity of managing bonding state across power cycles in a public museum environment. Static MAC addresses make this approach reliable long-term, at the cost of a less cryptographically robust access control mechanism.
 
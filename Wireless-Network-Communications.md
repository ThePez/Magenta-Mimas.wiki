### Overview
Bluetooth Low Energy (BLE) was selected as the wireless communication protocol for the Making Waves installation due to its low power consumption, sufficient data throughput for sensor data, and strong support within the Zephyr RTOS ecosystem. Nordic UART Service (NUS) was chosen as the application-layer protocol given the team's existing familiarity with it and its simplicity for streaming small packets of sensor data. NUS provides a straightforward serial-like abstraction over BLE that is well suited to the periodic, low-volume data transmissions required by this system.

### Network Topology
The system uses a three-node BLE network consisting of two peripheral nodes and one central node. The two peripheral nodes are Xiao nRF52840 Sense microcontrollers mounted on the ship's helm, each equipped with an onboard IMU (accelerometer) and connected to separate hall effect sensors. These peripherals advertise an NUS service and transmit sensor data to the central node. The central node is a third Xiao nRF52840 acting as a BLE central, responsible for scanning, connecting to, and receiving data from both peripherals simultaneously. The central maintains two concurrent BLE connections, supported by setting the Kconfig option `CONFIG_BT_MAX_CONN=2`. Once processed, the fused sensor data is passed from the central node to the museum's existing GUI application over a wired serial connection.

### Connection Management
To ensure reliable and secure connections within a public museum environment, several deliberate connection management strategies have been implemented. The central node filters discovered devices by MAC address during the scan phase, ensuring it only attempts to connect to the two known peripheral XIAOs and ignores unrelated BLE devices that may be present in the museum space. Each peripheral node maintains a whitelist containing only the MAC address of the central node, meaning connection requests from any other device are rejected. This prevents unintended or unauthorised connections to the installation.

To further improve long-term connection stability, all three nodes are configured with static MAC addresses. By default, the nRF52840 uses Resolvable Private Addresses (RPA), which rotate periodically and would break MAC-based filtering and whitelisting over time. Setting static addresses via `CONFIG_BT_PRIVACY=n` in Zephyr eliminates this issue, ensuring that MAC filtering and whitelisting remain effective across power cycles and long-term deployment without requiring re-pairing or reconfiguration by museum personnel.

### Packet / Message Protocol
Each peripheral node transmits a fixed-length NUS notification packet upon waking from sleep. The packet contains:

| Field | Size | Description |
|---|---|---|
| Node ID | 1 byte | Identifies which peripheral XIAO is transmitting |
| Timestamp | 4 bytes | Milliseconds since boot |
| Accelerometer | 6 bytes | Raw XYZ accelerometer readings (m/s^2) |
| Hall Effect last time | 4 bytes | Timestamp of last hall-effect event |

Moreover, the battery packet is defined as follows:
| Field | Size | Description |
|---|---|---|
| Node ID | 1 byte | Identifies which peripheral XIAO is transmitting |
| Timestamp | 4 bytes | Milliseconds since boot |
| Battery voltage | 2 bytes | Raw battery voltage (mV) |


The sequence of operations for each peripheral is as follows:
1. Wake from sleep
2. Initialise IMU and read accelerometer, gyroscope, and hall effect values
3. Construct and transmit a NUS notification packet to the central
4. Read current battery voltage — if below threshold, transmit a separate battery status NUS packet
5. Return to sleep for a configured interval

The central node receives notifications from either peripheral asynchronously and processes them as they arrive. Because the two peripherals operate independently, each packet includes a timestamp so that the sensor fusion algorithm can correctly align data from both nodes in time before processing.

Once the central node has completed sensor fusion, results are forwarded to the museum mini-PC over USB serial as JSON packets. This provides a human-readable, easily parseable format that simplifies integration with the existing GUI application and assists museum personnel with debugging.

Two JSON packet formats are used:

**Fused sensor data:**
```json
{
  "timestamp": 12345,
  "wheel_position": 0.0,
  "wheel_velocity": 0.0
}
```

**Battery status:**
```json
{
  "timestamp": 12345,
  "node_id": 1,
  "battery_chg": 67
}
```

### Power Considerations
The two peripheral XIAOs are the power-constrained nodes in this system, mounted on the ship's helm and powered by small rechargeable lithium-ion batteries. Between transmissions, each peripheral enters a low-power sleep state, waking only to read sensors and transmit a packet. The sleep interval will be tuned during development to balance responsiveness for museum visitors with battery longevity. The central node is powered via USB from the museum mini-PC and therefore remains in an active scanning and connected state continuously.

### Trade-offs & Future Tuning
The primary trade-off in this design is between the peripheral sleep interval and the perceived responsiveness of the installation — a longer interval conserves power but may introduce noticeable lag when a visitor turns the wheel. This balance will be determined empirically during testing.

Additionally, because the two peripherals transmit asynchronously, there will be occasional misalignment between their data streams at the central node. The timestamp field in each packet is intended to mitigate this, allowing the Kalman filter to interpolate or align readings appropriately. If misalignment proves significant during testing, a periodic sync signal from the central node may be explored.
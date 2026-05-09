# Project Description
Welcome to the Magenta - Mimas Wiki! (Queensland Maritime Museum: Interactive Historical Storytelling Experience)

The Queensland Maritime Museum currently exhibits the stories of four sailors traditionally (i.e. a display of belongings, informational boards, etc.) This has great educational value, but is missing in interactive appeal to teenagers and younger audiences. Hence, the Museum has proposed a project, repurposing a ship's helm as a control, to produce an interactive exhibit with videographic contents. The helm can be used to "control" a ship, allowing for visitors to sail towards these stories and other informational content. By combining physical input with a responsive digital environment, the installation transforms passive viewing into an exploratory experience, making the stories more immersive, engaging, and memorable.

Technically, the installation uses two mobile nodes (Seeed Studio XIAO nRF52840 Sense) mounted on the helm, each equipped with an onboard IMU, to capture rotational motion data. These nodes transmit wirelessly via BLE to a base node, which performs sensor fusion and data filtering to ensure a smooth and responsive experience for visitors. The base node communicates over a wired serial connection with a museum Mini-PC running the Unity front-end application. Usage data is also logged to a web dashboard, allowing museum staff to monitor visitor engagement and allocate resources accordingly.

A possible extension to further deepen visitor immersion is the addition of dynamic audio-visual feedback driven by helm input. For example, aggressive or rapid turns could trigger creaking sound effects and intensified wave animations on screen, while gentle steering produces calmer seas and ambient ocean sounds. This would create a more reactive and physically engaging experience, reinforcing the sensation of actually sailing a ship.

### Equipment Used
* 3x Seeed Studio Xiao BLE (nRF52840) Sense - 2x for Mobile, 1x for Base
* 2x Hall Effect Sensors (AH1815)
* 1x N42 Neodymium Magnet (5mmx1.5mm)
* 2x 2-pin JST-PH jumper for 2x 1100mAh Li-Po battery (For mobile nodes)
* All other equipment provided by Queensland Maritime Museum

# Team Members and Roles
### Jack Cairns - Networking and PC Communication
Jack is responsible for the wireless networking architecture of the installation, including the design and implementation of the BLE network connecting the two peripheral XIAO nodes to the central XIAO node. This encompasses connection management, MAC-based filtering and whitelisting, packet protocol design, synchronisation between nodes and ensuring reliable multi-connection operation under the Zephyr RTOS. Jack is also responsible for the interface between the central node and the museum's mini-PC, which will either operate as a wired serial connection using a JSON communication protocol, or as a USB HID device emitting keyboard input, depending on the requirements of the museum's existing Unity application. Integration with this application remains pending receipt of its source code.

### Eden Mehr - Hardware and full-system integration
Eden is responsible for the hardware and full-system integration, allowing the system to be physically mounted to the helm and to ensure all system components operate seamlessly. This includes designing the circuity to power the system with a power management plan in place to ensure a longer lifespan for the system, as well as ensuring the bulk of the system does not obstruct or diminish user experience. The full-system integration involves transmitting the user input taken from the Networking and PC communication section to the existing Unity application, as well as displaying a range of metrics taken from the system on a user web dashboard. These metrics may include the time a user spends engaging with the system, helm speed, number of rotations for a given time period, connection status between the devices, node battery percentages in line with the power management system, and any such information requested by the Museum. A command prompt interface can also be implemented at the request of the client for basic debugging utilities.

### Muhammed Abdilrahmin - Sensor integration and filtering
Muhammed took on the role of sensor integration and fusion, allowing for visitor interact with the installation. Specifically, accelerometers and hall-effect sensors will be used to calculate the speed of rotation and current position of the helm. Simply, two accelerometers will be used in opposing directions to find the force and hence speed of rotation, and hall-effect sensors to calculate the number of rotations undertaken by the wheel. These values are sent through the network, where Muhammed will implement a Kalman filter on the accelerometer outputs, allowing for smooth interactivity. Furthermore, the hall-effect sensors will be integrated into the algorithm as a "sanity check" to make sure that the values being output by the accelerometer align with the calculated results. All of these are then sent to the integration subsystem where Eden will display them on a web dashboard, for usage statistics.

# Project Management - Timeline
<img alt="Gantt Chart_page-0001" src="https://github.com/user-attachments/assets/daff140a-9664-4ce1-8e3a-b786577e7005" />

# DIKW Pyramid Abstraction
## Data
The system will be collecting several pieces of data. Firstly, from the accelerometers placed on the helm itself, the direction and acceleration of the helm when the user turns it. Additionally, as a "sanity check" hall-effect sensors are used to count the number of helm turns per user session. The node battery percentages will also be collected to monitor the system health, as well as the connection status between the mobile nodes and the base node. This also includes whether the web dashboard is currently connected or not.
## Information
The incoming data will be proceeded and taken through a Kalman filter. This is done to ensure the validity of the data, and to provide a smooth output. The rotations per minute obtained by the accelerators will be compared to the counts taken from the hall-effect sensors, and if the two are in terrible mismatch then the incoming data will be considered as invalid and disregarded. Using the Kalman filter to smooth out only the valid inputs, the current system state can be determined, e.g. ”the wheel is currently at $45^\circ$ and rotating clockwise at $12^\circ$ per second". The node battery percentages and connection status data are also processed to ensure the system remains in normal operation.
## Knowledge
All this information will then be relayed to either the Unity interface or the web dashboard. To the Unity interface the helm movement will be used to "steer" the virtual ship to explore the virtual environment and perform actions such as selecting educational videos, and potentially varying the virtual ship's speed. To the web dashboard, all the analytics will go. This will mostly be used to monitor system health, such as battery health, and to prevent any critical system failures. 
## Wisdom
All this knowledge will be provided to the Museum staff through the easily accessibly web dashboard. This will allow them to determine usage patterns such as how users engage with their platforms and for how long. Knowing which stories visitors engage with most, how long sessions last, and peak usage times, Museums staff can use this knowledge to make more informed resourcing or curatorial decisions about the exhibit increasing user retention and adapting the exhibit to engage with a wider audience, as requested. 

# Deliverables and Key Performance Indicator
1. 
2.
3.
4.
5.

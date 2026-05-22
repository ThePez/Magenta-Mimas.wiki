# Project Description
Welcome to the Magenta - Mimas Wiki! (Queensland Maritime Museum: Interactive Historical Storytelling Experience)

The Queensland Maritime Museum currently exhibits the stories of four sailors traditionally (i.e. a display of belongings, informational boards, etc.) This has great educational value, but is missing in interactive appeal to teenagers and younger audiences. Hence, the Museum has proposed a project, repurposing a ship's helm as a control, to produce an interactive exhibit with videographic contents. The helm can be used to "control" a ship, allowing for visitors to sail towards these stories and other informational content. By combining physical input with a responsive digital environment, the installation transforms passive viewing into an exploratory experience, making the stories more immersive, engaging, and memorable.

Technically, the installation uses two mobile nodes (Seeed Studio XIAO nRF52840 Sense) mounted on the helm, each equipped with an onboard IMU, to capture rotational motion data. These nodes transmit wirelessly via BLE to a base node, which performs sensor fusion and data filtering to ensure a smooth and responsive experience for visitors. The base node communicates over a wired serial connection with a museum Mini-PC running the Unity front-end application. Usage data is also logged to a web dashboard via a GUI, allowing museum staff to monitor visitor engagement and allocate resources accordingly. The GUI additionally allows for the sampling time of the mobile nodes to be adjusted during run-time, and for all components to be time synchronised. 

A possible extension to further deepen visitor immersion is the addition of dynamic audio-visual feedback driven by helm input. For example, aggressive or rapid turns could trigger creaking sound effects and intensified wave animations on screen, while gentle steering produces calmer seas and ambient ocean sounds. This would create a more reactive and physically engaging experience, reinforcing the sensation of actually sailing a ship. Currently the virtual ship's speed depends on the speed of the turning wheel.

# Equipment Used
* 3x Seeed Studio Xiao BLE (nRF52840) Sense - 2x for Mobile, 1x for Base
* 2x 2-pin JST-PH jumper for 2x 1100mAh Li-Po battery (For mobile nodes)
* Wooden wheel for testing
* All other equipment provided by Queensland Maritime Museum, including the mini-PC and projector

# Team Members and Roles
_-- fix at end_
### Jack Cairns - Networking and PC Communication
Jack is responsible for the wireless networking architecture of the installation, including the design and implementation of the BLE network connecting the two peripheral XIAO nodes to the central XIAO node. This encompasses connection management, MAC-based filtering and whitelisting, packet protocol design, synchronisation between nodes and ensuring reliable multi-connection operation under the Zephyr RTOS. Jack is also responsible for the interface between the central node and the museum's mini-PC, which will either operate as a wired serial connection using a JSON communication protocol, or as a USB HID device emitting keyboard input, depending on the requirements of the museum's existing Unity application. Integration with this application remains pending receipt of its source code.

### Eden Mehr - Hardware and full-system integration
Eden is responsible for the hardware and full-system integration, allowing the system to be physically mounted to the helm and to ensure all system components operate seamlessly. This includes designing the circuity to power the system with a power management plan in place to ensure a longer lifespan for the system, as well as ensuring the bulk of the system does not obstruct or diminish user experience. The full-system integration involves transmitting the user input taken from the Networking and PC communication section to the existing Unity application, as well as displaying a range of metrics taken from the system on a user web dashboard. These metrics may include the time a user spends engaging with the system, helm speed, number of rotations for a given time period, connection status between the devices, node battery percentages in line with the power management system, and any such information requested by the Museum. A command prompt interface can also be implemented at the request of the client for basic debugging utilities.

### Muhammed Abdilrahmin - Sensor integration and filtering
Muhammed took on the role of sensor integration and fusion, allowing for visitor interact with the installation. Specifically, accelerometers and hall-effect sensors will be used to calculate the speed of rotation and current position of the helm. Simply, two accelerometers will be used in opposing directions to find the force and hence speed of rotation, and hall-effect sensors to calculate the number of rotations undertaken by the wheel. These values are sent through the network, where Muhammed will implement a Kalman filter on the accelerometer outputs, allowing for smooth interactivity. Furthermore, the hall-effect sensors will be integrated into the algorithm as a "sanity check" to make sure that the values being output by the accelerometer align with the calculated results. All of these are then sent to the integration subsystem where Eden will display them on a web dashboard, for usage statistics.

# Deliverables and Key Performance Indicator
_-- we can update this with things we know we can do once we're finished_
1. Per the power management plan, mobile nodes with a fully charged battery should be able to remain powered with use for at least 10 hours (or 100mA average current), or more than a full business day.
2. As per the Museum's request to help increase public engagement with the exhibit, a month after installation in the Museum, 30 distinct users should interact with the experience, per business day.
3. In order to keep the costs of building and maintaining the system, the overall set-up (excluding the Mini PC + projector) should be limited to a budget of $150 AUD (exluding GST).
4. In order to provide a seamless user experience, the Unity Interface should be updated with user inputs at a rate of at least 10Hz, or as selected by the user, by the end of the project.
5. All devices, sensors included, should be operating at the same time. That is, they are all time synchronised.
5. To provide accurate analytics to the Museum staff, the usage statistics web dashboard data should be updated every 5 seconds, and the battery data every 10 minutes.
6. The accelerometers and gyroscope should be in agreement about the helm's rotational speed at least 90% of the time at project's end.
7. Increasing the helm's speed beyond a set threshold should cause the virtual ship to steer faster. 
8. If the wheel is stationary, the virtual ship should not move.
9. A simple GUI should be able to adjust the sensor sampling time and force a time synchronisation between the devices at the user's desire.

# Project Management - Timeline
![Gantt Chart](https://github.com/user-attachments/assets/daff140a-9664-4ce1-8e3a-b786577e7005)

# DIKW Pyramid Abstraction
<img alt="DIKW drawio" src="https://github.com/user-attachments/assets/5c8014a2-c4f4-49ed-b9bf-314abd671500" />

# System Overview - Diagrams

### Block Diagram
<img alt="Block Diagram drawio" src="https://github.com/user-attachments/assets/f0a6024f-349b-4794-a1c3-5b19bb8e8ce2" />
<img alt="BD2 drawio" src="https://github.com/user-attachments/assets/cfe6cdbf-13c3-46e2-88ee-0654be993582" />

### Flow Charts
| Mobile | Base | PC |
| -------- | -------- | -------- |
| <img alt="Mobile FC" src="https://github.com/user-attachments/assets/be550e2f-9f03-4a22-aaf9-d73e663828c3" /> | <img alt="Base FC" src="https://github.com/user-attachments/assets/8064c507-dfe9-45df-a8cb-38837ef43537" /> | <img alt="PC FC" src="https://github.com/user-attachments/assets/72fc6374-28d8-49d4-95ea-567690bc9b7c" />  |

### History
* Removed reed switches and magnet (2x Miniature Glass Reed Switch (SM1002), 1x N42 Neodymium Magnet (5mmx1.5mm)).
* Added GUI.
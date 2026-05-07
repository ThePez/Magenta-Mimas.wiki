# Project Description
Welcome to the Magenta - Mimas Wiki! (Queensland Maritime Museum: Interactive Historical Storytelling Experience)

The Queensland Maritime Museum currently exhibits the stories of four sailors traditionally (i.e. a display of belongings, informational boards, etc.) This has great educational value, but is missing in interactive appeal to teenagers and younger audiences. Hence, the Museum has proposed a project, repurposing a ship's helm as a control, to produce an interactive exhibit with videographic contents. The helm can be used to "control" a ship, allowing for visitors to sail towards these stories and other informational content. 

To this end, the proposed solution outlines the use of mobile nodes connected to the helm, recording motion data and wirelessly sending it to a base node. This base node is connected to a Mini-PC, which stores the interactive exhibit (modelled using a Unity project). The data from the mobile nodes will implement data filtering and smoothing to ensure a positive experience for all visitors; and usage data will be logged to a web dashboard so that Museum staff can easily view usage information and allocate resources appropriately.

#- Add some extra rubbish here...

# Team Members and Roles
### Jack Cairns — Networking and PC Communication
Jack is responsible for the wireless networking architecture of the installation, including the design and implementation of the BLE network connecting the two peripheral XIAO nodes to the central XIAO node. This encompasses connection management, MAC-based filtering and whitelisting, packet protocol design, synchronisation between nodes and ensuring reliable multi-connection operation under the Zephyr RTOS. Jack is also responsible for the interface between the central node and the museum's mini-PC, which will either operate as a wired serial connection using a JSON communication protocol, or as a USB HID device emitting keyboard input, depending on the requirements of the museum's existing Unity application. Integration with this application remains pending receipt of its source code.

### Eden Mehr - Hardware and full-system integration

### Muhammed Abdilrahmin - Sensor integration and filtering
Muhammed took on the role of sensor integration and fusion, allowing for visitor interact with the installation. Specifically, accelerometers and hall-effect sensors will be used to calculate the speed of rotation and current position of the helm. Simply, two accelerometers will be used in opposing directions to find the force and hence speed of rotation, and hall-effect sensors to calculate the number of rotations undertaken by the wheel. These values are sent through the network, where Muhammed will implement a Kalman filter on the accelerometer outputs, allowing for smooth interactivity. Furthermore, the hall-effect sensors will be integrated into the algorithm as a "sanity check" to make sure that the values being output by the accelerometer align with the calculated results. All of these are then sent to the integration subsystem where Eden will display them on a web dashboard, for usage statistics.

# Project Management - Timeline
Add Gantt chart here....
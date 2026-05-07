\documentclass{article}
\usepackage{graphicx} % Required for inserting images
\usepackage{a4wide}
\usepackage{amsmath}
\allowdisplaybreaks
\usepackage{amssymb}
\usepackage{nicefrac}
\usepackage{enumitem}
\usepackage[breaklinks,plainpages=false,pdfpagelabels]{hyperref}
\hypersetup{colorlinks,citecolor=blue,filecolor=blue,linkcolor=blue,urlcolor=blue}
\usepackage{graphicx}
\setlength\parindent{0pt} % no paragraph indents
\setlength\parskip{6pt} % paragraph vertical spacing
\usepackage{circuitikz} % for circuit diagrams
\usepackage{pgfplots}
\usepackage{tikz}
\usetikzlibrary{positioning,shapes,shadows,arrows,calc}
\DeclareMathOperator{\sinc}{sinc} %sinc
\usepackage[normalem]{ulem} %strike out text using \sout
\usepackage{tabularx}
\usepackage{multirow}
\usepackage{siunitx}
\usepackage{subcaption}
\usepackage{caption}
\usepackage{booktabs}
\usepackage{minted}
\usepackage{matlab-prettifier}
\usepackage{lastpage}
\usepackage{subcaption}
\usepackage{cancel}

\usepackage[top=24mm, bottom=22mm, left=14mm, right=14mm]{geometry}

\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhead[L]{CSSE4011: Advanced Embedded Systems  \space\space\space\space\space\space\space\space\space\space Jack Cairns, Eden Mehr, Muhammed Abdilrahmin}
\fancyhead[R]{Sem 1, 2026}

\cfoot{Page \thepage\ of \pageref{LastPage}}

\begin{document}

% Set up pgfplots
    \pgfplotsset{
    standard/.style={%Axis format configuration
        axis x line=middle,
        axis y line=middle,
        enlarge x limits=0.15,
        enlarge y limits=0.15,
        every axis x label/.style={at={(current axis.right of origin)},anchor=north west},
        every axis y label/.style={at={(current axis.above origin)},anchor=north east},
        every axis plot post/.style={mark options={fill=white}}
        }
    }

\begin{center}
\huge{\textbf{Magenta - Mimas: Queensland Maritime Museum     
}}
\end{center}

\section{Project Description}

This project is made and designed in conjunction with the Maritime Museum, QLD, in order to construct an interactive installation centred around a ship’s wheel positioned in front of a projected display. Museum visitors take on the role of a "sailor", using the wheel to navigate a virtual ship across an ocean environment designed in Unity. As they steer, they are guided toward different stories, discovering each sailor’s journey through interaction. By combining physical input with a responsive digital environment, the installation transforms passive viewing into an exploratory experience. This approach aims to make the stories more immersive, engaging, and memorable for young visitors by allowing them to actively navigate and connect with the narratives. 

// add hardware that we're using along with ideas

// add possible extension ideas -- maybe relate to KPIs

\section{Project Block Diagram}

This should be basically just like the mini-project, but with an additional mobile node. We can probably make it a lot more specific to our project though and include the helm and other such stuff.

\section{DIKW Pyramid Abstraction}

This section is kinda bs imo


\subsection{Data}

I'm guessing that this where we put the type of data we're going to be collecting / using.

\subsection{Information}

It looks like this is how we validate the data.

\subsection{Knowledge}

How can we apply the data / information to the system design / operation.

\subsection{Wisdom}

Why are we doing it the way we are? what sort of metadata can we get out of this?

\section{System Integration}

This the data fusion stuff? -Jack

I'm guessing it's how we're integrating all the systems together, like ble with accel with gui with cmd prompt etc. -Eden

\section{Wireless Network Communications}
\subsection{Overview}
Bluetooth Low Energy (BLE) was selected as the wireless communication protocol for the Making Waves installation due to its low power consumption, sufficient data throughput for sensor data, and strong support within the Zephyr RTOS ecosystem. Nordic UART Service (NUS) was chosen as the application-layer protocol given the team's existing familiarity with it and its simplicity for streaming small packets of sensor data. NUS provides a straightforward serial-like abstraction over BLE that is well suited to the periodic, low-volume data transmissions required by this system.

\subsection{Network Topology}
The system uses a three-node BLE network consisting of two peripheral nodes and one central node. The two peripheral nodes are Xiao nRF52840 Sense microcontrollers mounted on the ship's helm, each equipped with an onboard IMU (accelerometer and gyroscope) and connected to separate hall effect sensors. These peripherals advertise an NUS service and transmit sensor data to the central node. The central node is a third Xiao nRF52840 acting as a BLE central, responsible for scanning, connecting to, and receiving data from both peripherals simultaneously. The central maintains two concurrent BLE connections, which is supported by setting the Kconfig option CONFIG\_BT\_MAX\_CONN=2. Once processed, the fused sensor data is passed from the central node to the museum's existing GUI application over a wired serial connection.

\subsection{Connection Management}
To ensure reliable and secure connections within a public museum environment, several deliberate connection management strategies have been implemented. The central node filters discovered devices by MAC address during the scan phase, ensuring it only attempts to connect to the two known peripheral XIAOs and ignores unrelated BLE devices that may be present in the museum space. Each peripheral node maintains a whitelist containing only the MAC address of the central node, meaning connection requests from any other device are rejected. This prevents unintended or unauthorised connections to the installation.

To further improve long-term connection stability, all three nodes are configured with static MAC addresses. By default, nRF52840 can use random resolve private addresses (RPA), which rotate periodically, which would break MAC-based filtering and whitelisting over time. Setting static addresses via CONFIG\_BT\_PRIVACY=n in Zephyr eliminates this issue, ensuring that the MAC filtering and whitelisting remain effective across power cycles and long-term deployment without requiring re-pairing or reconfiguration by museum personnel.

\subsection{Packet / Message Protocol}
Each peripheral node transmits a fixed-length NUS notification packet upon waking from sleep. The packet contains a node identifier byte to distinguish between the two wheel-mounted XIAOs, a four-byte timestamp representing milliseconds since boot, ACCEL DATA..., GYRO DATA..., HALL EFFECT DATA. This gives a total packet size of XXX bytes.

The sequence of operations for each peripheral is as follows. The node wakes from sleep, initialises the IMU and reads the current accelerometer, gyroscope and hall effect values, constructs the packet, sends a NUS notification to the central, secondly they will read the current battery voltage and if below a threshold send a separate NUS packet to the central node. Lastly the two mobile nodes return to sleep for a configured interval. The central receives notifications from either peripheral asynchronously and processes them as they arrive. Because the two peripherals operate independently and their transmissions will not be perfectly synchronised, each packet includes a timestamp so that the base node's sensor fusion algorithm can correctly align data from both nodes in time before processing. 

Once the central node has received sensor data from both peripherals and completed sensor fusion processing, the results are forwarded to the museum mini-PC over a wired USB serial connection. Data will be transmitted as JSON packets, providing a human-readable and easily parse-able format that simplifies integration with the existing GUI application and assists museum personnel with debugging if required.

Each JSON packet contains the fused wheel position and velocity estimates output by the Kalman filter, along with a timestamp. A separate JSON packet format is used for battery status notifications.

\subsection{Power Considerations}
The two peripheral Xiao's are the power-constrained nodes in this system as they are mounted on the ship's helm and will be powered by small rechargeable Lithium-Ion batteries. BLE's low energy modes make it well suited to this constraint. Between transmissions, each peripheral enters a low-power sleep state, waking only to read sensors and transmit a packet before sleeping again. The specific sleep interval will be tuned during development to balance responsiveness for museum visitors with battery longevity. The central node, by contrast, is connected via USB to the museum mini-PC and therefore operates without significant power constraints, allowing it to remain in an active scanning and connected state continuously.

\subsection{Trade-offs \& Future Tuning}
The primary trade-off in this design is between the sleep interval on the peripheral nodes and the perceived responsiveness of the installation. A longer sleep interval conserves power, but may introduce a noticeable lag between a visitor turning the wheel and the display responding. A shorter interval improves responsiveness but increases power consumption. This balance will be determined empirically during testing with the physical installation. Additionally, because the two peripherals transmit asynchronously, there will be occasional misalignment between their data streams at the base node. The timestamp field in each packet is intended to mitigate this, allowing the Kalman filter implementation to interpolate or align readings appropriately. If timing misalignment proves to be a significant issue during testing, a simple synchronisation mechanism such as a periodic sync signal from the central may be explored.

\section{Zephyr RTOS Advanced Libraries or Advanced Kernel Features}

rbtree for node info\\
JSON descriptors for coms\\
other shit...

\section{Deliverables and Key Performance Indicator}

Power\\
Reliability\\
... other shit

\end{document}

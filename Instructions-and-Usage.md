## Installation
To install the firmware onto the nodes, clone this git repository. Ensure that `west` and `just` are installed and that a Zephyr environment is available on your PATH. To flash the `base` node, run `just build base 0` then flash with `just flash base`. To set up the helm nodes, run `just build helm 0` and `just build helm 1` - the `0` and `1` refer to the node IDs - make sure to `just flash helm` for each node. 
>Use must flash between each build, otherwise the current will override the previous

For the Python GUI, run `pip install -r requirements.txt` in the `pc` folder.

## Usage
Secure the sensor nodes 180° apart from each other, approximately 10cm away from the centre of the wheel, and connect the base node to the mini-PC. To start the virtual environment run the Unity executable. 

To steer the virtual ship, turn the wheel. The faster the wheel turns, the faster the Unity ship moves. To play a video, maintain the crosshairs on the desired video and pause any wheel movement. To exit the video, move the wheel.  

To synchronise time across all devices, run the GUI and press ‘Sync Timestamps’. To update the sampling time of the wheel’s movement, run the GUI, select the desired time (in milliseconds) from the drop-down menu, and press ‘Update Sampling Time’. 

For system information open the Web Dashboard and select the desired auto-refresh time. This will show all available and relevant system information. 

## Photos
<img width="278" height="594" alt="helm cropped" src="https://github.com/user-attachments/assets/142b4467-25d9-43fa-8533-4d48b4323ae7" />

>Prototype of the ship's helm

<img width="845" height="357" alt="gui" src="https://github.com/user-attachments/assets/33949361-1ee5-4c63-be01-562e9bed6603" />

>Example of GUI

<img width="2560" height="720" alt="unity" src="https://github.com/user-attachments/assets/0bdbb389-0b55-4938-b790-82ecf2e8a84d" />

>Example of Unity Interface

<img width="1266" height="655" alt="web dashboard" src="https://github.com/user-attachments/assets/2ccf3e85-109f-4f59-8408-716d8cac5289" />

>Example of Web Dashboard

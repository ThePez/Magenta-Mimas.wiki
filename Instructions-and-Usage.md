## Installation
To install the firmware onto the nodes, clone this git repository. Ensure that `west` and `just` are installed and that a Zephyr environment is available on your PATH. To flash the `base` node, run `just build base 0` then flash with `just flash base`. To set up the helm nodes, run `just build helm 0` and `just build helm 1` - the `0` and `1` refer to the node IDs - make sure to `just flash helm` for each node. 
>Use must flash between each build, otherwise the current will override the previous

For the Python GUI, run `pip install -r requirements.txt` in the `pc` folder.

## Usage
Secure the sensor nodes 180° apart from each other, approximately 10cm away from the centre of the wheel, and connect the base node to the mini-PC. To start the virtual environment run the Unity executable. 

To steer the virtual ship, turn the wheel. The faster the wheel turns, the faster the Unity ship moves. To play a video, maintain the crosshairs on the desired video and pause any wheel movement. To exit the video, move the wheel.  

To synchronise time across all devices, run the GUI and press ‘Sync Timestamps’. To update the sampling time of the wheel’s movement, run the GUI, select the desired time (in milliseconds) from the drop-down menu, and press ‘Update Sampling Time’. 

For system information open the Web Dashboard and select the desired auto-refresh time. This will show all available and relevant system information.  
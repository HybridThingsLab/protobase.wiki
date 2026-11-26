# UR5e - The robot arm
<img align="center" width="100%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/banner_zwei_new.JPG" alt="3D Printer while printing">

## User Manual
We have a [UR5e](https://www.universal-robots.com/products/ur5e/) robot in our lab and check the official [user manual](https://www.universal-robots.com/manuals/EN/HTML/SW5_22/Content/Landingpages/Web/LandingarmUR5e.htm) from Universal Robots.

## Setup Robot

| Step   | Description | Pictures |
|--------|-------------|----------|
|**Step 1** | Release all 4 brakes of the robot platform (turn red gearwheel)|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_one.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_onee.JPG" />
| **Step 2** | Move the robot away from any walls and remove any chairs that might be in the way. <br> Avoid obstacles in general!|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_two.JPG" />
| **Step 3** | Re-engage the four brakes and check again whether the robot platform is still movable or not. It shouldn't be! <br><br> **IMPORTANT:** <br> The black cable from the robot has to point to the tables and chairs <br> Otherwise when controlling via ServoPose, the robot will point to the wall. |![Step 3](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_three_new.JPG) |
| **Step 4** | Connect the controller box of the robot to a power socket.|![Step 4](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_four.JPG) |
| **Step 5** | Grab the teach pendant (= touchscreen) and switch on the robot by pressing the button beside the emergency stop.|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_five.jpg" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fivee.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fiveee.JPG" />
|**Still step 5** :)| Always start in „local mode“ and check if the numbers and letters (91F1…) on the right side of the icon are the same as on the image <br> (they indicate whether the safety settings are correct).| ![Still Step 5 :)](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fiveeee.JPG) |
| **Step 6** | Press „Power off“ (bottom left). | ![Step 4](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_six_bright.JPG) |
| **Step 7** | Press „ON“ to switch on the robot, wait and then press „START“ to activate the robot.|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_seven_bright.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_sevenn_bright.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_sevennn_bright.JPG"/>
| **Step 8** | Go to „Installation > General“ and select „Home“.|![Step 8](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_eight_and_nine.JPG) |
| **Step 9** | ALWAYS start with the robot in ZERO POSITION > press „Zero Position“!|![Step 9](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_ten.JPG) |
| **Step 10**| Hold „Move robot to: Zero Position“ pressed until the robot is in Zero Position <br> (standing in straight position)|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_tenn_bright.JPG" />
| **Step 11** | Press „Continue“.| ![Step 11](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_eleven_bright.JPG) |
| | **When testing something new...**
| **Step 12** | Lower the speed to **20%** with slider on the bottom.| <img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_twelve.JPG" />
| **Step 13** | Switch from „Local“ mode to „Remote“ mode <br> --> now the system is ready to be controlled over ethernet.|![Step 13](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_thirteen.JPG) |
| | **When turning it off...**
| **Step 14** | When you are done, switch back to „Local“ and navigate to „Move“ and press „Home“.| ![Step 14](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fourteen_bright.JPG) |
| **Step 15** | Keep pressing „Move robot to: New Position“ until it is in safe home position.|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fifteen_bright.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fifteenn_bright.JPG" />
| **Step 16** | Press the "Burger menu" and shut down the robot. |![Step 16](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_sixteen_bright.JPG) |
| **Step 17** | Unplug the robot from the power socket, put the teach pendant back to the controller box, release the breaks of the robot platform (as seen in Step 3) and put the robot back to the wall. Apply the brakes again.|![Step 17](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_three.JPG)

# Simulation
## Docker
* install and start Docker Desktop (no account needed): https://docs.docker.com/desktop/
![Docker Screen](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/Docker_Screen.jpg)
* Docker runs in the background. If you happen to loose the window, search for the Docker icon in the "hidden symbols" menu. You can find it in the taskbar: 
  <br> **Windows User:** taskbar bottom-right
  <br> **Mac User:** taskbar top-right
* if necessary update WLS and follow instructions (use the Terminal of your operating system)

The following steps just needs to be done **once**, when you start simulation for the first time: 
* on the bottom of Docker Desktop open ">_ Terminal"
* type the following code in the terminal (This will take some time, because all necessary packages are downloaded and installed, right now we use Polyscope 5.20, not testet for newer versions):

```
docker run --name ursim -it --network bridge -p 2222:2222 -p 29999:29999 -p 30001-30004:30001-30004 -p 5900:5900 universalrobots/ursim_e-series:5.20 ROBOT_MODEL=UR5
```
![Docker Terminal](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/Docker_Terminal.jpg)
* if an alert pops up, allow the network connection. Otherwise, if executed the next time:

* select "VNC Viewer" on the left side (view install instrucions below)-no credentials needed
* select session and press "Connect"

![Docker Connect](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/Docker_Connect.jpg)
## VNC Viewer Simulation

* open https://hub.docker.com/extensions/pgmystery/docker-extension-vnc
* select "Open in Docker Desktop" and install the extension
* create a new session using the "+" on the topleft
* Give a Session Name, for example "ursim"
* Connection-Type is "Docker Container"
* refresh the next field, look for "/ursim" and select it
<br> **HINT:** If "/ursim" happens to miss, copy and execute the following code in the terminal again
```
docker run --name ursim -it --network bridge -p 2222:2222 -p 29999:29999 -p 30001-30004:30001-30004 -p 5900:5900 universalrobots/ursim_e-series:5.20 ROBOT_MODEL=UR5
```


* set the VNC port to 5900
* select the option "Stop Container after disconnect"
* press "Connect"
* power on virtual robot (very similar to real robot)
![Docker Simulation](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/Docker_Simulation.jpg)
* when finished "Disconnect"

# Open Sound Control (OSC) interface / RTDE interface

### Download the code

* download the code repository https://github.com/HybridThingsLab/course-robotics/archive/refs/heads/2026.zip and unzip it
  (or clone it with [GitHub Desktop](https://desktop.github.com/) to get updates easily)
* **Mac:** put the folder where iCloud does not sync it (e.g. your home folder, not Desktop or Documents if iCloud keeps them)

### Setup Python (once)

* in the folder "course-robotics-2026", double-click **`setup.command`** (Mac) or **`setup.bat`** (Windows)
* it installs everything that is needed (uv, Python 3.12, ur-rtde, python-osc) into the folder `.venv` – no Anaconda needed
* wait until it says **Setup complete**. Running it again is safe
* if the system blocks the file:
  * **Mac** ("cannot be opened"): System Settings → Privacy & Security → **Open Anyway**, or open a terminal in the folder and type `bash setup.command`
  * **Windows** ("Windows protected your PC"): **More info → Run anyway**

### Start robot control and robot data

* start the robot simulation in Docker (see above) or the real robot (Remote mode)
* in the folder "course-robotics-2026", double-click **`start.command`** (Mac) or **`start.bat`** (Windows)
* enter the IP address of the robot:
  * **simulation in Docker:** just press ENTER (IP 127.0.0.1)
  * **real robot:** press the burger menu (top right) on the teach pendant and select "About"
* both Python scripts start in one window:
  * **RTDE_OSC_write** – control the robot via OSC: send commands to port **10001**, feedback comes back on port **10000**
  * **RTDE_OSC_read** – read data from the robot via OSC (e.g. record movement, visualization of the robot): sent to port **10002**
* you should see the message **"connected!"** for `[write]` and `[read]`
* the robot now moves on OSC commands – **lower the speed on the teach pendant when testing something new**
* open one example provided in the repository (e.g. "TouchDesigner/02_RobotController/robotController.toe")
* to stop, press **ctrl+c** in the window: the robot is stopped and disconnected
* to restart, double-click the start file again
<!-- * **HINT**: If the IP is 0.0.0.0 (Network Disabled), go into settings (burger menu), then System, then network. Tick "DHCP". -->

### Optional: start from a terminal (e.g. in VS Code)

* open the folder "course-robotics-2026" in VS Code (File > Open Folder) and open a terminal (Terminal > New Terminal)
* activate the Python environment:
  * Mac: `source .venv/bin/activate`
  * Windows: `.venv\Scripts\activate.bat`
* start both scripts:

```
python Python/robot.py --driverobot
```
```
python Python/robot.py --driverobot --ip 192.168.0.10
```
(first line: simulation, second line: real robot with its IP address)

* without `--driverobot` it is a dry run: everything is checked, but the robot does not move
* `python Python/robot.py --help` shows all options
* each script can also be started on its own, see the README in `Python/RTDE_OSC_write` and `Python/RTDE_OSC_read`
* to restart, use the UP key to recall the last command and press ENTER

# TouchDesigner, Processing, P5.js

* any tool with an OSC interface can be used to control the robot
<br> --> see also code examples provided in this repository downloads:
* TouchDesigner, https://derivative.ca/product/touchdesigner-non-commercial/77
* Processing, https://processing.org/download
* p5js, https://p5js.org/download/
* to run p5js examples, you additionally need to run an OSC Bridge, see instructions and code here https://github.com/HybridThingsLab/osc-bridge
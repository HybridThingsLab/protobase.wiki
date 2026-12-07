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

# Getting started

### 1. Download the code

* download https://github.com/HybridThingsLab/course-robotics/archive/refs/heads/2026.zip and unzip it
* **Mac:** put the folder in your home folder, not in Desktop or Documents (iCloud can cause problems there)
* repository: https://github.com/HybridThingsLab/course-robotics/tree/2026

### 2. Install Docker (only for the simulation)

* install **Docker Desktop** (no account needed): https://docs.docker.com/desktop/
* open it once and wait until it is running
* **Windows:** if Docker asks you to update WSL, follow its instructions

### 3. Choose: simulation or real robot

* open **`config.json`** in the folder "course-robotics-2026" with any text editor
* **simulation:** `"simulation": "yes"` (already set)
* **real robot:** `"simulation": "no"`, and check that `"robot_ip"` is the IP of the robot: burger menu (top right) on the teach pendant → "About"

### 4. Start

* double-click **`start.command`** (Mac) or **`start.bat`** (Windows)
* the first start installs everything that is needed – this takes a while
* if the file is blocked:
  * **Mac:** System Settings → Privacy & Security → **Open Anyway**
  * **Windows:** **More info → Run anyway**
* continue with "Simulation" or "Real robot"

# Simulation

The robot is simulated on your computer with **URSim**, the official simulator by Universal Robots. The first time, it is downloaded (about 2 GB).

* **PolyScope** (the robot's screen) opens in your **browser**
* switch the robot on, **as on the real robot**:
  1. **Confirm Safety Configuration** (if it asks)
  2. **ON**, then wait
  3. **START**
* the robot control starts by itself: wait for **"connected!"** in the window

The simulation keeps running when you stop the robot control, so the next start is faster. To stop it, open Docker Desktop and stop the container **ursim**.

# Real robot

* prepare the robot first, see "Setup Robot": switched on, speed at **50%**, **Remote** mode
* your computer has to be in the same network as the robot
* check that the window shows **REAL ROBOT** and the right IP, then wait for **"connected!"**
* **keep the emergency stop within reach and lower the speed when testing something new**

# Control the robot (OSC)

* open an example from the repository, e.g. "TouchDesigner/02_RobotController/robot_controller.toe"
* **the robot moves as soon as your patch sends values**
* to stop the robot control, press **ctrl+c** in the window

**OSC ports:** send commands to **10001**, feedback comes back on **10000**, robot data (joints, position) on **10002**

More in the README: [commands](https://github.com/HybridThingsLab/course-robotics/blob/2026/README.md#commands-port-10001) · [feedback](https://github.com/HybridThingsLab/course-robotics/blob/2026/README.md#feedback-port-10000) · [robot data](https://github.com/HybridThingsLab/course-robotics/blob/2026/README.md#robot-data-port-10002) · [settings](https://github.com/HybridThingsLab/course-robotics/blob/2026/README.md#settings-configjson)

### After a protective stop or emergency stop

1. check the robot and its surroundings
2. clear the stop on the teach pendant (after an emergency stop, also switch the robot on again)
3. step away from the robot
4. press **stop** in your patch (it sends `/stop`)

Until step 4 the robot is **locked** and ignores all commands. After it, the robot follows your patch again.

### If something does not work

| Problem | Solution |
|---------|----------|
| "Port 10001 is already in use" | the robot control is still running in another window: press **ctrl+c** there |
| "Could not connect to the robot" | is the robot switched on, in **Remote** mode, and is `"robot_ip"` right? |
| **Mac:** "No route to host", although the robot is on | System Settings → Privacy & Security → **Local Network**: allow the app you started it from (Terminal, Visual Studio Code ...), then restart that app |
| The robot does not move after a stop | it is locked: press **stop** in your patch |
| The robot is slower than the patch | the speed limit is active, see `"max_tool_speed"` and `"max_joint_speed"` in `config.json` |
| A message about `config.json` | a setting is wrong, the message says which one. Check commas and quotes |
| "other computers in your network can reach ... this simulator" | your simulator is from an older version. Create it new once, in a terminal in the folder: `bash start.command --recreate` (Mac) or `start.bat --recreate` (Windows) |
| The robot's IP is 0.0.0.0 | on the teach pendant: burger menu → Settings → System → Network → select **DHCP** |
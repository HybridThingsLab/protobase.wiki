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

The robot can be simulated on your computer with **URSim**, the official simulator by Universal Robots.

### Install Docker (once)

* install and start **Docker Desktop** (no account needed): https://docs.docker.com/desktop/
* **Windows:** if Docker asks you to update WSL, follow its instructions

### Start the simulation

* first, download the code and run the setup once (see **"Open Sound Control (OSC) interface / RTDE interface"** below)
* in the folder "course-robotics-2026", double-click **`simulator.command`** (Mac) or **`simulator.bat`** (Windows)
* the first time, the simulator is downloaded (about 2 GB) – this takes a while
* when it is ready, **PolyScope** (the robot's screen) opens in your **browser**
* switch the robot on, **as on the real robot**: press **ON**, wait, then **START**
* the IP address of the simulated robot is **127.0.0.1**

### Stop the simulation

* press **ENTER** in the simulator window

### If PolyScope does not open in the browser

Your simulator was created with an older version of the instructions. Create it new once, in a terminal in the folder "course-robotics-2026":

* Mac: `bash simulator.command --recreate`
* Windows: `simulator.bat --recreate`

# Open Sound Control (OSC) interface / RTDE interface

### Download the code (once)

* repository: https://github.com/HybridThingsLab/course-robotics/tree/2026
* download https://github.com/HybridThingsLab/course-robotics/archive/refs/heads/2026.zip and unzip it
* **Mac:** put the folder in your home folder, not in Desktop or Documents (iCloud can cause problems there)

### Setup Python (once)

* in the folder "course-robotics-2026", double-click **`setup.command`** (Mac) or **`setup.bat`** (Windows)
* wait until it says **Setup complete**
* if the file is blocked:
  * **Mac:** System Settings → Privacy & Security → **Open Anyway**
  * **Windows:** **More info → Run anyway**

### Start the robot control

* start the simulation (see above) or the real robot (Remote mode)
* set the IP address of the robot in **`config.json`** in the folder "course-robotics-2026" (open it with any text editor):
  * **simulation:** `"robot_ip": "127.0.0.1"` (already set)
  * **real robot:** its IP, e.g. `"robot_ip": "192.168.0.10"` – burger menu (top right) on the teach pendant → "About"
* double-click **`start.command`** (Mac) or **`start.bat`** (Windows)
* check that the window shows the right **Robot IP**, then wait for **"connected!"**
* open an example from the repository, e.g. "TouchDesigner/02_RobotController/robot_controller.toe"
* **lower the speed on the teach pendant when testing something new**
* to stop, press **ctrl+c** in the window
<!-- * **HINT**: If the IP is 0.0.0.0 (Network Disabled), go into settings (burger menu), then System, then network. Tick "DHCP". -->

**OSC ports:** send commands to **10001**, feedback comes back on **10000**, robot data (joints, position) on **10002**

# TouchDesigner, Processing, P5.js

* any tool with an OSC interface can be used to control the robot – see the examples in the repository:
* TouchDesigner, https://derivative.ca/product/touchdesigner-non-commercial/77
* Processing, https://processing.org/download
* p5js, https://p5js.org/download/
* to run the p5js examples, you additionally need the OSC Bridge: https://github.com/HybridThingsLab/osc-bridge
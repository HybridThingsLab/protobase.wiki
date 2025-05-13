**work in progess...**
<br>
**Note: Step 3 renew pic**
<br>
**Note: Still Step 5 renew pic**
<br>
**Note: Step 9 renew second pic to menu screen**

<img align="center" width="100%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/header_turned.jpg" alt="3D Printer while printing">

# UR5e
## User Manual
We have a [UR5e](https://www.universal-robots.com/products/ur5e/) robot in our lab and check the official [user manual](https://www.universal-robots.com/manuals/EN/HTML/SW5_22/Content/Landingpages/Web/LandingarmUR5e.htm) from Universal Robots.

## Setup Robot

| Step   | Description | Pictures |
|--------|-------------|----------|
|**Step 1** | Release all 4 brakes of robot platform (turn red gearwheel)|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_one.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_onee.JPG" />
| **Step 2** | Move the robot away from walls and put away chairs (avoid obstacles!)|![Step 2](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_two.JPG) |
| **Step 3** | Apply the brakes again and double-check that the robot platform is not moving anymore! <br><br> **IMPORTANT:** <br> Black cable from robot has to point to table and chairs <br> Otherwise when controlling via ServoPose, the robot will point to the wall. | ![Step 3](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_three.JPG) |
| **Step 4** | Connect the controller box of the robot to a power socket.|![Step 4](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_four.JPG) |
| **Step 5** | Grab the teach pendant (= touchscreen) and switch on the robot by pressing the button beside the emergency stop.|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_five.jpg" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fivee.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fiveee.JPG" />
|**Still step 5** :)| Always start in „local mode“ and check if the numbers and letters (91F1…) on the right side of the icon are the same as on the image <br> (they indicate whether the safety settings are correct).| ![Still Step 5 :)](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_fiveeee.JPG) |
| **Step 6** | Press „Power off“ (bottom left). | ![Step 4](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_six.JPG) |
| **Step 7** | Press „ON“ to switch on the robot, wait and then press „START“ to activate the robot.|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_seven.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_sevenn.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_sevennn.JPG"/>
| **Step 8** | Go to „Installation > General“ and select „Home“.|![Step 8](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_eight_and_nine.JPG) |
| **Step 9** | ALWAYS start with the robot in ZERO POSITION > press „Zero Position“!|![Step 9](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_eight_and_nine.JPG) |
| **Step 10**| Hold „Move robot to: Zero Position“ pressed until the robot is in Zero Position <br> (standing in straight position)|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_ten.JPG" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/step_tenn.JPG" />
| **Step 11** | Press „Continue“.| ![Step 11](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/continue_small.jpg) |
| | **When testing something new...**
| **Step 12** | Lower the speed to **20%** with slider on the bottom.| <img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/100_small.jpg" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/20_smaller.jpg" /> |
| **Step 13** | Switch from „Local“ mode to „Remote“ mode <br> --> now the system is ready to be controlled over ethernet.|![Step 13](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/remote_small.jpg) |
| | **When turning it off...**
| **Step 14** | When you are done, switch back to „Local“ and navigate to „Move“ and press „Home“.| ![Step 14](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/turning_off_small.jpg) |
| **Step 15** | Keep pressing „Move robot to: New Position“ until it is in safe home position.|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/straight_to_home_small.jpg" /><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/back_home_small.jpg" />
| **Step 16** | Press the "Burger menu" and shut down the robot. |![Step 16](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Robotics/Shut_down_small.jpg) |
| **Step 17** | Unplug the robot from the power socket, put the teach pendant back to the controller box, release the breaks of the robot platform (as seen in Step 3) and put the robot back to the wall. Apply the brakes again.



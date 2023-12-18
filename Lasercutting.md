<img align="center" width="100%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/lasercutter_main.png" alt="image of lasercutter">

# LASERCUTTING
Using laser cutting, any 2D shapes can be cut from various materials in a matter of seconds.

If you want to build a Prototype which includes electronic Parts it can be convenient to get yourself a case 
<li>that components will be <b>protected</b> from outer impacts</li>
<li>could <b>improve the aesthetic</b> of your prototype <br><i>if you want to show it in an exhibition or 
put it inside your portfolio.</i></li>
<br>

<table table-layout="fixed">
<th width="5000">In the Prototyping Lab we can do Lasercutting for you!</th> </table>
Where to find <b>inspiration</b> and how to <b>set up the files</b> necessary for us to cut your stuff you will find below.

<br><br>
# PREPARATION

## Material

Important for the Material:
* The **material size** must not exceed the value <u>70cm x 120cm</u>

<table table-layout="fixed" width="100%">
<tr>
<th width="33%">MDF 3mm </th>
<th width="33%"></th>
<th width="33%"></th>
</tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Material_mdf.jpg" alt="Italian Trulli"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png" alt="Italian Trulli"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png" alt="Italian Trulli"></td>
</tr>

<tr>
<td> Our Standartmaterial
<li>Its super light and thin. </li>
Perfect for <b>BOXES</b> or <b>FACINGS</b> of Prototyps.
<li>Anywhere you would use cardboard to cover a prototype. MDF is super sturdy and makes your prototype look more premium.</li>
</td>

<td></td>

<td></td>
</tr>

<tr>
<th colspan="3" align="left" >Where can I get those Materials?</th>
</tr>

<tr>
<td> <a href="https://www.mahler.de/Standorte/Augsburg"> Mahler Göggingen </a><br>
Gögginger Str. 13A<br>
86159 Augsburg<br>

</td>
<td></td>
<td></td>
</tr>


</table>

For other Materials send us an Email or visit us in the Prototyping Lab.

<br><br>
## Vector File


Lasercutting works with a cutting-Map containing all the shapes to be cut or engraved. .  
This Map is a **vector file (.svg).**

This means that **CUTTING MAPS** can be created in any **vector-based graphic software**.
+ e.g. Illustrator, Inkscape, ...

<table table-layout="fixed">
<th width="5000">What is important when you set up your Vector File?</th> </table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 1 Filesize</th>
</tr>

<tr>
<td width="66%"> First of all its important to set the right filesize. 
<hr>
<li>The surface of the laser-cutter is limited to <b>70cm x 120cm</b></li>
<li>in Illustrator you can set the filesiz when you open a new document.</li>
<li>to be on the <b>right scale</b> pick the millimeter option in the dropdown on the right.</li>

</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/filesize.png"></td>
</tr>


</table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 2 Colormode</th>
</tr>

<tr>
<td width="66%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF1.0.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF.Ph.png"></td>
</tr>

<tr>
<th colspan="1">Colormode to RGB </th>
<th></th>
</tr>

<tr>
<td>
The Documents Colormode must be set to RGB-Color.
In Adobe Illustrator there are <b>two ways</b> to set up the Colormode of your file.
<hr>

<b>Directly when creating a new document by:</b><br>
<i>Preset Details >Advanced Options >Color Mode >RGB Color</I>



<b>Or in a already existing document by:</b><br>
<i>File > Document Color Mode > RGB Color</I>


</td>
<td></td>
</tr>
</table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="3">3 Stroke-Settings</th>
</tr>

<tr>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF2.1.png"></td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF2.2.png"></td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF2.3.png"></td>
</tr>

<tr>
<th colspan="2" > Colorvalues</th>
<th>Strokeweight</th>
</tr>

<tr>
<td colspan="2" > 
You can engrave or cut lines. You can specify that by choosing the right color for a path in your vector-file. Double Click on the <b>Rectangle-Stroke Sign</b> in Adobe Illustrator to call up the color settings.

<hr>
<b>To Cut Lines:</b>
<li>Lines that are to be cut must be created in pure RGB-Red. <br>
<b>Color-Code = #ff0000</b></li>
<br>

<b>To Engrave Lines:</b>
<li>Lines that are to be engraved must be created in pure RGB-Blue.<br>
<b>Color-Code = #0000ff</b></li>
</td>


<td>
The stroke-weight must be set to <b>0.001 pt</b>.
<br>
<hr>
<b>Tip:</b>
The lines with stroke thickness set to 0.001 pt are difficult to recognize. Therefore its advisable to set the line width as the very last step of editing.
<br><br><br><br><br>
</td>

</tr>
</table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="3">4 CLOSE PATHS</th>
</tr>

<tr>
<td width="66%" colspan="2"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF3.1.png"></td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/VF3.2.png"></td>
</tr>

<tr>
<th colspan="2" > Closing Paths</th>
<th>Avoid Duplicates</th>
</tr>

<tr>
<td colspan="2" > The paths must be closed.
<hr>
<b>To Close Paths in Adobe Illustrator:</b>
<li>Choose Direct Selection Tool (A) to select the anchor points to be merged.</li>
<li>CMD + J To join these points.</li>
</td>

<td>Take care that shapes don't overlap and also that no duplicates are stacked on top of each other.
This often happens when you work a lot by copying & pasting.</td>
</tr>
</table>

<hr>
<table table-layout="fixed">
<th width="5000">For more detailed information and exact proceeding in Adobe Illustrator, watch the Video below:</th>
</table>



https://github.com/HybridThingsLab/protobase/assets/64483226/514efc8c-afb5-4ce2-80d1-ac598fdfc111


<br><br>
## Assets from the Web


<table table-layout="fixed">
<td width="66%"><img height="100px" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/BoxesPy1.png"></td>
<td width="33%" align="center"><img height="100px" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/BoxesPy2.png"></td>
</table>

Essential for laser cutting is a vector file in which the cutting edges are drawn. 

[Boxes.py](https://www.festi.info/boxes.py/?language=en) is an internet application that provides you with exactly these vector files for a wide range of **standard boxes**.  
The **box dimensions**, such as height, width and depth are customizable.

The Open-Source box generator is written in Python. It features both finished parametrized generators as well as a Python API for writing your own.

<table table-layout="fixed">
<th width="5000" align="left">It's super easy!</th>
</table>

There are many shapes of different Boxes already available probably including the box you are looking for.

<table table-layout="fixed" width="100%">
<tr>
<th width="50%">Choose your Box </th>
<th width="50%">Set the Parameters</th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/BoxesPy3.png" alt="StartPage"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/BoxesPy4.png" alt="Parameters"></td>
</tr>

<tr><td>
There are many different styles of Boxes available.
<hr>
<li>Just scroll through the List of already programmed Boxes and choose one or simply create your own template.</li>
<li>By Clicking on one of the Boxes you will get to the page in which you can customize the boxes parameters</li>
</td>

<td>
Set the Parameters how you need them to be for your Project.
Afterwards click on the <b>Download</b> button and you will find a .svg file in your download folder.
<hr>
<li><b>Important:</b> set the burn-correction = 0 </li>
</td></tr>
</table>


<br><br>
## Cutted inside Pro-Lab

<table table-layout="fixed" width="100%">

<tr>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/cutted/boxpy.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/cutted/boxtimo.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/cutted/litho.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/cutted/placeholder.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/cutted/placeholder.png"></td>
</tr>

</table>
  
<br><br>
# LASERCUTTING TUTORIAL
## 1 Preparing the Cutter

<table table-layout="fixed" width="100%">

<tr>
<th colspan="3" align="left" >Coolingsystem</th>
</tr>

<tr>
<th width="33%">STEP 1.1 </th>
<th width="33%">STEP 1.2 </th>
<th width="33%"></th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC1.1.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC1.2.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>Switch on Coolingsystem</td>
<td>Wait until the Columns in the display reach the green Area.</td>
<td></td>
</tr>
</table>




<table table-layout="fixed" width="100%">
<tr>
<th colspan="3" align="left" >Compressor</th>
</tr>

<tr>
<th width="33%">STEP 2.1 </th>
<th width="33%">STEP 2.2 </th>
<th width="33%">STEP 2.3 </th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC2.1.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC2.2.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC2.3.png" ></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>Switch on compressor</td>
<td>Turn all ventiles in to horizontal position.</td>
<td>Operate the Lever behind the coolingsystem</td>
</tr>
</table>


<table table-layout="fixed" width="100%">

<tr>
<th colspan="3" align="left" >Exhaust air management</th>
</tr>

<tr>
<th>STEP 3.1 </th>
<th>STEP 3.2 </th>
<th></th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC3.1.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC3.2.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>Hang the exhaust air hose out of the window.</td>
<td>Open and fix the door to generate a Draught</td>
<td></td>
</tr>
</table>



<table table-layout="fixed" width="100%">

<tr>
<th colspan="3" align="left" >Lasercutter</th>
</tr>

<tr>
<th width="33%">STEP 4.1 </th>
<th width="33%">STEP 4.2 </th>
<th width="33%"></th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC4.1.png" alt="Italian Trulli"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC4.2.png" alt="Italian Trulli"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png" alt="Italian Trulli"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>Get the keys to turn on the lasercutter.</td>
<td>
<li>On the bottom right corner of the screen select <b>“connect”.</b></li>
<li> Both <b>Green lights</b> must be lit.</li>
</td>
<td></td>
</tr>
</table>




<table table-layout="fixed" width="100%">
<tr>
<th colspan="3" align="left" >Material</th>
</tr>

<tr>
<th width="33%">STEP 5.1 </th>
<th width="33%">STEP 5.2 </th>
<th width="33%">STEP 5.3</th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC5.1.png" alt="Italian Trulli"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC5.2.png" alt="Italian Trulli"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC5.3.png" alt="Italian Trulli"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>Place your preffered Material inside the lasercutter.</td> 
<td>Activate the suction by pressing the fan button. </td>
<td>Cover the leftover space with some poster material. </td>
</tr>
</table>



<table table-layout="fixed" width="100%">
<tr>
<th colspan="3" align="left" >Z-Axis Calibration</th>
</tr>

<tr>
<th width="33%">STEP 6.1 </th>
<th width="33%">STEP 6.2 </th>
<th width="33%"></th>
</tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC6.1.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC6.2.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>
<li>To <b>calibrate the z axis</b>, we use a small metal needle which you can find at the contol panel.</li>
<li>Place the needle with the little screw on the small metal part standing out on the laser head.</li>
</td>
<td>
<li>After placing the needle, move up the table <b>CAREFULLY</b> until the Needle falls down.</li>
<li>To do so, use the corresponding buttons in the controll panel <br> <I>(Step 5.2 buttons in the middle).</I></li>
</td>
<td></td>
</tr>
</table>


<br>

## 2 Software

<table table-layout="fixed" width="100%">

<tr>
<th colspan="3" align="left" >Software settings</th>
</tr>

<tr>
<th width="33%">STEP 7.0 </th>
<th width="33%">STEP 7.1 </th>
<th width="33%">STEP 7.2</th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.0.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.1.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.2.png" ></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>
<li>Open the file.</li>
<li>Switch to the vector-view by pressing “strg+I”</li>
</td>

<td>On the vectorspace press the right mouse button and choose “Vektorsortierung” to sort the vectors.</td>
<td>
<li>In the Drop-Down-Menu go to <b>“HS-Augsburg”</b></li>
<li>Next to it choose your preferred Material.</li>
</td>
</tr>

<tr><th colspan="3" align="right"><hr></th></tr>

<tr>
<th width="33%"> STEP 7.3 </th>
<th width="33%"> STEP 7.4 </th>
<th width="33%"> STEP 7.5 </th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.3.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.4.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.5.png" ></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>
<li>Move the laserhead in to the <b>upper left corner</b> by using the arrow contol in the user panel (Step 7.4)</li>
<li>Take care that the <b>laser point</b> is just on the inside of the cutting material.</li>
</td>

<td>Move the laserhead across the diagonal to the <b>lower right corner</b>.</td>

<td>
<li>Inside Job-Control check whether all vector shapes are <b>in between</b> these corners.</li>
<li>The <b>cross </b>inside the software symbolizes the laserhead's position.</li>
</td>
</tr>

<tr><th colspan="3" align="right"><hr></th></tr>

<tr>
<th width="33%">STEP 7.6 </th>
<th width="33%">STEP 7.7 </th>
<th width="33%"></th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.6.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC7.7.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>The <b>pressure display</b> in the user panel must be at 2 bar.</td>
<td>Start laser cutting</td>
<td></td>
</tr>

</table>
<br>

## 3 While Cutting

<table table-layout="fixed" width="100%">

<tr>
<th colspan="3" align="left">Precautions</th>
</tr>

<tr>
<th width="33%">PART 1</th>
<th width="33%">PART 2</th>
<th width="33%">PART 3</th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC8.1.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC8.2.png" ></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC8.3.png" ></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>During the cutting process you need to <b>stay at the machine!</b></td>
<td><b>Don't look into the Laser </b>to prevent damage to the Eyes!</td>
<td>
If you need to <b>open the laser-cutter </b>by any reason.
<li>Make sure you keep the cover shut until the <b>beep sound</b> is occuring.</li>
<li>This time will be needed to suck out all the <b>toxic fumes</b>.</li>
</td>
</tr>


<tr><th colspan="3"><hr></th></tr>

<tr>
<th width="33%"> PART 4 </th>
<th width="33%"> PART 5 </th>
<th width="33%"> </th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC8.4.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC8.6.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>Make sure that no <b>offcuts</b> are set up and block the laser head. <br>
<hr>
<b>If this happens Anyway</b>:
<li>Make sure you keep the cover shut until the <b>beep sound</b> is occuring.</li>
<li><b>Remove offcut </b> and continue the cutting.</li>
</td>

<td>Initiate measures in case of fire!</td>
<td></td>
</tr>
</table>

<br>

## 4 After Cutting

<table table-layout="fixed" width="100%">
<tr>
<th colspan="3" align="left">Cleaning Up</th>
</tr>

<tr>
<th width="33%">STEP 9.1 </th>
<th width="33%">STEP 9.2 </th>
<th width="33%">STEP 9.3</th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.1.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.2.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.3.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td><li>Move the laser aside by using the arrows in the Panel.</li></td>

<td>
<li><b>Don't open the cover before the "beep-sound"</b>.</li>
<li>This time is needed to exhaust the <b>toxic fumes</b> generated during the cutting process.</li>
</td>

<td>
<li>Remove cut elements.</li>
<li>Clean up templates.</li>
</td>
</tr>

<tr><th colspan="3" align="right"><hr></th></tr>

<tr>
<th width="33%"> STEP 9.4 </th>
<th width="33%"> STEP 9.5 </th>
<th width="33%"></th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.4.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.5.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/Placeholder.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td>
<li>Wait until the <b>ventilation switches off</b>.</li>
<li>Afterwards close its <b>valve</b>.</li>
</td>

<td>
<li>Close the right outter valve of the <b>compressor</b>.</li>
<li>Afterwards, <b>switch off</b> the compressor</li>
</td>
<td></td>
</tr>

<tr><th colspan="3" align="right"><hr></th></tr>

<tr>
<th width="33%"> STEP 9.6 </th>
<th width="33%"> STEP 9.7 </th>
<th width="33%"> STEP 9.8 </th>
<tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.6.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.7.png"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/Lasercutting/LC9.8.png"></td>
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td><li>Switch of the cooling system.</li></td>
<td>
<li>Turn off the lasercutter by pulling out the keys</li>
<li>Stow the keys in the safe.</li>
</td>
<td><li>Pull in the air hose and close the window.</li></td>
</tr>

</table>
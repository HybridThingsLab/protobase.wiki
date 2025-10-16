<img align="center" width="100%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printer_main.png" alt="3D Printer while printing">

# HOW TO GET YOUR DESIGNS PRINTED

## General information

Contact the student assistants during the opening hours in the Prototyping Lab. They will slice the models and operate the 3D printers.

As with any manufacturing process, things can go wrong with 3D printing. Therefore, allow sufficient time for unexpected problems to arise.

If errors occur due to slicing or operating errors on our part, we will cover the costs. However, we are not liable for errors caused by the file(s) you provide. In this case, the pre-calculated printing costs cannot be refunded.

We do not necessarily remove the support structure. Please take this into account when post-processing your print.

## Price table

The price for each print job consists of three components:
* Flat rate for creating the print job and supervising the printer
* Costs for the materials used (calculated based on the slicer's estimate)
* Costs for printer usage, billed by the hour and minute (calculated based on the slicer's estimate)

<table table-layout="fixed" width="100%">
<thead>

<tr>
<th></th>
<th>Billed unit</th>
<th>Price for students</th>
<th>Price for staff</th>
</tr>

</thead>
<tbody>
<tr>
<td>Flat fee per print job</td>
<td>per print job</td>
<td>3,00 €</td>
<td>5,00 €</td>
</tr>

<tr>
<td>Material (PLA)</td>
<td>per g</td>
<td colspan="2" align="center">0,03 €</td>
</tr>

<tr>
<td>Printing time</td>
<td>per h (decimal hours with 1 decimal place)</td>
<td>0,15€</td>
<td>0,25€</td>
</tr>

</tbody>
</table>

## Payment with PaperCut

1. Visit [PaperCut](https://papercut.rz.hs-augsburg.de:9192/app) internally via the university network or via VPN
2. Log in with your IT Services Center ID (RZ-Kennung)
3. Your account must have sufficient credit
4. Go to the "Transfers" tab in the menu on the left
5. In the "Transfers" window:
    * Enter the amount
    * Enter the account `g_prototypinglab` in the "Transfer to user" field
    * Enter your name in this format to the "Comment field": `3DPrint_Surname`, eg. `3DPrint_Mueller`
6. Complete the transfer process by clicking on the "Transfer" button

# WHERE TO GET ASSETS

There are different option to get a printable Model. One way would be to use a modelling software and start building something from scratch. 
Another option would be to check one of the webpages specified for 3D-Print-Models. It might be, that your problem has been already solved by others. On websites like PRINTABLES.COM or THINGYVERSE.COM you can find thousands of printable 3D Modells, its always worth a visit even if its just for Inspiration.

## Assets from the Web

<table table-layout="fixed" width="100%">
<tr>
<th width="50%">PRINTABLES</th>
<th width="50%">THINGYVERSE</th>
</tr>

<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/assets/logo_printables.png" alt="logo printables"></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/assets/logo_thingyverse.png" alt="logo thingyverse"></td>
</tr>

<tr>
<td> <b>The oficial page for printable models launched from PRUSA the Brand of our 3D-Printers.</b>
<br><br>
<li>The Database contains more than 500.000 objects for different Areas like “living”, “learning” and even “clothing”.</li>
</td>

<td>
<b>UltiMakers's Thingiverse is a thriving design community for discovering, making, and sharing 3D printable things.</b>
<br><br>
<li>Thingiverse contains more than 2.5 million things, and that number is growing every day.</li>
</td>
</tr>

<tr>
<th colspan="2" align="left" >Get Models Here:</th>
</tr>

<tr>
<td align="center"> <a href="https://www.printables.com/de">Printables</a><br></td>
<td align="center"> <a href="https://www.thingiverse.com">Thingyverse</a></td>
</tr>

</table>

<table table-layout="fixed" width="100%">

<tr>
<th  align="left" colspan="3">Download and File Format</th>
</tr>

<tr>
<th  align="left" width="33%"></th>
<th  align="left" width="33%"></th>
<th  align="left" width="33%"></th>
</tr>

<tr>
<td colspan="3"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/assets/printables_page.png"></td>
</tr>

<tr>
<th colspan="3" ></th>
</tr>

<tr>
<td colspan="2" > 
When you have chosen a model, you can observe the single parts by going on Files. Also you gonna find a Download Button for each of the Elements within your preferred Model.
<hr>
<b>The Dataformat of the Parts will be a .stl file format.</b>
<li>However, this file format can’t be transfered to the printer.</li>
<br>
<b>The printers need a format which is called .gcode. </b>
<li>To transfer the .stl files into .gcode we use a method called slicing.</li>
<li>Therefore we need a tool which is called PRUSA SLICER.</li>
</td>

<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/assets/printables_files.png"></td>

</tr>
</table>

# DESIGN & CONSTRUCTION
If you can't find what you're looking for online, you could try to build your own 3D-model. There are various softwares to do this. Here is a short list with possible choices:

|Software|Information|Download Link|Tutorials|
|:----:|:----:|:----:|:----:|
|![TinkerCAD Logo](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/tinkercad_logo.png)|TinkerCAD is **beginner friendly** and **free**|[Download TinkerCAD](https://www.tinkercad.com/)|[TinkerCAD Learning Center](https://www.tinkercad.com/learn)|
|![Fusion360 Logo](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/fusion360_logo.png)|Fusion360 is **more advanced** for **percise construction** and **free for students**. You can import models from TinkerCAD|[Download Fusion360](https://www.autodesk.com/products/fusion-360/overview?term=1-YEAR&tab=subscription)|[Tutorial for absolute beginners](https://www.youtube.com/watch?v=qvrHuaHhqHI)|
|![Blender Logo](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/blender_logo.png) | Blender is an **open source** 3d modeling software and **completely free**|[Download Blender](https://blender.org/)|[Blender modeling for beginners](https://www.youtube.com/watch?v=rN-HMVTB7nk)|
|![Maya Logo](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/maya_logo.png)|Maya is an **industry standart**, similar to Blender and **free for students**|[Download Maya](https://www.autodesk.com/products/maya/overview?term=1-YEAR&tab=subscription)|[Maya Tutorial](https://www.youtube.com/watch?v=NdLz1czs9qo)|

## Exporting your model
When exporting a model from Blender, there are a few steps you need to take to make sure, that the model gets exported right. Here is a step-by-step guide on how to properly export your model from Blender:

|Step|Description|Pictures
|:----:|:----:|:---:|
|Step 1|Go to 'Preferences'|<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_1.png" alt="step 1">|
|Step 2|Enable the 'Mesh: 3D-Print Toolbox' add-on|![Step 2](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_2.png)|
|Step 3|**Safe** your Preferences|![Step 3](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_3.png)|
|Step 4|Under 'Scene' change the 'Unit System' to **Metric**, the 'Unit Scale' to **0.001** and the 'Length' to **Millimeters**. Your model is now being displayed in millimeters|![Step 4](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_4.png)|
|Step 5|In the '3D-Print' Tab, go to 'Clean Up' and select 'Make Manifold'. This makes the model **watertight** and makes sure, that the model doesn't habe any holes or missing faces|![Step 5](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_5.png)|
|Step 6|Blender offers many modifiers. The ones you need for 3D-printing are Remesh, Decimate and Solidify. You can find tutorials on those modifiers **right under this table**|![Step 6](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_6.png)|
|Step 7|To actually export your model, go to 'File', 'Export' and select **'Stl'**|![Step 7](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_7.png)|
|Step 8|When exporting, make sure that 'Scale' is set to **1** and that 'Apply Modifiers' is **checked**|![Step 8](https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/construction/step_8.png)|

### Modifiers Tutorials
Blender offers many different modifiers. The three listed down below are the most important ones for 3D-printing.

|Modifier|Tutorial|
|:---:|:---:|
|Remesh|[Remesh Tutorial](https://www.youtube.com/watch?v=rZbJ0aRJu80)|
|Solidify|[Solidify Tutorial](https://www.youtube.com/watch?v=sZM8TyZfywc)|
|Decimate|[Decimate Tutorial](https://www.youtube.com/watch?v=qsH-ra4-STg)|


# MATERIAL

## PLA
<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2">1 PLA-Basic</th>
</tr>
<tr>
<td colspan="2" >

PLA is the most commonly used material, it is **biodegradable** and **easy to print**. It is suitable for **large objects** due to its low thermal expansion.  
**Wet-sanding** should be used for post-processing, as the plastic melts locally and is therefore difficult to control. Available in various basic colors.
</tr>
<tr>

<th>Advantages</th>
<th>Disadvantages</th>
</tr>

<tr>
<td width=50%>

* easy to print
* high details in small prints
* hard, low flexibility
* odorless ( doesnt smell)
* cheap
</td>


<td width=50%>

* brittle
* low temperature resistance
* difficult in post-processing
* not suitable for outdoor-use
</td></tr>
<tr><th align="left" colspan="2">When to use</th></tr>
<tr>
<td colspan="2">

* **Prototyping**
* **Toys**
* **Figures & Jewlery** (high-details)
* **Architectural models**

</td></tr>
</table>

<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2">2 PLA-Thermo</th>
</tr>
<tr>
<td colspan="2" >

In the Prototyping-Lab we also have thermoactive PLA, a Material which **changes its color based on ambient temperature**. 
***
This special property makes Thermoactive PLA filament perfect for printing objects where temperature changes need to be visually perceived. This material is therefore suitable for:
* **Educational projects**
* **Temperature sensors**

</td></tr>
</table>




## PET/ PETG
<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2">1 PETG</th>
</tr>
<tr>
<td colspan="2" >

PETG is well suited for printing mechanical components, as it is **less brittle** and therefore **more flexible than PLA**.  
It also has a higher temperature resistance.  The material is **waterproof** and therefore suitable for outdoor use. It is also **food-safe**.
</tr>
<tr>

<th>Advantages</th>
<th>Disadvantages</th>
</tr>

<tr>
<td width=50%>

* easy to print & post-proces (grinding)
* high tempreature-resistance & low thermal-expansion
* odorless (doesnt smell)
* water-proof
* recyclable
* food-safe
</td>


<td width=50%>

* unsuitable for very small prints
* bridging is difficult
* high adhesion on the printing-plater
</td></tr>
<tr><th align="left" colspan="2">When to use</th></tr>
<tr>
<td colspan="2">

* **mechanical components**
* **keepers & boxes** (cases)
* **waterproof prints** (outdoor)

</td></tr>
</table>

# PRINTER

## LCD Display

<table table-layout="fixed" width="5000">
<tr>
<th  colspan="2" align="left" width="5000">1 Startscreen</th>
</tr>
<tr>
<td colspan="2" width="100%">

The start screen of the LCD-Display contains the most important values about temperatures and Material.</td></tr>


<tr>
<td width="66%">

1. **Nozzle temperature** (actual / desired temperature)
2. **Heatbed temperature** (actual / desired temperature) 
3. **Progress of printing** in % - shown only during the printing
4. ﻿﻿﻿**Status bar** (Prusa i3 MK3S ready. / Heating / file_name.gcode, etc.)
5. **﻿﻿﻿Z-Axis position**
6. **﻿﻿﻿Printing speed**
7. ﻿﻿﻿**Remaining time estimation**


</td>

<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printer/lcd/startpage.png"/></td></tr>
</table>



# TUTORIALS
## Slicing
First of all you need to install the app PRUSA SLICER on your device.
<table table-layout="fixed">
<th width="5000">
<a href="https://www.prusa3d.com/de/page/prusaslicer_424/">
<img height="50%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/download.svg">
</a></th> </table>


### 1 Getting started

<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 1 Align Object</th>
</tr>

<tr>
<td width="66%"> After opening the PRUSA SLICER you can drag and drop your downloaded .stl file in to the working space.
The alignment of the 3d model on the stage is very important. The measurements of the printing surface are: 21×21x25×cm.
<hr>
<li><b>You can't print in air.</b></li>
<li>Floating areas must be supported.</li>
<li>Rotate the model in a way so that there are as little floating parts as possible </li>

</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/align-object-1.svg"></td>
</tr>

<tr>
<td width="66%">To <b>rotate the Modell</b> you can either choose the rotation tool or the surface-tool.
Both works, but the surface tool is a little easier to use.
<hr>
<li>When you select the surface-tool Prusa Slicer will automatically highlight all plain surffaces.</li>
<li>If you click on one of the marked areas, the model is automatically aligned so that this specific area is grounded.</li>


</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/align-object-2.svg"></td>
</tr>
</table>


### 2 Print Settings

<table table-layout="fixed" width="100%">

<tr>
<td width="66%"> On the right side of the window you find a menue containing various settings you have to determine before you can start the slicing process. 

</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/print-settings-1.png"></td>
</tr>

</table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 1 Print Settings</th>
</tr>

<tr>
<td width="66%">
The first dropdown parameter determines two things:
<li><b>Layer-Height</b></li>
<li><b>Speed-Property</b>(UPPERCASE)</li>
<hr>

The two Properties will influence two main properties of the Print:<br>
The <b>vertical-resolution</b> and the <b>print-time</b>.

<li><b>The layer height determines the vertical resolution!</b></li>
In the 3D-print-process the extruder stacks lines of material on top of each other.
The thinner those lines are the better the resolution of the surface.<br>
However its recommended to <b>not go less than 0.1mm</b> because the improvement in level of detail is small compared to the increased printing time.
<br><br>
Within a specific layer-height sometimes you can choose between the <b>speed-propertys</b> QUALITY and SPEED. This will primarily change the speed of the print head and affect both: resolution and layer-height

</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/layer-height-1.png"></td>
</tr>
</table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 2 Filament</th>
</tr>

<tr>
<td width="66%">
Select the material you prefer. In the Prototyping Lab we offer the following materials:
<hr>
<li> <b>PLA</b> - the standart Material</li>
Hard, strong, but brittle. Low resistance to heat.
<li> <b>PETG</b> </li>
Resistance to humidity and chemicals. High transparency & Food safe
</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/print-settings-fillament.JPG"></td>
</tr>
</table>

<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 3 Printer</th>
</tr>

<tr>
<td width="66%">
Here you need to select the right Printer.
<br>
In our case its: 
<li><b>Original Prusa i3 MK3S & MK3S+</b></li>
<hr>
Take care that the right NOZZLE SIZE is selected.
<li>The option without nozzle-specification within the name: =>  0.4mm nozzle</li>

</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/print-settings-printer.png"></td>
</tr>
</table>

<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 4 Supports</th>
</tr>

<tr>
<td width="66%">
Floating areas must be supported. It cant be printed in air.  
To automatically generate supports you can use two options.

<li><b>Support on build plate only.</b></li>
<li><b>Everywhere</b></li>
<hr>

<li><b>Fast approach: supports everywhere</b></li>
Prusa-Slicer automatically calculates the Areas which need to be supported and builds supports.
Keep in mind that supports need to be printed, meaning they will <b>increase the print time</b>.<br>
Moreover in the <b>post-print-process</b> it will take time to remove the supports. 
<br><br>
<li><b>Avoid residue: supports on-build-plate only</b></li>
Keep in mind that supports might not be removable without residue.
To not run in this problem you should always use the on-build-plate option if your model allows it.

</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/print-settings-supports1.png"></td>
</tr>
<tr>
<th colspan="2"> More Information about custom-supports below</th>
</tr>
</table>

<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2"> 5 Infill</th>
</tr>
<tr>
<td width="66%">
The infill determines how densely your model is filled with material and which structure is used.
Inner supports are important for the stability of the model. Without inner fill the top layers would float. <br><br>
The infill influences:
<li><b>Print time</b></li>
<li><b>Structural strength of the print</b></li>
<li><b>Filament usage</b></li>

<hr>
<li><b>Filling density</b></li>
Most Modells can be print with <b>10 - 15% infill</b>.<br>
If you need the model to be heavier, want more compression resistance or higher stiffness, you can increase the infill. 
More than 30% infill is super rare (100% infill would force the inner structure to be linear). 
<br><br>
<li><b>Mesh-structure</b></li>
There are a lot of 
<a href="https://help.prusa3d.com/article/infill-patterns_177130">different mesh-types</a> for infill.<br>
The <b>Gyroid</b> is one of the best infills.
Its 3D which results in equal strength in all directions. It can be printed fairly quickly and it has a good strength/weight ratio.<br>
</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/print-settings-infill.png"></td>
<tr>
<td colspan="2">
<b>To choose the Gyroid you need to do the following:</b> <br>
In the top middle part of the working area choose<br>
Printsettings > Infill > Fill pattern.

</td>
</tr>
</tr>
</table>

### 3 Slicing & Exporting

<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2">1 Slice the model</th>
</tr>
<tr>
<td width="50%">

Once you have defined all the print settings from above, you can “slice” the model.  
* On the bottom right you find the slice now button. </td>

<td width="50%">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/slice-export/slice-button.png"></td>
</td>
</tr>
</table>

<table table-layout="fixed" width="5000">
<tr>
<th width="5000" align="left" colspan="3">2 Preview</th>
</tr>
<tr>
<td colspan="3">

After slicing, you automatically land in preview mode.

***
  
By using the **slider** on the right side of the plater-view you have the possibility to check every single layer of your model.
* different areas are highlighted in color
* the **legend** on the left specifies the different areas and provides various information like the filament usage for single areas.

You can then check whether you still have, for example, any floating parts. </td>
</tr>

<tr>
<td width="33%" align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/slice-export/legend.png"></td>

<td width="33%" align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/slice-export/layer-view.png"></td>

<td width="33%" align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/slice-export/slider.png"></td>
</tr>
</table>

<table table-layout="fixed" width="100%">
<tr>
<th  width="5000" align="left" colspan="2">3 Exporting</th></tr>

<tr>
<td colspan="2">

If you want to **further edit the model**, you can switch back to 3D editing.
* click the **cube icon** at the bottom left to toggle viewport.
***
If the model is fine, you can **export the file** as g-code.
* g-code is the format the printer is working on.
* On the bottom right you find the export button.
* Take care that your file-name doesnt contain **special character** _(printer cant handle them)_. 
</td></tr>

<tr>
<td width="20%">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/slice-export/view-button.png"></td>
</td>
<td width="80%">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/slice-export/export-button.png"></td>
</td>
</tr>

<th colspan="2" align="center">The g-code file now can be moved on an ssd card and put inside the printer.  </th>
</table>

### Custom Supports

<table table-layout="fixed" width="5000">
<tr>
<td width="66%">

**The most intuitiv way to add custom supports is the Paint on supports tool from Prusa Slicer.**
* To use the Tool you need to be in either **advanced- or expertmode**
* In combination with support setting for **support enforcers only**, it allows you to paint on supported areas on where you need them to be.
* In combination with support setting **everywhere**, or on build-plate only _(automatic supports)_ it allows you to block specific areas which you think dont need to be supported.

</td>
<td width="33%">
<img width="50%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/icon.png"/>
</td>
</tr>

</table>




<table table-layout="fixed" width="100%">
<tr><th align="left" colspan="3">1 Basic Functionality </th></tr>

<tr>
<th width="33%">Paint On Supports</th>
<th width="33%">Block supports</th>
<th width="33%">Remove selection</th>
</tr>

<td>

Paint on Areas which you think should be enforced.

* holding the **left mouse button**
</td>
<td>

Define Areas which should not be enforced.
* holding the **right mouse button**.
* often used in combination with **supports everywhere** in the print settings, when you only want a specific area to not be supported.
</td>

<td>

Get rid of areas which already has been painted.
* holding **Shift + left mouse button**
</td>
</tr>

<tr>
<td align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/paint.png"></td>
<td align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/block.png"/>
</td>
<td align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/remove.png"/>
</td>
</tr>

</table>


<table table-layout="fixed" width="100%">
<tr><th align="left" colspan="3">2 Support-Placement</th></tr>

<tr>
<td width="66%">

**Highlight Overhangs:**  
Realtime Visualisation of the overhangs of your model. This can be really helpfull to spot the areas which might need enforcers and support. 

* By using the **slider** you are able to determine until which degree a specific area counts as overhang.

* By clicking on **"enforce"** the highlighted areas will be painted.

* After enforcing the painted areas are **still editable**. So you can remove parts which wont need to be supported.
</td>

<td colspan="2" width="33%">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/overhang.png"/>
</td>
</tr>
</table>

<table table-layout="fixed" width="100%">
<tr>
<th width="50%">Supports needed</th>
<th width="50%">Supports not needed</th>

<tr>
<td>

* Bigger areas like the circled ones in the image must be supported.</td>
<td>

* Very small areas (circled) which are highlighted as overhangs, are propably fine and the printer can handle them without supports.</td>
<tr>
</tr>
<tr>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/support-needed.png"/></td>
<td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/supports/support-not-needed.png"/></td>
</tr>
</table>


### Bridging
<table table-layout="fixed" width="5000">
<tr>
<th align="left">1 Whats Bridging </th>
</tr>
<tr>
<td width="100%">

Horizontally floating Areas (between two enforcers) can actually be printed, at least up to a certain distance.  
Bridging describes the ability of newer 3D printers to bridge the void between two supports. The floating part does not require any extra supports.
</td>
</tr>
<tr><td width="100%">

**This provides two advantages:**

* time savings
* material savings
</td></tr>

<tr><td>
On one hand the printer has to print less support-material (Time/Material). On the other hand the time for post-processing and cleanup is omitted(Time).

Bridging works by cooling the extruded plastic directly via the extruder's fans.

This requires the first layer of the bridge to be printed with a **low material flow** and **reduced speed**. This ensures that this first layer does not sag.
</td></tr>
</table>

<table table-layout="fixed" width="100%">
<tr><th align="left" colspan="2">2 Bridge-Test </th></tr>
<tr><td colspan="2">
The Behaviour of the bridging is affected by two parameters.
<li><b>material flow</b></li>
<li><b>printing speed</b></li>
</td></tr>

<tr>
<td width="50%"> 
<b>Those Paramters vary based on the material is used.</b>
<br><br>
It is therefore recommended that you carry out a 
<a href="https://www.thingiverse.com/thing:476845">bridge test</a> to determine the best parameter settings for your printer and the respective material.
<hr>
<li>bridge-test are printable models, which cover different distances by means of bridging.</li>
<li>the test is carried out using various pairs of paramters (material flow/speed) to determine which length of distance can be covered without using supports.</li></td> 
<td width="50%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/bridging/bridging-test.png"></td>
</tr>
</table>

<table table-layout="fixed" width="100%">
<tr><th align="left" colspan="2">3 Bridging Parameters </th></tr>
<tr>
<td colspan="2">

To be able to set these parameters, you must be in **expert mode**.
* This mode can be accessed by clicking on the Expert button on the workspace.
* The parameter settings can then be called up by right-clicking on the model.
</td></tr>
<tr>
<td align="center" colspan="2"><img width="30%" src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/bridging/bridging-expert.png"></td>
</tr>

<tr>
<td align="center">
<img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/bridging/bridging-mf.png"/></td>

<td align="center"><img  src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/bridging/bridging-speed.png">
</td>
</tr>
</table>


## Changing Filament

<table table-layout="fixed" width="5000">
<tr>
<th  colspan="2" align="left" width="5000"> 1 Unload Filament</th>
</tr>
<tr>
<td width="66%">


Press the button on the **LCD display** to call up the menu. Select **unload filament** and choose the correct material.
* When you select remove filament, the **printer heats up** to the appropriate temperature. 
* When the temperature is reached, the printer emits a **beeping sound.**
* After pressing the button on the LCD, the material can be removed.


If a **filament tube** is used you need to remove the tube from the extruder by loosen the screw on top of the extruder.</td>
<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/fillament/filament-tube.png"/></td>
</tr>
</table>


<table table-layout="fixed" width="100%">
<tr>
<th  align="left" colspan="2">2 Loading Filament</th>
</tr>

<tr>
<th align="center" width="50%">Autoloading Disabled (Load Manually)</th>
<th align="center" width="50%">Autoloading Enabled</th></tr>

<tr>
<td>

Press the control knob on the LCD panel to enter the main menu.
***
* Choose the ​**load-filament** ​option in the menu and press the button to confirm.
* If the nozzle is not preheated, the preheat menu will be automatically shown.  
**Select the filament type** and confirm by pressing the control knob.
* Wait for the nozzle to preheat.
* **Insert the filament** into the extruder and **confirm loading** by pressing the control knob.</td>

<td>

Preheat the printer and simply insert the filament into the extruder. 
***
* The Z-axis will rise in case the current Z coordinate is less than 20mm from the print bed.
<br><br><br><br><br><br><br><br></td>
</tr>
</table>

<table table-layout="fixed" width="5000">
<tr>
<th  align="left" colspan="2" width="5000">3 Insert Filament</th>
</tr>
<tr>
<td width="66%">


* take care that the tip of the filament you want to insert is cut nice and pointy. (you can use a side cutter)
* insert the material into the hole on top of the Extruder.
* the material will be **drawn in automatically**.
* when the extruded filament is visible and has reached the **correct color** the filament change has been completed successfully.</td>

<td width="33%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/fillament/insert-material.png"/>
</td>

</tr>
</table>


## Start Printing

<table table-layout="fixed" width="5000">
<tr>
<th  align="left" width="5000">1 Start Printing</th>
</tr>
<tr>
<td width="100%">


To print a model, the file format must be **".gcode"**. If you still have an .stl model, take a look at the **slicing tutorial.**
***
**If you got your sliced .gcode file ready:**
* Drag your file onto an SD-card and insert it into the slot on the left of the LCD-display.
* Ensure that the printer is **preheated** (nozzle & bed) based on the material you wanna use.  
_ LCD-Display > preheat > preferred material_
* Press the knob on the LCD-Display to enter the menu.  
_ LCD > Print from SD > your_file.gcode_

If you have forgotten to preheat, the printer will preheat automatically. The printing process will not start until the temperature has reached the required value.  
* Watch the first printed layers to be sure filament has attached to the bed properly.  
_(first 5 mins)_</td>

</tr>
</table>

<table table-layout="fixed" width="5000">
<tr>
<th  align="left" width="5000">2 Remove Object</th>
</tr>
<tr>
<td width="100%">


When the printing is finished, let both nozzle and heatbed **cool down to room temperature** before removing the printed object. When the bed still is hot, objects are very hard to remove.
* Remove the steel sheet from the printer and **bend it slightly**. prints should pop off.
</tr>
<tr><td><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/slicing/fillament/remove.png"/></td></tr>
</table>





# ALREADY PRINTED

<table table-layout="fixed" width="100%">

<tr>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printed/textiles.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printed/tabs.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printed/linear_aktuator.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printed/litho.png"></td>
<td width="20%"><img src="https://github.com/HybridThingsLab/protobase/blob/main/wiki/docs/3D-Printing/printed/placeholder.png"></td>
</tr>


</tr>
</table>

## An Example for 3D Data Sonification

This section describes the realisation of a sonification with a three dimensional data-set. It shows how to add data to the sonification tool and what possibilities there are to adjust different parameters.

Back to [[Table of Contents|Table of Contents]].

----

There are three default-areas in an empty sonification window. 

- The **"Mapping area"** is the the area where your data is loaded. 
- The **"Controls"** give you the possibility to adjust dedicated parameters. 
- The **"Transport"** buttons should be familiar by standard audio-applications, which allow you to *stop* [[Icons/Icon_Stop.png|width=20px]], *pause*  [[Icons/Icon_Pause.png|width=20px]], *play* [[Icons/Icon_Play.png|width=20px]]  and *mute* [[Icons/Icon_Mute.png|width=20px]] the sonification. 

![](Icons/Sonification_window-naming.png)

Dependend on your code in the [[Synth Graph Code Window|Tutorial_load code]] the areas in your sonification window will be extended by **data assigning** possibilities and several **controls**. 

![](Icons/Sonification-data-fill-solo.png)

### The Mapping Area

The *Mapping Area* allows you to **load data** to the sonification element. The target symbol [[Icons/Icon_Target.png|width=20px]] takes the matrix of your  [[HDF5|Glossary]] or [[NetCDF|Glossary]] file.

Select the data-source element in your workspace and open it by clicking the eye button [[Icons/Icon_Eye.png|width=20px]]. 

Choose the data-matrix by selecting the according line. Press the left mouse-button, hold it. Drag the data above the **target** symbol [[Icons/Icon_Target.png|width=20px]], the mouse-pointer will change its look. Drop the data matrix there. 

![](Icons/Sonification_load%20data.png)

![](Icons/Sonification_mapping.png)

Right after assigning, the name of the data-matrix is displayed in the description field beside the target symbol. 

**Data dimensions** will show up automatically below the target symbol with the description according to the inherent data-matrix. 

![](Icons/Sonification_mapping-data-loaded.png)

Click the plus button [[Icons/Icon_Plus.png|width=20px]] ("Add New Reduction") beside each dimension label.

![](Icons/Sonification_mapping-dimension-add.png)

A list will open where you can select one out of three possible assignments. You will get a **slider** for each dimension according to your choice. Find more information about the functionality of the sliders [[here|Icons]]. 

![](Icons/Sonification_mapping-dimensions.png)

In the example below *Slice* is selected for all dimensions.

To **change the indexes** of the regions, you can either use the **sliders**, **type** explicit values or use the **up-down** arrows. 

![](Icons/Sonification_mapping-dimensions-fill.png)

Besides the hand symbol  [[Icons/Icon_Hand.png|width=20px]] you will see buttons like `time` and `lon`. This one you have to adjust to the paper-clip symbol  [[Icons/Icon_Paper-Clip.png|width=20px]] next to the according label (`time` belongs to "**time**", `lon` belongs to "**lon**".)

Press the button and hold it. Drag and drop it above the paper-clip symbol. 

The mouse cursor changes its look when draged over the paper-clip symbol.

![](Icons/Sonification_apply-time-zoom.png)

Repeat dragging and dropping for all indicated buttons. The name of each dimension will appear beside the according paper-clip symbol.

![](Icons/Sonification_time-lon-lat2.png)

Choose regions of interest by adjusting the sliders accordingly. 

Check out the section [[Synchronising Methods|Tutorial_synchronise]] to facilitate slider operations.

### Controls

Every *UserValue* in your code will create a **control** element. You can adjust the values by typing explicit numbers or using the up-down arrows of the number box. The control elements are labeled according your definition in the code. 

![](Icons/Sonification_controls.png)

### Transport

The **"Transport"** buttons should be familiar by standard audio-applications, which allow you to *stop* [[Icons/Icon_Stop.png|width=20px]], *pause*  [[Icons/Icon_Pause.png|width=20px]], *play* [[Icons/Icon_Play.png|width=20px]]  and *mute* [[Icons/Icon_Mute.png|width=20px]] the sonification.

![](Icons/Sonification_transport.png)

### The Log Window
Keep an eye on [[The Log Window|Introduction]]. It displays actual calculated values and informs you about problems.

![](Icons/Sonification_Log.png)












#Screening the data source

##Rough Guide

- select the data source object in your workspace
- click the ![Eye](Icons/Icon_Eye.png =20x) eye to get a detailed view
- select any one-dimensional vector and **plot** it by following **Action / Plot 1D...** in the menu bar
- plot a **histogram** by following **Actions / Plot Distributions... **
- **calculate anomalies** by following **Actions / Calculate Anomalies... **
- **concatenate matrices** by following **Actions / Concatenate Matrix... **

Have a look for a **three-dimensional matrix** plot example [here](Tutorial_load plot.markdown).

Visit [The Data Source Window](Data Source Window.markdown) to get an overview of its functionality.

##Detailed Description

Starting point for **screening** your data is the workspace that is already filled with the data sources of your choise. Learn how to load data to your workspace [here](Tutorial_load data.markdown).

Select the data source of your choice and click the ![](Icons/Icon_Eye.png =20x) eye to open it for a detailed view. 

![](Icons/Data_view.png)

In the upper part of the data source window you will see the **meta data**. If there is no meta data this part will be empty. The lower part will give you some information about the **data vectors and matrices**. 

![](Icons/Data_description.png)

###1D-Plot

For **one-dimensional** vectors you have the ability to **plot** them for visualisation. Select the desired vector, follow **Action / Plot 1D... ** in the menu bar. 

![](Icons/Data_Action_1D-plot.png)

A window with the according **plot** will appear to give you a first impression of the selected data vector.

![](Icons/Data_1D-Plot.png)

There is a **zoom-in** function to get a detailed view. Left-click and drag a rectangle over the area of interest from left to right. To **zoom-out** do the left-click again and drag from right to left. 

![](Icons/Data_1D-Plot_Zoom.png)

###Histogram

Get an overview of the **data distribution** by following **Action / Plot Distribution... ** in the menu bar. A **histogram** and a **cumulative histogram** will give you further information about the selected data vector. 

Zoom-in and zoom-out to select an area of interest. 

![](Icons/Data_1D-Plot_Distribution.png)

###Calculate Anomalies

For some applications it can be interesting to calculate the **anomalies** of the data. Follow **Actions / Calculate Anomalies ... ** to start the process. A dialogue window will inform you about the assumptions that will be made to give you a reasonable output. Select the "Average Years" according to your needs and click `OK` to go on. 

Choose a file location on your volume. A file in the [netCDF](Glossary.markdown) format will be stored. The [Log-Window](Introduction.markdown) will keep you informed if the calculating process is concluded. 

![](Icons/Data_Calculate-Anomalies.png)

###Concatenate Matrix

Select the first matrix in the [data source window](Introduction.markdown) and follow **Action / Concatenate Matrix... ** in the menu bar. Select the second matrix out of its data source window and drag and drop the matrix into the second ![](Icons/Icon_Target.png =20x) target sign. Press `Concatenate` and save the new matrix in the [netCDF](Glossary.markdown) format on your volume.

![](Icons/Data_Concatenate.png)
#Screening the data source

This section shows the various possibilities of data screening implemented in SysSon.

Back to [[Table of Contents|Table of Contents]].

---

##Rough Guide

- Select the data source element [[Icons/Icon_DataSource.png|width=20px]] in your workspace
- Click the eye button [[Icons/Icon_Eye.png|width=20px]] to get a detailed view
- Select any one-dimensional data-vector and **plot** it by following **Action / Plot 1D...** in the menu bar
- Plot a **histogram** by following **Actions / Plot Distributions... **
- **Calculate anomalies** by following **Actions / Calculate Anomalies... **
- **Concatenate matrices** by following **Actions / Concatenate Matrix... **

Have a look for a **three-dimensional matrix** plot example [[here|Tutorial_load plot]].

Visit [[The Data Source Window|Data Source Window]] to get an overview of its functionality.

##Detailed Description

Starting point for **screening** your data is the [[workspace|Introduction]] that is already filled with the data sources of your choice. Learn how to load data to your workspace [[here|Tutorial_load data]].

Select the data source of your choice and click the eye button [[Icons/Icon_Eye.png|width=20px]] to open it for a detailed view. 

![](Icons/Data_view.png)

In the upper part of the data source window you will see the **meta data**. If there is no meta data this part will be empty. The lower part will give you some information about the contained **data vectors and matrices**. 

![](Icons/Data_description.png)

##1D-Plot

For **one-dimensional** vectors you have the ability to **plot** them for visualisation. Select the desired vector, follow **Action / Plot 1D... ** in the menu bar. 

![](Icons/Data_Action_1D-plot.png)

A window with the according **plot** will appear to give you a first impression of the selected data vector.

![](Icons/Data_1D-Plot.png)

There is a **zoom-in** function to get a detailed view. Left-click and drag a rectangle over the area of interest from left to right. To **zoom-out** do the left-click again and drag from right to left. 

![](Icons/Data_1D-Plot_Zoom.png)

##Histogram

Get an overview of the **data distribution** by following **Action / Plot Distribution... ** in the menu bar. A **histogram** and a **cumulative histogram** will give you further information about the selected data vector. 

Zoom-in and zoom-out to select an area of interest. 

![](Icons/Data_1D-Plot_Distribution.png)

##Calculate Anomalies

For some applications it can be interesting to calculate the **anomalies** of the data. Follow **Actions / Calculate Anomalies ... ** to start the process. A dialogue window will inform you about the assumptions that will be made to give you a reasonable output. Select the "Average Years" according to your needs and click `OK` to go on. 

Choose a file location on your volume. A file in the [[netCDF|Glossary]] format will be stored. [[The Log-Window|Introduction]] will keep you informed if the calculating process is concluded. 

![](Icons/Data_Calculate-Anomalies.png)

##Concatenate Matrix

Select the first matrix in [[The Data Source Window|Introduction]] and follow **Action / Concatenate Matrix... ** in the menu bar. Select the second matrix out of its data source window and drag and drop the matrix into the second target sign [[Icons/Icon_Target.png|width=20px]]. Press `Concatenate` and save the new matrix in the [[netCDF|Glossary]] format on your volume.

![](Icons/Data_Concatenate.png)
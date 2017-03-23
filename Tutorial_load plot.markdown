# 3D Data Plot

In this section you will learn how to create a plot out of a three-dimensional data matrix.

Back to [[Table of Contents|Table of Contents]].

---

## Overview

- Add a plot element [[Icons/Icon_Plot.png|width=20px]] to your workspace by clicking the plus button [[Icons/Icon_Plus.png|width=20px]]
- Open the plot window by clicking the eye button [[Icons/Icon_Eye.png|width=20px]]
- Load a data matrix to the target symbol [[Icons/Icon_Target.png|width=20px]]
- Choose `index` for time dimensions
- Choose `slice` for any other dimension you want to display (usually *longitude* and *latitude*)
- Assign the dimensions to the paper-clip symbol [[Icons/Icon_Paper-Clip.png|width=20px]] indicated near the hand symbol [[Icons/Icon_Hand.png|width=17px]]
- Adjust the plot to your needs (zoom-in, change colourscheme...)

Visit [[The Plot Window|Plot Window]] to get an overview of its functionality.

Have a look for a **one-dimensional vector** plot example [[here|Tutorial_explore data]].

## Detailed Description

Starting point for creating a **plot** is the workspace that is already filled with the **data you want to visualise**. Learn how to create a workspace [[here|Tutorial_load data]].

Click the plus button [[Icons/Icon_Plus.png|width=20px]] to **add a plot-object** to your project.

![](Icons/Plot_add.png)

Choose the plot symbol [[Icons/Icon_Plot.png|width=20px]] out of the list that will show up when clicking the plus button.

![](Icons/Plot_object.png)

In the next step you are prompted to **name** your plot. You can also change the name later in the workspace.

![](Icons/Plot_name.png)

To start editing the plot, select the plot object in the workspace and click on the eye button [[Icons/Icon_Eye.png|width=20px]].

![](Icons/Plot_view.png)

The **plot window** opens, which is an empty mask so far. Visit [[The Plot Window|Plot Window]] to get an overview of its functionality.

![](Icons/Plot_empty.png)

To **load data to your plot**, open [[the data source window|Data Source Window]] by selecting the desired data set in the workspace and clicking the eye button [[Icons/Icon_Eye.png|width=20px]]. Select the **data matrix** of your choice, click once, hold the mousekey and drag it to the target symbol [[Icons/Icon_Target.png|width=20px]] in the plot window. 

![](Icons/Plot_drag%20data.png)

By moving the **mouse-cursor over the target symbol** [[Icons/Icon_Target.png|width=20px]] it will change its look. Release the mouse-button over the target-symbol and the data will be assigned. The label changes according to its description in the data matrix.

![](Icons/Plot_target%20zoom.png)

In the next step the plot mask is extended. In the lower left corner the **data dimensions** are assigned, time, latitude (lat) and longitude (lon) in this case. In the lower right corner you will find some **statistical information** about the data like its size, mean value, minimum value, maximum value and standard deviation.

![](Icons/Plot_dimensions.png)

Click the plus button [[Icons/Icon_Plus.png|width=20px]] in the `Dimensions`-field. You have three possibilities now to choose, `Index`, `Slice` and `Stride`. 

For the **time**-dimension it is recommended to choose `Index` because the plot will be represented over time. 

![](Icons/Plot_Slider.png)

Choose `Slice` for lat (latitude) and lon (longitude). 

You will get a slider for each dimension according to your choice. Find more information about the functionality of the sliders [[here|Icons]].

Assign the `Y-Axis` and `X-Axis` to the according dimension. In this case the Y-Axis is assigend to lat (latitude) and the X-Axis to lon (longitude).

![](Icons/Plot_Slider%20X.png)

Click the `Y-Axis` button, keep the mousebutton pressed, drag the mousepointer over the paper-clip symbol  [[Icons/Icon_Paper-Clip.png|width=20px]] of the *lat* (latitude) and drop the Y-Axis here.

[[Icons/Plot_X-axis.png|width=150px]]

The according text will appear next to the paper-clip symbol when assignment was successfull.

![](Icons/Plot_X-axis%20text.png)

Assign in the X-Axis as already descriped.

![](Icons/Plot_Y-axis.png)

After assignment of the axis the coloured plot will appear.

![](Icons/Plot_Map.png)

Choose **map-overlay** to get the contours of the continents. 

![](Icons/Plot_Map%20overlay.png)

Pull a rectangle from left to right or adjust the sliders accordingly to **zoom into** a region of interest.

![](Icons/Plot_zoom.png)

![](Icons/Plot_zoom-in.png)

The `Palette` contains a drop-down list with different [[color schemes|Tutorial_color-palettes]]. This allows you to manipulate the plot according to your needs. The default setting is *Panoply*.

![](Icons/Plot_scheme.png)


# Introducing the GUI

The framework provides a rich application programming interface (API) which interlinks data I/O, visual and auditory display. A standalone application provides both a **graphical user interface** and a **text based shell** for the Scala language. As input format, the [Network Common Data Form (NetCDF)](Glossary.markdown) is used. The framework functions both as analysis tool for the climate scientists via a graphical user interface and development environment for the soniﬁcation design using a text editor.

##Overview of the GUI


- The Main Window
- The Log Window
- The Workspace
- The Data Source Window
- The Plot Window
- The Sonification Window
- The Synth Graph Code Editor

##Description

####The Start Window

![SysSon_Startfenster](Icons\Start_running.png)

The audio system runs a realtime sound synthesis server based on the underlying computer music framework [**SoundProcesses**](https://github.com/Sciss/SoundProcesses).

Visit [The Start Window](Start Window.markdown) for a detailed description of its functionality.

####The Log Window

![](Icons/Introduction_Log-Window.png)

The Log Window displays the response of the interpreter such as results of code evaluation, various notifications, warnings and errors.

####The Workspace

![](Icons/Introduction_Workspace_filled.png)

A **workspace** contains all the data soures and
the parametrised soniﬁcation instances.

Learn more about workspaces [here](Tutorial_load data.markdown).

####The Data Source Window

![](Icons/Introduction_Data-Window.png)

A **data source** is a collection of variables stored in an [**HDF5**](Glossary.markdown) or [**NetCDF**](Glossary.markdown) ﬁle.

Learn more about Data Sources [here](Data Sources.markdonw).

####The Plot Window

![](Icons/Introduction_Plot.png)

Standard **plot** objects can be created. They are stored with the workspace and can be synchronised with the soniﬁcation editors.

Learn more about Plots [here](Tutorial_load plot.markdown).

####The Sonification Window

![](Icons/Introduction_Sonification.png)

A **soniﬁcation** object comprises of a sound function and a data and control interface compiled from a patch, as well as a dictionary that maps between logical data variables and dimensions and selections from the data sources.

Learn more about Sonifications [here](Tutorial_load sonification.markdown).

####The Synth Graph Code Editor


![](Icons/Introduction_Code-Editor.png)

A **patch** is a textual description of a soniﬁcation model, using DSP unit generators and domain speciﬁc data selection and transformation blocks.

Learn more about coding [here](Tutorial_load code.markdown).

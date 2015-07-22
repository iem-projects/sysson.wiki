#Coding

This section describes how to use the Synth Graph Code editor to create sonifications to your needs. 

##Rough Description

- open the sonification object in your workspace by clicking the ![Eye](Icons/Icon_Eye.png =20x)
- click the ![Notepad](Icons/Icon_Edit_Code.png =20x) "Edit Synth Graph" button in the sonification window
- insert code to the editor
- `apply` and `compile` your code 
- watch the "log window" for error messages

##Detailed Description

Starting point for editing **code** is the sonification window you already created in the workspace. Learn how to create a sonification [here](Tutorial_load sonification.markdown).

The sonification window is an empty mask so far. You are able to fill the mask to your needs by entering code in the [**Synth Graph Code editor**](Introduction.markdown) using the programming language [ScalaCollider](Glossary.markdown). Have a look at the [sonification example](Sonification example.markdown) to get an idea of a working sonification.

Click the ![Notepad](Icons/Icon_Edit_Code.png =20x) "Edit Synth Graph" button to get started with **coding**. 

![](Icons/Code_Sonification-empty.png)

The **Synth Graph Code Editor** will open, which is empty so far. 

![](Icons/Code_Editor-empty.png)

Generate your code by typing it into the **editor** or copy and paste it from some code you established before. Press `Apply` to adopt your code every time you modify it.  

![](Icons/Code_apply.png)

The **compiler** automatically works in behind when pressing `Apply`.

![](Icons/Code_compile.png)

The **hammer** symbol of the ![Compile button](Icons/Code_Compile_green.png =60x) "Compile" button changes its colour to **green** when compiling was **successful**. 

The **hammer** symbol of the ![Compile button](Icons/Code_Compile_red.png =60x) "Compile" button changes its colour to **red** when compiling was **not successful**. 

In this case an **error message** appears in the [**Log window**](Intorduction.markdown) that is automatically opened when starting SysSon. It will give you some hints about the possible problem. In the example below the command `linlin` was not correctly typed and is indicated by an arrow.

![](Icons/Code_Log-error.png)


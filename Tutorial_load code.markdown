#Coding

This section describes how to use the Synth Graph Code editor to create sonifications to your needs. 

Back to [[Table of Contents|Table of Contents]].

---

##Rough Description

- Open the sonification element in your workspace by clicking the eye button [[Icons/Icon_Eye.png|width=20px]]
- Click the "Edit Synth Graph" button [[Icons/Icon_Edit_Code.png|width=20px]] in the sonification window
- Insert code to the editor
- `Apply` and `Compile` your code 
- Watch the "Log Window" for error messages and hints

##Detailed Description

Starting point for editing **code** is the sonification window you already created in the workspace. Learn how to create a sonification [[here|Tutorial_load sonification]].

The sonification window is an empty mask so far. You are able to fill the mask to your needs by entering code in the [[Synth Graph Code Editor|Introduction]] using the programming language [[ScalaCollider|Glossary]]. Have a look at the [[sonification example|Sonification example]] to get an idea of a working sonification.

Click the "Edit Synth Graph" button [[Icons/Icon_Edit_Code.png|widht=20px]]  to get started with **coding**. 

![](Icons/Code_Sonification-empty.png)

The **Synth Graph Code Editor** will open, which is empty so far. 

![](Icons/Code_Editor-empty.png)

Generate your code by typing it into the **editor** or copy and paste it from some code you established already. Press `Apply` to adopt your code every time you modify it.  

![](Icons/Code_apply.png)

The **compiler** automatically works in behind when pressing `Apply`.

![](Icons/Code_compile.png)

The **hammer** symbol of the compile button [[Icons/Code_Compile_green.png|width=60px]] changes its colour to **green** when compiling was **successful**. 

The **hammer** symbol of the compile button [[Icons/Code_Compile_red.png|width=60px]] changes its colour to **red** when compiling was **not successful**. 

In this case an **error message** appears in the [[Log window|Introduction]] that is automatically opened when starting SysSon. It will give you some hints about the possible problem. In the example below the command `linlin` was not correctly typed and is indicated by an arrow.

![](Icons/Code_Log-error.png)


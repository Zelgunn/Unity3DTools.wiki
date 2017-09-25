# Example - Making a scenario

In this example, we will be using both the Structure and the Triggers editor. Some assets and nodes are part of another project in progress.  

## Table of Contents
1. [Setting up the structure](#setting-up-the-structure)
1. [Setting up the triggers](#setting-up-the-triggers)

## Setting up the structure
First, let's open the Structure editor window:  
![StructureMenu](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/01_StructureWindowMenu.jpg)  

We have a new window, we'll leave most options as is and increase the length of the room:  
![StructureWindow](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/02_StructureEditorWindow.jpg)  

We'll do that two times, resulting in two rooms connected by a door:  
![StructureDefault](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/03_StructureDefault.jpg)  
Note that you change the size, the appearance, the name and the position of the rooms if you want to.

Now, let's import some assets:  
![Assets](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/04_StructureWithAssets.jpg)  

## Setting up the triggers

Like we did for the Structure editor, let's open the Triggers editor:  
![TriggersEditorMenu](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/05_TriggersEditorMenu.jpg)  

In this example, we will lower the light coming from a neon, using the backspace touch, when the player can see the neon. To do that, we first have to create a trigger that we will call "Shut down lights":  
![CreateATrigger](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/06_CreateATrigger.jpg)  
Press the "Create trigger" button to create it.

We then use the ![Modify icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/ModifyIcon.png) Select button to start working on this trigger:  
![Select trigger](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/07_SelectTrigger.jpg)  

We want to lower the lights, so we need an action to do so. Let's go in the Node Browser > Lights > Set light intensity. We press the ![Add](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/AddIcon.png) Add button to create a new action. The action appears in the Routines panel, under "Actions". We use the ![Modify icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/ModifyIcon.png) Select button to parameter it, displaying the node editor:  
![AddAction](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/08_AddAction.jpg)  

We need to specify which light we want to affect, we can do so by drag-and-dropping the light from the Hierarchy to the node:  
![DragDrop](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/09_DragAndDrop.jpg)  
We want the intensity to become 0, so we will leave the "Intensity" field as is.

We only want the light to shut down if the player can see it, so we need a Condition node for that. There are plenty of nodes, especially if you created custom nodes. We will use the filter at the top of the node browser to save some time:  
![Filter](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/10_FilterNodes.jpg)  

We go find "Player can see object" under "Player" in the Node browser, add it, select it and drag the Neon in the "Target" field:  
![AddCondition](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/11_AddCondition.jpg)  

We do the same for the "On keyboard down" (filter: Events, Inputs > On Keyboard down, Key Code: Backspace):  
![AddEvent](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/12_AddEvent.jpg) 

We press play, to try it:  
![LightsOn](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/13a_Play_LightsOn.jpg)  
Because these lights are on by default, they are on when we press play.

We keep looking at the neon and press "Backspace":  
![LightsOff](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Structure-Demo/13b_Play_LightsOff.jpg)  
The light is off, the light component of the neon is separated from what makes it white, so it feels like we just reduced the light intensity. To change that, we could for example add another action that specifically lowers the white of the neon.
# Using the editor

Now that you are familiar with the core concepts of the Editor, let's open it:  
Click the new button under "Window" on the toolbar, called "Triggers editor".
![Open-editor-menu](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Editor/OpenEditor.png)

The editor is divided in four areas:
![Parts of the Editor](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Editor/Parts.png)
## 1. Triggers
The left panel contains the list of all your triggers in the open scene. Two buttons are available per Trigger:
* ![Select icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/ModifyIcon.png) Select : Selects a trigger, showing it in the panel **Routines**
* ![Delete icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/DeleteIcon.png) Delete : Removes the trigger from the scene
You can also create new triggers by filling the text field and pressing "Create trigger". Note that the name of a trigger is unique, and cannot be blank.  
![Triggers-list](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Editor/Triggers-list.png)

## 2. Routines
The top panel contains the list of all the routines in the selected trigger.  
The name of the selected trigger also appears at the top of this panel, and can be changed. The check box "Enabled at start" allows you to disable or enable a trigger at start. A disabled trigger does not check events, but can be run from another trigger. A trigger can also be enabled or disabled at run time.  
![Trigger name](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Editor/Trigger-name.png)

Routines are sorted depending on their type (Event/Condition/Action). Then they are sorted in the "processing order", (first routines are processed first), this is mostly relevant for actions.  
Five buttons are available per routine:
* ![Select icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/ModifyIcon.png) Select : Selects a routine, showing it in the **Node editor**
* ![Duplicate icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/DuplicateIcon.png) Duplicate : The routine is fully duplicated and appended at the end of the list
* ![Move down icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/MoveDownIcon.png) Move down : Move the routine down in the "processing order"
* ![Move up icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/MoveUpIcon.png) Move up : Move the routine up in the "processing order"
* ![Delete icon](https://github.com/Zelgunn/Unity3DTools/blob/master/Triggers%20Editor/Editor/Triggers%20editor/Icons/Buttons/DeleteIcon.png) Delete : Removes the routine from the trigger

![Routines](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Editor/Routines-list.png)
Note : The selected routine is highlighted in green.

You can also rename the routine currently selected with the following text field (at the bottom of this panel):
![Routine name](https://github.com/Zelgunn/Unity3DTools/blob/master/Illustrations/Triggers-Editor/Routine-name.png)

## 3. Node editor

## 4. Node browser
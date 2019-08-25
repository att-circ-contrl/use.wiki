# 4 Tutorial 3 – 3 Level Hierarchy
## 4.1 Description
From the participant’s perspective, this task has no differences from that in Tutorial 2, save that there are now introductory and farewell screens. From the experimenter’s point of view, the hierarchical organization of the task becomes both more complex and much more flexible in this tutorial.
## 4.2 Experiment Creation
### 4.2.1 Overview
This tutorial adds two more Control Levels to the experiment hierarchy. An introductory Slide Level that defines a series of instruction slides before the task, and a main Level that defines the overall experimental structure, passing control to the block Level (and thereby the trial Level).

![pic 3](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.10.07%20PM.png)


### 4.2.2 Creating the new Control Level
In the Unity Editor, create a new script called ControlLevel_Main, and edit it to become a ControlLevel specification. Add the UnityEngine.UI and USE_States namespaces. Add two public GameObject variables for text display. Finally, give this Control Level three States called Intro, MainTask, and Goodbye:

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using USE_States;

public class ControlLevel_Main_Tutorial3_complete : ControlLevel {
    public GameObject textObj, panelObj;
    public int numBlocks = 3, trialsPerBlock = 10;
    public override void DefineControlLevel(){
        State intro = new State("Intro");
        State mainTask = new State("MainTask");
        State goodbye = new State("Goodbye");
        AddActiveStates(new List<State> { intro, mainTask, goodbye });
    }
}
```
We are going to be defining the number of blocks and trials per block from this main level. In general, it is ideal to have all variables that control experimental parameters such as these to be defined at the main experimental level, and their values passed down to lower levels. This means that it is simple for experimental developers to find where these parameters are set, otherwise you will quickly end up with configuration variables being set in many different scripts, which is a nightmare for later editing (trust us!). Thus we will modify the Block Level slightly to have public variables without specified values, that are hidden from view in the Unity Editor (IMPORTANT: these changes are being made in the ControlLevel_Block script!):

```c#
public class ControlLevel_Block: ControlLevel
{
    public GameObject stim1;
    public GameObject stim2;
    public GameObject fbText;
    public GameObject fbPanel;
    [HideInInspector]
    public int numBlocks, numTrials, currentBlock = 1;
    public override void DefineControlLevel()
{
```

Back in the Editor, drag the script onto the ControlLevels object in the scene hierarchy, and in the Inspector for the ControlLevels object and check its Is Main Level box (uncheck the same box for the Block Level). We will reuse the same canvas elements as in the previous tutorial. Drag the FbText and FbPanel canvas objects onto the script’s Text Obj and Panel Obj properties. In the Control Level Name field, enter “Main Level”.
### 4.2.3 Adding instructional slides
In the USE_Core/USE_ControlLevels folder in the Project tab, there is a script called ControlLevel_TextSlides. This is a pre-made control level suitable for displaying simple text slides for instructions. Drag it onto the ControlLevels object in the scene hierarchy, and populate its Text Obj and Panel Obj field with the FbText and FbPanel objects, just as you did for the Main Level.
Now return to the Main Level script and add the following:

```c#
     ControlLevel_TextSlides slideLevel = transform.GetComponent<ControlLevel_TextSlides>();
     slideLevel.slideText = new string[] {"Welcome to our study!\nThank you very much for participating.",
     "In this task you will be shown two objects on each trial. You will have to choose one of them by clicking on it with the mouse.",
     "Wait for the \"Go!\" signal before clicking.", "After clicking, you will get feedback. A green square means your choice was rewarded. A red square means it was not.",
     "Try to learn which object gives the most reward.", "Ask the experimenter if you have any questions, otherwise we will begin the experiment."};
   intro.AddChildLevel(slideLevel);
   intro.SpecifyTermination(() => slideLevel.Terminated, mainTask);
```

Most of this logic is identical to the way we added the Trial Level as a child of the Block Level’s RunTrials State. The only additional thing to consider is that the TextSlides Control Level expects an array of strings to be supplied to its slideText field. Each string in the array will be displayed until the user presses the space button, at which point the next string will be shown, or, if there are no more strings, the Control Level will terminate.
### 4.2.4 Adding the Block and Goodbye Levels
We add the Block Level as a child of the MainTask State, and then add a simple goodbye message to display for two seconds after the blocks are completed:

```c#
      ControlLevel_Block_Tutorial3_complete blockLevel = transform.GetComponent<ControlLevel_Block_Tutorial3_complete>();
blockLevel.numBlocks = numBlocks;
      blockLevel.numTrials = trialsPerBlock;
      mainTask.AddChildLevel(blockLevel);
      mainTask.SpecifyTermination(() => blockLevel.Terminated, goodbye);

      goodbye.AddInitializationMethod(() =>
      {
           textObj.SetActive(true);
           panelObj.SetActive(true);
           textObj.GetComponent<Text>().text = "Thank you very much for your time!";
      });
      goodbye.AddTimer(2f, null);
```

Note the use of the null in the goodbye.AddTimer method. This means that there will be no following state, and the experiment will terminate.
Once again, there is a complete version of the scene and scripts for you to compare your version to, if you encounter any issues.

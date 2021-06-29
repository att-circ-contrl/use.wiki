## 3.1 Description
In this tutorial, we will expand on the task generated in Tutorial 1 by placing the trials into a block structure. Trials will use the ControlLevel_Trial_Tutorial1_extended task, with two objects, probabilistic reward, and changing object locations.
The important element of USE this tutorial introduces is the use of multiple hierarchical Control Levels. This is important enough that we introduce it without adding other new USE components, since using Control Levels in this way is the heart of USE’s power and flexibility.
This tutorial, as with later ones, does not include screenshots or detailed descriptions of steps that repeat elements from Tutorial 1, unless they are introducing some new functionality.
## 3.2 Experiment Creation
### 3.2.1 Overview
We will copy the Tutorial 1 extended trial Control Level, and then create a new Control Level that handles block-specific information. At the end of each block of trials, participants will be given information concerning their performance. There are only two states to this Level: a Trial State, that will pass control to the Trial Control Level, and a Feedback State that will present the feedback screen.

![pic 2](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.08.44%20PM.png)


### 3.2.2 Copying the extended trial adding new Control Level
Copy the contents of the ControlLevel_Trial_extended script (in the Tutorials_Complete folder) and replace the contents of your ControlLevel_Trial script. Make sure to change the name of the class to ControlLevel_Trial at the class definition line:

```c#
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using USE_States;
public class ControlLevel_Trial: ControlLevel
{
```

Click on the ControlLevels object in the scene hierarchy again, and look at the Inspector. Note that the ControlLevel_Trial component is there, but four of its fields are empty. Populate them by dragging the appropriate objects from the scene hierarchy to these fields. Stim1 and Stim2 are the sphere and cube stimuli (the order is irrelevant), and the Go Cue and Fb are the same as in Tutorial 1.
Now create a new script called ControlLevel_Block. As in Tutorial 1, change this script by including the USE_States and UnityEngine.UI namespaces, changing the class’ inheritance to the ControlLevel class instead of MonoBehavior, and delete the Start and Update methods. In the Unity Editor, drag the new Control Level script onto the ControlLevels object in the scene hierarchy. In the ControlLevels inspector, rename it BlockLevel, click Is Main Level, and un- click this for the TrialLevel component.
### 3.2.3 Defining the trial block
Open the new block level script. Declare public stim1 and stim2 GameObjects, numBlocks, numTrials and currentBlock ints, initialize the ControlLevel, create runTrials and blockFb States, and add them to the Control Level’s active States:

```c#
public class ControlLevel_Block : ControlLevel
{
     public GameObject stim1;
     public GameObject stim2;

     public int numBlocks = 3;
     public int numTrials = 20;

     public int currentBlock = 1;

     public override void DefineControlLevel()
     {
        //initialize this Control Level
        InitializeControlLevel();

        //define States within this Control Level
        State runTrials = new State("RunTrials");
        State blockFb = new State("BlockFB");

        AddActiveStates(new List<State> { runTrials, blockFb });
     }
}
```
Now, we want to make the ControlLevel_Trial object the child of the runTrials State. First, we need to access the object, using the GetComponent method. Since both the Block Level and the Trial Level are components of the same ControlLevels object in the hierarchy, they both share the same Transform, so we can refer to the TrialLevel using transform.GetComponent. Then, we use the AddChildLevel method to add this Level as a Child of the runTrials State:

```c#
ControlLevel_Trial trialLevel = transform.GetComponent<ControlLevel_Trial>();
runTrials.AddChildLevel(trialLevel);
```
AddChildLevel is a deceptively simple function, with far-reaching effects. When a child Control Level is added to a parent State using AddChildLevel, the components of the child’s update cycle are run after those of the parent. Specifically, after each of the parent State’s FixedUpdates, the FixedUpdate of the current State of the child Control Level will run, and the same is true of Update and LateUpdate methods. (It is possible to specify methods in a State to be run after its child, but this is not relevant in these tutorials.)
Thus, in this case, whatever State the ControlLevel_Trial is in will run its update methods on each frame, for as long as the ControlLevel_Block is in the runTrials State.      
    
![pic 6](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.09.13%20PM.png)


The runTrials State will initialize by setting the number of trials in a block, resetting the trial count and number correct, then determining which stimulus rewarded will be rewarded. It will terminate as soon as the Trial Control Level terminates, which is to say after all trials in the block have been run: 

```c#
runTrials.AddInitializationMethod(() =>
{
   trialLevel.numTrials = numTrials;
   trialLevel.trialCount = 1;
   trialLevel.numCorrect = 0;

   if (Random.Range(0, 2) == 1)
   {
      stim1.tag = "Target";
      stim2.tag = "NotTarget";
   }else
   {
      stim1.tag = "NotTarget";
      stim2.tag = "Target";
   }
});
runTrials.SpecifyTermination(()=> trialLevel.Terminated == true, blockFb);
```

### 3.2.4 Adding between-block feedback
We want to display a message to our participants between blocks. Start by declaring new fbText and fbPanel GameObjects, just after the stimulus GameObject declarations:

```c#
public class ControlLevel_Block : ControlLevel
{
   public GameObject stim1;
   public GameObject stim2;
   public GameObject fbText;
   public GameObject fbPanel;
```
Return to the Unity Editor, and create two new UI elements inside the FB Canvas object in the hierarchy: a text element called BlockFbText, and a Panel element called BlockFbPanel. The BlockFbPanel should be above the BlockFbText in the hierarchy, as position in the hierarchy determines display order of UI objects, and we want the text to display after the panel, so it shows up on top of it:

![pic 9](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.09.29%20PM.png)

Drag these into their corresponding slots in the Inspector for the ControlLevel_Block component of the ControlLevels object, and set both to inactive (deselect the checkbox at the upper left of their Inspectors). Change the width of the BlockFbText to 800, and its height to 400. While we’re making it look nicer, increase its text font size to 36 and center-justify it.
Now we need to populate the fields of the ControlLevel_Block object. Click on the ControlLevels object in the scene hierarchy, then drag the appropriate scene elements to the Stim1, Stim2, FbText and FbPanel fields of the Block script in the inspector (it does not make any difference whether the sphere is Stim1 and the cube Stim2, or vice versa).
Return to the script, and define the feedback State initialization, which makes the feedback canvas elements visible and prepares a custom message, which differs depending on overall accuracy (which it obtains from the trial Level) and whether this is the final block of the study. Nothing in this is new, from a USE perspective.

```c#
blockFb.AddInitializationMethod(() =>
{
    fbText.SetActive(true);
    fbPanel.SetActive(true);
    float acc = (float)trialLevel.numCorrect / (float)(trialLevel.trialCount - 1);

    string fbString = "You chose correctly on " + (acc * 100).ToString("F0") + "% of 
    trials.\n
";
    if (acc >= 0.7)
    {
        fbString += "Nice Work!\n\nPress the space bar to ";
    }
    else
    {
        fbString += "You could probably get even higher! \n\nPress the space bar to ";
    }
    if (currentBlock < numBlocks)
    {
        fbString += "start the next block.";
    }
    else
    {
        fbString += "finish the experiment.";
    }
    fbText.GetComponent<Text>().text = fbString;
});
```
There are three things we want to do at the end of this feedback State: make both the feedback canvas elements invisible, and iterate the block counter. To do this, we create a new method, outside the DefineControlLevel method.

```c#
private void EndBlock()
{
   fbText.SetActive(false);
   fbPanel.SetActive(false);
   currentBlock++;
}
```

Then we call this new method as part of the termination specification. Remember this should be back inside the DefineControlLevel method:

```c#
blockFb.SpecifyTermination(() => InputBroker.GetKeyDown(KeyCode.Space), runTrials, ()=> EndBlock(
));
```

Any custom method defined elsewhere can be added to a termination, update, or initialization State in this manner, which is often more convenient or understandable than adding all the lines in the State specification.   

![pic 13](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.09.49%20PM.png)

Finally, we add the Control Level termination specification:      

```c#
AddControlLevelTerminationSpecification(() => currentBlock > numBlocks);
```

And with this, we should be able to save, return to the Editor, and run the task.
Once again, there is a Tutorial_complete folder inside the Tutorials_complete folder you have already imported to the project. If the task does not work as expected, try comparing your version to this one.
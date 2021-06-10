# 2 Tutorial 1 – Introduction to Control Levels and States
## 2.1 Description
In this tutorial we will create a very simple experimental task. There is no interaction with other experimental hardware, no writing of data files, and not even blocks of trials – this is as simple as a task can get.
Each trial will consist of four epochs, which will be defined by States in the Control Level. These include:
* Stimulus presentation – a stimulus appears, followed by a brief waiting period.
* Response – a response cue appears, and the participant must use the mouse to click on the stimulus before a timer runs out.
* Feedback – the response cue disappears, and visual feedback is given, indicating that the participant clicked on the stimulus, clicked on something else, or ran out of time.
* Inter-trial interval – the stimulus and feedback disappear, and a brief waiting-period                        
* ensues before the next trial.
* Coding this task introduces several important elements of USE, including:
* creating a Control Level
* adding States to a Control Level
* adding Initialization, Update, and Termination methods to States
* using Timers as Termination method shortcuts
* adding multiple Termination methods to a single state
* using the InputBroker to collect mouse clicks and mouse position
As this is the first tutorial, it goes into much more detail about basic tasks in Unity, and gives much more precise instructions, than the later tutorials.
   
 ![Figure 1. Sketch of the Control level in Tutorial 1](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%203.47.04%20PM.png)
## 2.2 Experiment Creation
### 2.2.1 Overview
This tutorial involves importing the USE_Core scripts to a Unity project, creating a new scene for an experiment, and writing a single script that defines a Control Level with four States, one for each of the trial epochs. It also involves creating several objects in Unity’s scene hierarchy: empty objects used like folders to keep the hierarchy organized, a simple sphere stimulus, and a 2D canvas containing text and image objects which are used as a response cue and feedback signal, respectively. The States are coded to control the visibility and content of these objects, as well as controlling timing and parsing participant input.
### 2.2.2 Creating the tutorial project, importing USE scripts, changing settings
Begin by opening Unity and creating a new Project. Name it USE_Tutorials. Place it wherever you find convenient, and keep the Template as 3D. Open it. In the Project Tab, right click on the Assets folder to create a new sub-folder called _Scripts (the “_” ensures that it will be at the top of the list of contents of Assets, which is useful).
Now add the USE_Core package you downloaded to the _Scripts folder. This can be done either by right-clicking on _Scripts and selecting Import Package / Custom Package and navigating to the appropriate folder on your hard drive, or dragging and dropping the package from the file system, or just double-clicking on the file. You will be presented with a dialogue screen showing the package contents. Make sure they are all selected, and click Import.
Then add the USE_Tutorials_examples package in the same manner.
By default, Unity uses older codebases that do not support the full functionality of USE. To change this, go to the Edit Menu, then select Project Settings / Player. In the Inspector, scroll down to the Configuration heading. Change the Api Compatability Level to .NET 2.0 and the Scripting Runtime Version to .NET 4.x. This will require restarting the editor.
### 2.2.3 Creating a scene and Control Level Script
Next, right-click on the Scenes folder and select Create/Scene. Rename the new scene Tutorial.

![creating a scene ](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.03.41%20PM.png)

We will give this scene a solid background. Click on the Main Camera object in the scene Hierarchy.

![pic3](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.03.55%20PM.png)
In the Inspector to the right of the window, change the Clear Flags option from Skybox to Solid Color. You can then set the Background color to an appropriate shade (we used RGB values of {50,121,88}).

![pic 4](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.04.04%20PM.png)


Then right-click on the _Scripts folder and create a new sub-folder. Rename it Tutorial.

![pic 5](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.04.16%20PM.png)


Create a new C# script inside the new sub-folder and name it ControlLevel_Trial.
### 2.2.4 Setting up the Control Level 
Open the new script. It should look like this:

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ControlLeveL_Trial : Monobehavior {
    // Use this for initialization
    void Start () {

    }
    // Update is called once per frame
    void Update () {

    }
}
```

ControlLevel_Trial is currently a class which inherits from Unity’s MonoBehavior class, but this is not the behavior we want. Change the script by including the USE_States and UnityEngine.UI namespaces, changing ControlLevel_Trial’s inheritance to the ControlLevel class instead of MonoBehavior, and delete the Start and Update methods. The result should look like this:

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using USE_States;

public class ControlLevel_Trial : ControlLevel {
}
```

You will notice that this script already produces an error in the class declaration: “ControlLevel_Trial does not implement inherited abstract member DefineControlLevel.” This is because all Control Levels must include a method called DefineControlLevel, which, as the name implies, is used to define the Control Level’s operation.
DefineControlLevel is an abstract method, which means it requires the override keyword in its declaration. Declare it, define the four trial states, and add them to the Control Level:

```c#
public class ControlLevel_Trial : ControlLevel {
    public override void DefineControlLevel()
    {

        //define States within this Control Level
        State stimOn = new State("StimPres");
        State collectResponse = new State("Response");
        State feedback = new State("Feedback");
        State iti = new State("ITI");
        AddActiveStates(new List<State> { stimOn, collectResponse, feedback, iti });
     }
}
```

Each of the four States is defined with a name string, which will be referenced in debugging and various other types of output. We add them to the Control Level with the AddActiveStates command.
Adding states to Control Levels can be done in several ways. For now, we will simply note that it is possible to add them one at a time, not in a list. So instead of the final line in the previous example, we could have written:

```c#
AddActiveStates(stimOn);
AddActiveStates(collectResponse);
AddActiveStates(feedback);
AddActiveStates(iti);
```

A Control Level is always in one, and only one, State. By default, the initial State is simply the first one that is added (so in either of the examples above, stimOn). This can be overridden with the SpecifyCurrentState command, e.g. if we wanted the experiment to start in the feedback State for some reason:

```c#
SpecifyCurrentState(feedback);
```


However since we want the experiment to start with stimOn, there is no need to do this in the current code.
Next we declare variables that represent the three elements of the scene that will change (the stimulus, the response cue, and feedback objects), and the two task variables we need to keep track of (what the response was, and what the current trial number is). These are all public variables, as they will later need to be accessed by methods outside this Control Level, and thus they are declared inside the class definition but before the DefineControlLevel method:
```c#
public class ControlLevel_Trial : ControlLevel
{
    //scene elements
    public GameObject trialStim;
    public GameObject goCue;
    public GameObject fb;

    //trial variables
    [System.NonSerialized]
    public int trialCount = 1;
    [System.NonSerialized]
    public int response = -1;

    public override void DefineControlLevel()
{
```
The trialCount and response variables are declared as NonSerialized, which has two effects. First, changes to them will not be saved, and they will revert to their default values after closing the application. Second, they will not appear as a property of the Control Level object in Unity’s editor, which is desirable, since we do not need point-and-click access to them.
### 2.2.5 Naming the Control Level, defining stimuli and cues in the Unity Editor
Return to the Unity Editor. In the scene Hierarchy, right click in the empty space to create a new empty object, and name it ControlLevels:

![pic 12](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.06%20PM.png)

Drag the ControlLevel_Trial script onto the ControlLevels object. After clicking on ControlLevels, you can look in the Inspector and see that the script is now a component of the ControlLevels object. It has a field specifying its name, which is currently empty. Give it the name “TrialLevel”:

![pic 13](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.13%20PM.png)

Now we create the three GameObjects needed for this study. This could be done in code, but it is often easier to create simple objects directly in the Unity Editor. In the Hierarchy tab, right-click and create one more empty object. Rename it Stimuli.


![pic 14](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.17%20PM.png)

Then create a UI Canvas, and rename it FB Canvas (note that this also automatically creates an EventSystem object).

![pic 16](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.29%20PM.png)

Drag the ControlLevel_Trial script from the Project tab onto the ControlLevels object in the scene hierarchy. Now when you click on the ControlLevels object, you can see an instance of the script has been added as a component in the Inspector. The three public GameObject variables we declared above are fields of this component and are currently empty.

![pic 17](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.33%20PM.png)


We will now generate the objects to populate them.
Right click on the Stimuli object in the scene hierarchy, and create a new 3D Object/Sphere. Rename it Stim1.

![pic 18](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.39%20PM.png)

Then right-click on the FB Canvas, and create a UI/Text object to be named ResponseCue, and a Raw Image to be named FB.

![pic 19](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.48%20PM.png)


Click on the ControlLevels object again, and drag Stim1, ResponseCue, and FB to the Trial Stim, Go Cue, and Fb fields, respectively, of the ControlLevel_Trial component in the Inspector.

![pic 20](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.05.55%20PM.png)

Click on the ResponseCue object in the scene hierarchy, and in the Inspector edit its Y-position to be -100, its text to read “Go!”, and its alignment to center.

![pic 21](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.06.00%20PM.png)

Finally, click on the FB object, and edit its Y-position to be 50.

![pic 22](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.06.06%20PM.png)

We now have our three GameObjects fully defined. The final step is to set them all to inactive, so they are not visible at the start of the experiment. This is done by unchecking the checkbox at the top left of the inspector for each of the three objects.

![pic 23](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.06.12%20PM.png)

Now, we simply need to write the code to run the rest of the task.
### 2.2.6 The stimOn State
Return to Visual Studio and begin defining the states:

```c#
//Define stimOn State
stimOn.AddStateInitializationMethod(() =>
{
    trialStim.SetActive(true);
    response = -1;
    Debug.Log("Starting trial " + trialCount);
});
stimOn.AddTimer(1f, collectResponse);
```

Here we are defining the initialization and termination of the stimOn state. Note that we do not
define any update functions, because there is nothing that stimOn needs to do on a frame-by-
frame basis.

![pic 25](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.06.24%20PM.png)

The AddStateInitializationMethod command adds a set of methods to the initialization of the stimOn State, which make the stimulus appear, set the value of the response variable to -1, add 1 to the trial count, and print a line of text to the console and log file reporting that the trial has started. The AddTimer method makes a special termination condition to the stimOn State, such that it will terminate after 1 second, and then pass control to the collectResponse State.
There are several important things to consider in this code.
First, what is ()=>? The lambda operator (()=>) is
commonplace in USE, and passes references to functions and variables, rather than the results of functions or the values of variables. This is a subtle distinction, but an incredibly important one.
Consider the Debug.Log line in that snippet of code. If we isolated it, the AddStateInitializationMethod might look like this:

```c#
stimOn.AddStateInitializationMethod(() => Debug.Log("Starting trial " + trialCount);
```

Every time the stimOn State initializes, it will run whatever Initialization methods have been added to it. Which in this case is () => Debug.Log("Starting trial " + trialCount). Debug.Log outputs a line of text to Unity’s console and log files, which consists of the text “Starting trial ” and the integer value of trialCount. So in every Initialization of the stimOn state, it will find the current value of trialCount, and append it to “Starting trial ”. Thus after three trials, the console / log file would read:

```c#
Starting trial 1
Starting trial 2
Starting trial 3
```
But suppose instead we didn’t use the lambda operator:

```c#
stimOn.AddStateInitializationMethod(Debug.Log("Starting trial " + trialCount);
```

In this case, the value of trialCount used will be the value it had at the time of adding the initialization method. It will never be updated, because we have passed the value of trialCount, not a reference to the variable itself. At the time of adding the initialization method, the value of trialCount is 1, and and so after three trials, the console / log file would read:

```c#
Starting trial 1
Starting trial 1
Starting trial 1
```

This is clearly not the behavior we want! This is why we use lambda operators (()=>) throughout USE, to allow us to pass references to actual functions and variables, instead of the current outputs or values of these functions and variables.
Also, in the previous two examples, we wrote the AddStateInitializationMethod slightly differently than in the original code. For all the functions that add methods to USE States, we can either add one line at a time, as in:

```c#
stimOn.AddStateInitializationMethod(() => Debug.Log("Starting trial " + trialCount);
```

or we can combine multiple lines, as we did in the original code:

```c#
stimOn.AddStateInitializationMethod(() =>
{
    trialStim.SetActive(true);
    response = -1;
    Debug.Log("Starting trial " + trialCount);
});
```

There are two basic differences here – when adding multiple lines, they are surrounded with {}, and each line terminates with a semicolon. Note that we could also add these multiple lines one at a time, and so the previous code is functionally identical to this:

```c#
stimOn.AddStateInitializationMethod(() => trialStim.SetActive(true));
stimOn.AddStateInitializationMethod(() => response = -1);
stimOn.AddStateInitializationMethod(() => Debug.Log("Starting trial " + trialCount);
```

It is easier to read and write the combined version, but either is acceptable.
Finally, the AddTimer method is a special way of adding a termination specification to a State:

```c#
stimOn.AddTimer(1f, collectResponse);
```

AddTimer triggers State termination as soon as the duration from the onset time of the first frame in the State to the onset time of the current frame is more than some number of seconds, in this case, 1. Note that decimal values are permitted, but because onset times are only updated once per frame, there is no effective specification of times possible at a granularity of less than one frame duration (16.7 ms on a standard consumer-grade monitor). After termination, AddTimer passes control to the State specified in its second argument, in this case collectResponse State. We will see the generic way of adding termination specifications when we review this state in the following section.

### 2.2.7 The collectResponse State
Add the following after the stimOn code:

```c#
collectResponse.AddStateInitializationMethod(() => goCue.SetActive(true));
collectResponse.AddStateUpdateMethod(() =>
{
    if (InputBroker.GetMouseButtonDown(0))
{
        Ray ray = Camera.main.ScreenPointToRay(InputBroker.mousePosition);
        RaycastHit hit;
        if (Physics.Raycast(ray, out hit))
        {
            if (hit.collider.gameObject == trialStim)
            {
                response = 1;
            }
            else
            {
                response = 0;
            }
         }
         else
         {
            response = 2;
         }
        }
});
collectResponse.AddTimer(5f, feedback);
collectResponse.SpecifyStateTermination(() => response > -1, feedback);
collectResponse.AddStateDefaultTerminationMethod(() => goCue.SetActive(false));
```
The first line makes the response cue visible, just as we made the sphere stimulus visible in stimOn. Then we add response collection handling to collectResponse’s StateUpdate, which you should recall is run once every frame. This requires some more explanation.

![pic 24](https://github.com/att-circ-contrl/use/blob/master/Figures/Screenshot%20(4).png)

 First, the InputBroker is a component of USE that allows for many different forms of input to be specified. For example, if artificial agents are running a task, it allows their output to be treated the same as more standard ways of interacting with a computer. Thus if the participant is a human using a mouse, InputBroker.GetMouseButtonDown(0) checks if the left mouse button is down in precisely the same manner as Unity’s native Input.GetMouseButtonDown(0). (In fact, InputBroker actually calls the native function.) However if an artificial agent is running the task, InputBroker.GetMouseButtonDown(0) will parse the agent’s output in a pre-defined way and check if it includes a simulation of a left mouse button press. Other sources of input could be substituted as needed. For the purposes of this tutorial, then, we could substitute Input for InputBroker, but we suggest using InputBroker where possible to allow for easy substitution between different types of participants and response collection equipment. 

The rest of the Update function is simple. Camera.ScreenPointToRay turns a point on the screen into a Raycast emitted perpendicularly from the camera into the worldspace, and so by doing this under the current mouse position, it will return any colliders that appear at this position on the screen (if you do not know what a raycast is, see the Unity tutorial at https://unity3d.com/learn/tutorials/topics/physics/raycasting). Then, we check to see if the click was on the trial Stimulus. Note that there are two different ways participants could be wrong on a task of this nature: they could click on the wrong object (the first else statement), or they could click on an area of the screen with no objects in it (the second else statement). Since this task only has one object, these are identical for the time being, but we will be expanding later tutorials to include multiple objects, and so we allow for this possibility ahead of time.
The AddTimer here works the same as in the stimOn State. After 5 seconds, control will pass to the feedback State. Note, however, that this is not the ideal way for the collectResponse State to terminate –if a click is made in 1 second, it should end without waiting the whole five seconds. This is what the following line enforces.
The key concept here is that States can have multiple ways of handling termination. Thus the collectResponse State will end if 5 seconds have elapsed since the onset of its first frame, or if Response > -1 (which is to say the user has clicked the left mouse button), whichever happens first.
We previously mentioned that the AddTimer method is a special way of specifying a State termination. The standard way of doing this is using the SpecifyStateTermination method, as we do here:

```c#
collectResponse.SpecifyStateTermination(() => response > -1, feedback);
```

The first argument provides the termination criterion (note it uses a lambda function, otherwise the variable response would always have its initial value of -1, and hence this condition would always be false). The second argument, as with the AddTimer method, specifies the next State.
Now that we have seen a SpecifyStateTermination in action, we can briefly note how the AddTimer method actually works. Each State object has a public StartTimeAbsolute field, which contains the State’s first frame onset time in seconds since the start of the experiment, obtained using Unity’s Time.time function. The following two lines, then, are exactly equivalent:

```c#
collectResponse.AddTimer(5f, feedback);
collectResponse.SpecifyStateTermination(() => Time.time – collectResponse.StartTimeAbsolute >= 5f,
feedback);
```
Finally, the last line of the State definition specifies what happens after either of the termination criteria have been reached, namely the response cue is made invisible:

```c#
collectResponse.AddStateDefaultTerminationMethod(() => goCue.SetActive(false));
```
Note that as “AddStateDefaultTerminationMethod” implies, this line adds a default termination method to collectResponse, which will be run after any termination criteria has been reached that does not have a specified termination method. Since neither the timer nor the response collection criterion specify their own termination method, the default method will be run. However we could instead have the code:

```c#
collectResponse.AddTimer(5f, feedback, () => SomeFunction);
collectResponse.SpecifyStateTermination(() => response > -1, feedback, () => SomeOtherFunction);
```

In this case, SomeFunction will follow five seconds without a mouse click, and SomeOtherFunction will follow a mouse click.
If no default termination method is specified, then the first-specified method is assumed to be the default. Thus the last three lines of this State definition:

```c#
collectResponse.AddTimer(5f, feedback);
collectResponse.SpecifyStateTermination(() => response > -1, feedback);
collectResponse.AddStateDefaultTerminationMethod(() => goCue.SetActive(false));
```

are functionally identical to:

```c#
collectResponse.AddTimer(5f, feedback, () => goCue.SetActive(false));
collectResponse.SpecifyStateTermination(() => response > -1, feedback);
```
In closing this section, we note that a full specification of a State termination involves 4 things: a termination criterion, a termination method, a successor state, and the specification of the initialization method of the successor state. Just as States can have multiple ways of handling termination, they can also have multiple initialization methods. And just as the first-specified termination method is considered the default if no other method is explicitly defined as the default termination method, a State’s first-specified initialization method is considered the default if no other method is explicitly defined as the default initialization method. This is true for all States, in the current task. Further discussion of how to specify complete terminations and initializations will come in a later tutorial.
### 2.2.8 The feedback and iti states
We finish our State definitions with code that should be fairly simple to read by now:

```c#
//Define feedback State
feedback.AddStateInitializationMethod(() =>
{
    fb.SetActive(true);
    Color col = Color.white;
    switch (response)
    {
        case -1:
             col = Color.grey;
             break;
        case 0:
             col = Color.red;
             break;
        case 1:
             col = Color.green;
             break;
        case 2:
             col = Color.black;
             break;
     }
     fb.GetComponent<RawImage>().color = col;
});
feedback.AddTimer(1f, iti, () => fb.SetActive(false));

//Define iti state
iti.AddStateInitializationMethod(() => trialStim.SetActive(false));
iti.AddTimer(2f, stimOn);
```

The feedback State starts by making the feedback square visible, and changing its color depending on the response. Note that there are four possible responses: participants might have not clicked in the full five seconds of the collectResponse State (response = -1), or they might have clicked on the wrong object, right object, or no object (response = 0, 1, or 2, respectively). (As previously noted, there is no wrong object at present, but there will be in future tutorials.) After 1 second, the feedback State terminates, making the feedback square invisible on its final frame, and passes control to the iti state.        

![pic 42](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.08.27%20PM.png)

The iti state simply makes the sphere invisible, and then waits two seconds before iterating the trial counter and passing control back to the stimOn State for the subsequent trial. We now have a complete definition of all States in the Control Level, and a nearly complete task! 
### 2.2.9 Specifying task termination and running the task
The final line of code we need to complete our task definition is:

```c#
AddControlLevelTerminationSpecification(() => trialCount > 5);
```

This defines the termination criterion for the task as a whole – in this case, it will finish after 5 trials.
Now, we return to the Unity Editor. We are almost ready to run the task, the only thing that remains is to click on the ControlLevels object in the scene hierarchy, and click the “Is Main Level” checkbox for the ControlLevel_Trial script component.

![pic 1](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.08.37%20PM.png)

This defines this Control Level as the primary Level in this task, which defines the control flow of the entire experiment. Each USE project must have one, and only one, main level, and they will not run at all if this is not the case.
At this point, we can finally click the play button and test our new task!
### 2.2.10 Troubleshooting and expanding the task
There is a completed Tutorial 1 found in the Tutorials_Completed package. Import this the same way you imported the USE_Core package (either by right-clicking one the Assets folder in the project tab and selecting Import Package / Custom Package, or by dragging and dropping directly from the file system.)
The folder you have just imported contains a Tutorial 1 folder, with a scene and a ControlLevel_Trial_Tutorial1_completed script that should be identical to the scene and script that you have created. If your project is not behaving as expected, try switching to this scene and seeing if you can find any differences between it and your scene, or between the completed script and yours.
There is also a ControlLevel_Trial_Tutorial1_extended script and scene. A number of changes have been made, which we do not review in detail, as they involve no USE-specific details, but it is recommended that you both read the code—changes have been highlighted with comments— and try the altered task, because it will be used in the next tutorial.
The changes include:
* There are now two objects on each trial.
* Feedback is probabilistic: one object is rewarded 85% of the time, the other 15%.
* The rewarded object is determined by means of a tag.
* Durations have been substantially reduced.
* A variable keeps track of the number of correct responses.
* Durations, number of trials, positions, etc, are now set by public variables, that can be edited in the editor or in by other scripts.
To run the altered task, simply switch to the extended scene and press play.

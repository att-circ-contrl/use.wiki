Welcome to the ****using USE - Tutorials**** wiki by The Attention, Circuits and Control Laboratory!
The following tutorials are designed to allow the participant to learn how to utilize the USE interface for their own purposes.

# Table of Contents
## [Tutorial Overview](https://github.com/att-circ-contrl/use/wiki/Tutorial-Overview)
### 1.1 Introduction
### 1.2 Before you start - Unity tutorials
### 1.3 Before you start - Object-oriented programming
### 1.4 Before you start - Download Unity3D
### 1.5 Before you start - Download USE and tutorial files
## [2 Tutorial 1 - Introduction to Control Levels and States](https://github.com/att-circ-contrl/use/wiki/Tutorial-1-%E2%80%93-Introduction-to-Control-Levels-and-States)
### 2.1 Description
### 2.2 Experiment Creation
###### 2.2.1 Overview
###### 2.2.2 Creating the tutorial project, importing USE scripts, changing settings
###### 2.2.3 Creating a scene and Control Level script
###### 2.2.4 Setting up the Control Level 
###### 2.2.5 Naming the Control Level, defining stimuli and cues in the Unity Editor
###### 2.2.6 The stimOn State
###### 2.2.7 The collectResponse State
###### 2.2.8 The feedback and iti states
###### 2.2.9 Specifying task termination and running the task
###### 2.2.10 Troubleshooting and expanding the task
## [3 Tutorial 2 – Multiple Control Levels](https://github.com/att-circ-contrl/use/wiki/3-Tutorial-2-%E2%80%93-Multiple-Control-Levels)
### 3.1 Description
### 3.2 Experiment creation
###### 3.2.1 Overview
###### 3.2.2 Copying the extended trial, adding new Control Level 
###### 3.2.3 Defining the trial block
###### 3.2.4 Adding between-block feedback
## [4 Tutorial 3 - 3 Level Hierarchy](https://github.com/att-circ-contrl/use/wiki/4-Tutorial-3-%E2%80%93-3-Level-Hierarchy)
### 4.1 Description
### 4.2 Experiment Creation
###### 4.2.1 Overview
###### 3.2.4 Creating the new Control Level
###### 3.2.4 Adding instructional slides
###### 3.2.4 Adding the Block and Goodbye Levels
## [5 Tutorial 4 - Data management](https://github.com/att-circ-contrl/use/wiki/5-Tutorial-4-%E2%80%93-Data-Management)
### 5.1 Description
### 5.2 Experiment Creation
###### 5.2.1 Creating the DataControllers
###### 5.2.2 Defining Block Data
###### 5.2.3 Defining Trial Data
###### 5.2.4 Initializing DataControllers
###### 5.2.5 Adding AppendData and WriteData methods
###### 5.2.6 Timing data note
## [6 Tutorial 5 – Configuring experimental sessions with initialization screens and text files](https://github.com/att-circ-contrl/use/wiki/6-Tutorial-5-%E2%80%93-Configuring-experimental-sessions-with-initialization-screens-and-text-files)
### 6.1 Description
### 6.2 Experiment Creation
###### 6.2.1 Preparing the initialization screen
###### 6.2.2 Preparing a configuration file
###### 6.2.3 Accessing configuration information in scripts
## [7 Tutorial 6 – Moving Stimuli and a Frame Data File](https://github.com/att-circ-contrl/use/wiki/7-Tutorial-6-%E2%80%93-Moving-Stimuli-and-a-Frame-Data-File)
## [8 Tutorial 7 – Dual Display Setup and the Experimenter View](https://github.com/att-circ-contrl/use/wiki/8-Tutorial-7-%E2%80%93-Dual-Display-Setup-and-the-Experimenter-View/_edit)
## 9 Tutorial 8 - Connecting to an Eyetracker 
## 10 Tutorial 9 - Connecting to the USE SyncBox
## 11 Tutorial 10 - AI Interface
### 11.1 Description
### 11.2 Experiment Creation
###### 11.2.1 Task Code  
###### 11.2.2 AI Player
###### 11.2.3 AI Interface - Functions
###### 11.2.4 AI Interface
### 11.3 Python AI Agent 
###### 11.3.1 USE AI Client
###### 11.3.2 Sample AI Agent
# 1 Tutorial Overview
## 1.1 Introduction
Each of the tutorials presented here is intended to introduce important aspects of the Unified Suite for Experiments (USE). They are intended to be worked through in sequence, as each step builds on the previous one. By the end, you should be capable of developing a fully-fledged dynamic experiment of your own in USE.
## 1.2 Before you start – Unity tutorials
It is possible to complete these tutorials without having any knowledge of Unity3D. However if you have no knowledge of Unity you will benefit from working through some of the the excellent Unity-specific tutorials at https://unity3d.com/learn/tutorials beforehand. In particular, Roll-a-Ball is a very good introduction to the basic tools and concepts. The Interactive Tutorials, Space Shooter, and Raycast tutorials are also recommended, as they cover material that is pertinent to USE.
## 1.3 Before you start – Object-oriented programming
C# is a highly object-oriented language, and both Unity3D and USE use object-oriented programming (OOP) extensively. It is not required that you have a complete understanding of OOP principles to develop an experiment, but it is worthwhile reading some introductions to the basic concepts if you do not have an OOP background (cf. https://en.wikipedia.org/wiki/Object- oriented_programming, https://www.codeproject.com/Articles/22769/Introduction-to-Object- Oriented-Programming-Concep).
These tutorials will repeatedly refer to “objects” in Unity3D scripts, which are not necessarily anything resembling objects in the virtual world of an experiment (though they may be), but rather are simply objects in an OOP sense. For example, a single epoch of a trial, such as the feedback period, will be an object of class State, and all objects of type State have all the properties of Unity’s Monobehavior class. That is to say a given trial state is an instantiation of the State class, which inherits from Unity’s Monobehavior class. If you do not understand the general meaning of the italicized phrase, it may be difficult to understand the rationale behind some of the code needed to run experiments in USE, and it may be worth reading up more on OOP .
## 1.4 Before you start – Download Unity3D
Unity is available for download at https://store.unity.com. Use the Personal plan, which is free, unless your lab makes over $100,000 (US) in sales a year (in which case, why on earth are you still coding experiments?). The standard install package (Unity Editor and Visual Studio) is sufficient for most purposes, along with whichever additional platform’s build support you require. There is no need to download the documentation, unless you plan to work without a connection to the internet, as Unity’s documentation is all available online and updated regularly.
## 1.5 Before you start – Download USE and tutorial files
To complete these tutorials, you will need the USE_Core package, and the USE_Tutorial package, both available at https://github.com/att-circ-contrl/use.
# 2 Tutorial 1 – Introduction to Control Levels and States
## 2.1 Description
In this tutorial we will create a very simple experimental task. There is no interaction with other experimental hardware, no writing of data files, and not even blocks of trials – this is as simple as a task can get.
Each trial will consist of four epochs, which will be defined by States in the Control Level. These include:
* Stimulus presentation – a stimulus appears, followed by a brief waiting period.
* Response – a response cue appears, and the participant must use the mouse to click on the
* stimulus before a timer runs out.
* Feedback – the response cue disappears, and visual feedback is given, indicating that the
* participant clicked on the stimulus, clicked on something else, or ran out of time.
* Inter-trial interval – the stimulus and feedback disappear, and a brief waiting period
* ensues before the next trial.
* Coding this task introduces several important elements of USE, including:
* creating a Control Level
* adding States to a Control Level
* adding Initialization, Update, and Termination
* methods to States
* using Timers as Termination method shortcuts
* adding multiple Termination methods to a single
* state
* using the InputBroker to collect mouse clicks and
* mouse position
As this is the first tutorial, it goes into much more detail about basic tasks in Unity, and gives much more precise instructions, than the later tutorials.
## 2.2 Experiment Creation
###### 2.2.1 Overview
This tutorial involves importing the USE_Core scripts to a Unity project, creating a new scene for an experiment, and writing a single script that defines a Control Level with four States, one for each of the trial epochs. It also involves creating several objects in Unity’s scene hierarchy: empty objects used like folders to keep the hierarchy organized, a simple sphere stimulus, and a 2D canvas containing text and image objects which are used as a response cue and feedback signal, respectively. The States are coded to control the visibility and content of these objects, as well as controlling timing and parsing participant input.
###### 2.2.2 Creating the tutorial project, importing USE scripts, changing settings
Begin by opening Unity and creating a new Project. Name it USE_Tutorials. Place it wherever you find convenient, and keep the Template as 3D. Open it. In the Project Tab, right click on the Assets folder to create a new sub-folder called _Scripts (the “_” ensures that it will be at the top of the list of contents of Assets, which is useful).
Now add the USE_Core package you downloaded to the _Scripts folder. This can be done either by right-clicking on _Scripts and selecting Import Package / Custom Package and navigating to the appropriate folder on your hard drive, or dragging and dropping the package from the file system, or just double-clicking on the file. You will be presented with a dialogue screen showing the package contents. Make sure they are all selected, and click Import.
By default, Unity uses older codebases that do not support the full functionality of USE. To change this, go to the Edit Menu, then select Project Settings / Player. In the Inspector, scroll down to the Configuration heading. Change the Api Compatability Level to .NET 2.0 and the Scripting Runtime Version to .NET 4.x. This will require restarting the editor.
###### 2.2.3 Creating a scene and Control Level Script
Next, right-click on the Scenes folder and select Create/Scene. Rename the new scene Tutorial.
We will give this scene a solid background. Click on the Main Camera object in the scene Hierarchy.

[Insert Pic]


In the Inspector to the right of the window, change the Clear Flags option from Skybox to Solid 

[Insert Pic]


Color. You can then set the Background color to an appropriate shade (we used RGB values of {50,121,88}).

[Insert Pic]


Then right-click on the _Scripts folder and create a new sub-folder. Rename it Tutorial.

[Insert Pic]


Create a new C# script inside the new sub-folder and name it ControlLevel_Trial.
###### 2.2.4 Setting up the Control Level 
Open the new script. It should look like this:

[Insert Pic]


ControlLevel_Trial is currently a class which inherits from Unity’s MonoBehavior class, but this is not the behavior we want. Change the script by including the USE_States and UnityEngine.UI namespaces, changing ControlLevel_Trial’s inheritance to the ControlLevel class instead of MonoBehavior, and delete the Start and Update methods. The result should look like this:

[Insert Pic]

You will notice that this script already produces an error in the class declaration: “ControlLevel_Trial does not implement inherited abstract member DefineControlLevel.” This is because all Control Levels must include a method called DefineControlLevel, which, as the name implies, is used to define the Control Level’s operation.
DefineControlLevel is an abstract method, which means it requires the override keyword in its declaration. Declare it, define the four trial states, and add them to the Control Level:

[Insert Pic]


Each of the four States is defined with a name string, which will be referenced in debugging and various other types of output. We add them to the Control Level with the AddActiveStates command.
Adding states to Control Levels can be done in several ways. For now, we will simply note that it is possible to add them one at a time, not in a list. So instead of the final line in the previous example, we could have written:

[Insert Pic]

A Control Level is always in one, and only one, State. By default, the initial State is simply the first one that is added (so in either of the examples above, stimOn). This can be overridden with the SpecifyCurrentState command, e.g. if we wanted the experiment to start in the feedback State for some reason:

[Insert Pic]

However since we want the experiment to start with stimOn, there is no need to do this in the current code.
Next we declare variables that represent the three elements of the scene that will change (the stimulus, the response cue, and feedback objects), and the two task variables we need to keep track of (what the response was, and what the current trial number is). These are all public variables, as they will later need to be accessed by methods outside this Control Level, and thus they are declared inside the class definition but before the DefineControlLevel method:

[Insert Pic]

The trialCount and response variables are declared as NonSerialized, which has two effects. First, changes to them will not be saved, and they will revert to their default values after closing the application. Second, they will not appear as a property of the Control Level object in Unity’s editor, which is desirable, since we do not need point-and-click access to them. Return to the Unity Editor. In the scene Hierarchy, right click in the empty space to create a new empty object, and name it ControlLevels:


[Insert Pic]

Drag the ControlLevel_Trial script onto the ControlLevels object. After clicking on ControlLevels, you can look in the Inspector and see that the script is now a component of the ControlLevels object. It has a field specifying its name, which is currently empty. Give it the name “TrialLevel”:

[Insert Pic]

Now we create the three GameObjects needed for this study. This could be done in code, but it is often easier to create simple objects directly in the Unity Editor. In the Hierarchy tab, right-click and create one more empty object. Rename it Stimuli.


[Insert Pic]

Then create a UI Canvas, and rename it FB Canvas (note that this also automatically creates an EventSystem object).

[Insert Pic]

Drag the ControlLevel_Trial script from the Project tab onto the ControlLevels object in the scene hierarchy. Now when you click on the ControlLevels object, you can see an instance of the script has been added as a component in the Inspector. The three public GameObject variables we declared above are fields of this component and are currently empty.

[Insert Pic]

We will now generate the objects to populate them.
Right click on the Stimuli object in the scene hierarchy, and create a new 3D Object/Sphere. Rename it Stim1.


[Insert Pic]

Then right-click on the FB Canvas, and create a UI/Text object to be named ResponseCue, and a Raw Image to be named FB.

[Insert Pic]

Click on the ControlLevels object again, and drag Stim1, ResponseCue, and FB to the Trial Stim, Go Cue, and Fb fields, respectively, of the ControlLevel_Trial component in the Inspector.

[Insert Pic]

Click on the ResponseCue object in the scene hierarchy, and in the Inspector edit its Y-position to be -100, its text to read “Go!”, and its alignment to center.


[Insert Pic]

Finally, click on the FB object, and edit its Y-position to be 50.

[Insert Pic]

We now have our three GameObjects fully defined. The final step is to set them all to inactive, so they are not visible at the start of the experiment. This is done by unchecking the checkbox at the top left of the inspector for each of the three objects.

[Insert Pic]

Now, we simply need to write the code to run the rest of the task.
Return to Visual Studio and begin defining the states:

[Insert Pic]

Here we are defining the initialization and termination of the stimOn state. Note that we do not
define any update functions, because there is nothing that stimOn needs to do on a frame-by-
frame basis.
                                                                                    [Insert Pic]
The AddStateInitializationMethod command adds a set of methods to the initialization of the stimOn State, which make the stimulus appear, set the value of the response variable to -1, add 1 to the trial count, and print a line of text to the console and log file reporting that the trial has started. The AddTimer method makes a special termination condition to the stimOn State, such that it will terminate after 1 second, and then pass control to the collectResponse State.
There are several important things to consider in this code.
First, what is ()=>? The lambda operator (()=>) is
commonplace in USE, and passes references to functions and variables, rather than the results of functions or the values of variables. This is a subtle distinction, but an incredibly important one.
Consider the Debug.Log line in that snippet of code. If we isolated it, the AddStateInitializationMethod might look like this:

[Insert Pic]

Every time the stimOn State initializes, it will run whatever Initialization methods have been added to it. Which in this case is () => Debug.Log("Starting trial " + trialCount). Debug.Log outputs a line of text to Unity’s console and log files, which consists of the text “Starting trial ” and the integer value of trialCount. So in every Initialization of the stimOn state, it will find the current value of trialCount, and append it to “Starting trial ”. Thus after three trials, the console / log file would read:

[Insert Pic]

But suppose instead we didn’t use the lambda operator:


[Insert Pic]

In this case, the value of trialCount used will be the value it had at the time of adding the initialization method. It will never be updated, because we have passed the value of trialCount, not a reference to the variable itself. At the time of adding the initialization method, the value of trialCount is 1, and and so after three trials, the console / log file would read:

[Insert Pic]

This is clearly not the behavior we want! This is why we use lambda operators (()=>) throughout USE, to allow us to pass references to actual functions and variables, instead of the current outputs or values of these functions and variables.
Also, in the previous two examples, we wrote the AddStateInitializationMethod slightly differently than in the original code. For all the functions that add methods to USE States, we can either add one line at a time, as in:

[Insert Pic]

or we can combine multiple lines, as we did in the original code:

[Insert Pic]

There are two basic differences here – when adding multiple lines, they are surrounded with {}, and each line terminates with a semicolon. Note that we could also add these multiple lines one at a time, and so the previous code is functionally identical to this:

[Insert Pic]

It is easier to read and write the combined version, but either is acceptable.
Finally, the AddTimer method is a special way of adding a termination specification to a State:

[Insert Pic]

AddTimer triggers State termination as soon as the duration from the onset time of the first frame in the State to the onset time of the current frame is more than some number of seconds, in this case, 1. Note that decimal values are permitted, but because onset times are only updated once per frame, there is no effective specification of times possible at a granularity of less than one frame duration (16.7 ms on a standard consumer-grade monitor). After termination, AddTimer passes control to the State specified in its second argument, in this case collectResponse State. We will see the generic way of adding termination specifications when we review this state in the following section.

###### 2.2.7 The collectResponse State
Add the following after the stimOn code:
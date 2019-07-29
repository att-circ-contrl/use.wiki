Welcome to the ****using USE - Tutorials**** wiki by The Attention, Circuits and Control Laboratory!
The following tutorials are designed to allow the participant to learn how to utilize the USE interface for their own purposes.

# Table of Contents
##  1   Tutorial Overview
### 1.1 Introduction
### 1.2 Before you start - Unity tutorials
### 1.3 Before you start - Object-oriented programming
### 1.4 Before you start - Download Unity3D
### 1.5 Before you start - Download USE and tutorial files
## 2    Tutorial 1 - Introduction to Control Levels and States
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
## 3   Tutorial 2 - Multiple Control Levels
### 3.1 Description
### 3.2 Experiment creation
###### 3.2.1 Overview
###### 3.2.2 Copying the extended trial, adding new Control Level 
###### 3.2.3 Defining the trial block
###### 3.2.4 Adding between-block feedback
## 4   Tutorial 3 - 3 Level Hierarchy
### 4.1 Description
### 4.2 Experiment Creation
###### 4.2.1 Overview
###### 3.2.4 Creating the new Control Level
###### 3.2.4 Adding instructional slides
###### 3.2.4 Adding the Block and Goodbye Levels
## 5   Tutorial 4 - Data management
### 5.1 Description
### 5.2 Experiment Creation
###### 5.2.1 Creating the DataControllers
###### 5.2.2 Defining Block Data
###### 5.2.3 Defining Trial Data
###### 5.2.4 Initializing DataControllers
###### 5.2.5 Adding AppendData and WriteData methods
###### 5.2.6 Timing data note
## 6  Tutorial 5 - Configuring experimental sessions with initialization screens and text files
### 6.1 Description
### 6.2 Experiment Creation
###### 6.2.1 Preparing the initialization screen
###### 6.2.2 Preparing a configuration file
###### 6.2.3 Accessing configuration information in scripts
## 7 Tutorial 6 - Moving Stimuli and a Frame Data File
## 8 Tutorial 7 - Dual Display Setup and the Experimenter View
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
• Stimulus presentation – a stimulus appears, followed by a brief waiting period.
• Response – a response cue appears, and the participant must use the mouse to click on the
stimulus before a timer runs out.
• Feedback – the response cue disappears, and visual feedback is given, indicating that the
participant clicked on the stimulus, clicked on something else, or ran out of time.
• Inter-trial interval – the stimulus and feedback disappear, and a brief waiting period
ensues before the next trial.
Coding this task introduces several important elements of USE, including:
• creating a Control Level
• adding States to a Control Level
• adding Initialization, Update, and Termination
methods to States
• using Timers as Termination method shortcuts
• adding multiple Termination methods to a single
state
• using the InputBroker to collect mouse clicks and
mouse position
As this is the first tutorial, it goes into much more detail about basic tasks in Unity, and gives much more precise instructions, than the later tutorials.

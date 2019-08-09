# 5 Tutorial 4 – Data Management
## 5.1 Description
Nothing at all changes from the participant’s perspective in this tutorial, and we do not add any States or Control Levels. However, a critical aspect of the experimenter’s trade is introduced: saving data. Specifically, we will create two data files, one where each line represents the important data from a given trial, and one where each line summarizes a given block.
## 5.2 Experiment Creation
### 5.2.1 Creating the DataControllers
Create a new empty object in the scene hierarchy, and name it DataControllers. Give it two new script components, named DataController_Block and DataController_Trial. Both of these scripts should be edited to include the USE_Data namespace, and to inherit from the DataController class. Furthermore, just as all Control Levels need to include an overridden DefineControlLevel method, all DataControllers need to include an overridden DefineDataController method:

![pic 3](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.10.38%20PM.png)

DataController is a powerful class that automates a great deal of experimental data handling. It outputs tab-delimited text files where each column represents a particular variable of interest (or output of a function), and each line contains the value of each of the variables at a particular moment in the experiment.
### 5.2.2 Defining Block Data
For the block data file, we want to keep track of a number of things. What block number are we currently in? Which trials were part of this block? What was the proportion of correct answers on these trials, and what was the proportion of rewarded answers (recall that participants are given imperfect feedback, and so may be unrewarded for correct answers, or rewarded for incorrect ones). Finally, how long did the block take?
To know which trials are part of each block, we will add public variables to the Block Level that track this information. First, we declare firstTrial and lastTrial variables (IMPORTANT: this is in the Block Level file):

![pic 4](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.10.47%20PM.png)

The firstTrial will be assigned its value in the runTrials.AddInitializationMethod, when the block begins:

![pic 5](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.10.54%20PM.png)

And the lastTrial will be assigned its value in the runTrials.SpecifyTermination, when the block ends:

![pic 6](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.10.59%20PM.png)

Now we return the the DataController_Block file, and define the information we want to record. The block data controller will need access to variables stored in both the block and trial Control Levels. So we begin the DefineDataController method by providing references to those Levels (IMPORTANT: this is in the DataController_Block file):

![pic 7](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.11.03%20PM.png)


Here we use GameObject.Find and GetComponent methods to reference these Levels. However we could also have made public fields of the ControlLevel_Block and ControlLevel_Trial types, and populated them by dragging the Control Level objects into their fields in the Unity Editor. Either method is equivalent (and there are other ways of accomplishing the same goal). By using this script-based method, however, we protect against references being lost in the Unity Editor when scripts or objects are copied, a problem you may have already encountered in previous tutorials. The downside is that we cannot be sure at compile time that the GameObject ControlLevels actually exists, or that it has a Component called ControlLevel_Block or ControlLevel_Trial. We leave it to you to determine which method you prefer.
To include data in a data file, we use the AddDatum method:

![pic 8](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.11.08%20PM.png)

AddDatum has two arguments, first a string which will be used as the title of the data column, and then the actual variable or function to be tracked. As with adding methods to States, we use the lambda operator (() =>) in order to ensure that we will have access to the changing values of each of these variables. Note that the final two datum definitions use simple functions rather than single variables. Otherwise all these AddDatum commands are essentially the same, each defines a column of the data file.

Finally, we want to include some timing information. The USE DataController class has a simple way of keeping track of the timing information of each State in a Control Level, using a method called AddStateTimingData:

![pic 9](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.11.15%20PM.png)


AddStateTimingData requires a Control Level as its first argument, which specifies which level’s timing will be tracked. Here we also include an optional second argument, which specifies which timing information we wish to track for each state. This needs to be in the form of an array or list of strings, as there are multiple possible things we might include. Here, for each State in the Block Level, we will only record its duration. If we do not include the optional argument, we would also record Start and End frame numbers for each state, as well as their Start and End times in two ways: relative to the start of the experiment, and relative to a user- specified starting time which can be updated during the experiment. However we have no particular interest in recording this information, and so we record only the Duration here. Note that since the Block Level has two States, we will record two durations for each block.
### 5.2.3 Defining Trial Data
There are more variables to record at the Trial Level, but doing so does not introduce any new USE-specific coding principles. Thus we present the entire contents of the DataController_Trial’s DefineDataController method at once:

![pic 10](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.01.14%20PM.png)


There are a few things worth noting here. First, the target status of each stimulus is determined using the conditional operator ?, which is set to return 1 if the stimulus has the tag “Target” and 0 if it does not. Second, we store both the stimuli’s position in the worldspace and their position on the screen. The latter uses Unity’s WorldToScreenPoint method. Finally, note that we include three different types of timing information: each state’s duration, as we did with the block data, and also its first and last frame.
### 5.2.4 Initializing Data Controllers
In keeping with the principle that experiment parameters should be specified by the Main Control Level, we will make some modifications to the ControlLevel_Main script that specify as much of the data control characteristics as possible. First, we add two public variables:

![pic 11](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.01.27%20PM.png)


The dataPath string should be specified to point to a desired location on your hard drive. Also, by using a storeData Boolean, we can easily stop recording data during debugging.
Next, still in the ControlLevel_Main script, we specify important data controller parameters in the DefineControlLevel method:

![pic 12](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.01.36%20PM.png)

This specifies whether data will be recorded at all (storeData), the folder it will be recorded in (dataPath), and the name of the data file (the fileName fields). Finally, it specifies which data controllers will be accessible by the Block and Trial Levels. This final step should throw an error, as we have not yet edited these levels to incorporate data controllers.
We will now fix this error. In the ControlLevel_Block script, add a public block data controller:

![pic 13](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.01.42%20PM.png)

Do the same in the ControlLevel_Trial script:

![pic 15](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.01.48%20PM.png)

The errors in the Main Level should now be taken care of. All that remains is to actually control the reading and writing of data in the Block and Trial Levels.
### 5.2.5 Adding AppendData and WriteData methods
Most activity of DataControllers is governed by two methods: AppendData and WriteData. AppendData goes through all the variables tracked by the DataController, and adds their current values to a buffer. WriteData appends this buffer to a file on the computer, and then empties the buffer. By default, if the buffer contains more than 100 lines, WriteData is automatically called.
In the current task, AppendData and WriteData are always called together, however this is not always desirable. In future tutorials, we will see examples of data that is updated multiple times
per second using the AppendData method, but which is written far less often. For example, we want to append the position of moving objects once per frame, but we will only write these data once per trial, to avoid flooding the system with too-frequent write commands.
In the ControlLevel_Block script, we simply add the two methods to the EndBlock method:

![pic 16](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.01.54%20PM.png)


This means that every time the EndBlock method is called (which occurs during the termination of the blockFb State), the current values of each of the Datum objects defined in the DataController_Block script will be appended to the data buffer, and this will be written to the block data file.
Similarly, we add the same two methods to the Trial Level’s iti State termination method:

![pic 17](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-07-31%20at%204.10.59%20PM.png)


Thus at the end of each trial, a new line of trial data will be added to the trial data file.
At this point, your experiment should run as in the previous tutorial, but keep track of data of interest. Check that the two data files are being added to the path you specified, and verify that their data is interpretable. As with previous tutorials, a complete scene and scripts are provided.
### 5.2.6 Timing data note
There is a wrinkle in State timing data that does not affect commands but is worth noting to understand the resulting data. The duration of a State is defined as the time from the onset of its first frame to the offset of its final frame. However this means that this duration cannot be calculated during this final frame, and thus is actually calculated at the start of the following frame. This is automatically taken care of by the DataController class: if you request it to track State durations, it delays appending and writing these data until the frame after the State ends, but all other data types are appended on the requested frame.
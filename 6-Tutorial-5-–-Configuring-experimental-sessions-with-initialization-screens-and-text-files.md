6 Tutorial 5 – Configuring experimental sessions with initialization screens and text files
## 6.1 Description
Once again, the participant’s task does not change in this tutorial, and we do not add States or Control Levels. Here, we are concerned with aspects of an experiment that might change between sessions. For example the session number, subject identifier, or experimental condition might all change from one session to the next. It is not appropriate to make these changes in code, because we want this to remain stable throughout an experiment.
USE has three ways to configure experimental sessions. First, an initialization screen that appears at the beginning of an experiment, which displays fields that can be directly edited. In this tutorial, we will use this to input a subject identifier, and select two file paths: one to a data storage folder, and one to a configuration text file. The second way of configuring experimental sessions is using text files such as the one that our initialization screen points to. We will use one of these files to configure experimental variables such as the duration of different trial epochs, the number of trials in a block, and the number of blocks in a session. Finally, the third way of configuring a session is using a JSON file, which allows variables of any class, regardless of complexity, to be stored, provided an appropriate class is defined elsewhere in the experiment. These are beyond the scope of the present tutorials.
In general, the initialization screen is only used for fairly simple configurations (among other issues, at present it only allows for strings to be input), and to identify paths. The standard text files and JSON files are used for configuring many different variables, and allow for more complex possibilities.
## 6.2 Experiment creation
### 6.2.1 Preparing the initialization screen
In the scene hierarchy tab, right-click and select UI/Canvas to create a new canvas. Call this Init Canvas. In the Project tab, navigate to _Scripts/USE_Modules/Initialization Screen. Drag the InitializationScreen prefab to the scene hierarchy and make it a child of the Init Canvas.

![pic 5](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.05%20PM.png)

Now click on the ControlLevels object, and drag the InitializationScreen from the scene hierarchy to the Init Screen field of the ControlLevel_Main component. Do not drag the prefab from the Project tab to this screen – make sure it is the new object you have just created in the scene hierarchy. (Alternatively, click on the selection button to the right of this field and select the InitializationScreen through the ensuing dialogue.)
By adding an InitializationScreen object to a Control Level, a new State is added to the Level that runs prior to all others. It terminates when the user presses a confirmation button, and the user-defined States begin.Initialization Screens can display two lists with user-definable elements – one of strings, one of file paths. We will add a string for the subject identifier. Expand the Initialization Screen object in the hierarchy, and expand the List object inside it. The List contains two objects: SessionDetails and LocateFile. Start by clicking on SessionDetails.

![pic 6](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.10%20PM.png)

In the Inspector for the SessionDetails object, there is a script component with an Item Labels field. Set the size of this to 1, and an Element 0 will appear below this. Enter “Subject ID” into the Label field, and the Element 0 will change its name to the same string.

![pic 7](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.13%20PM.png)


Now when the experiment starts, there will be a single field for a string to be entered, with the label “Subject ID”.
Entering file paths works similarly. Click on the LocateFile object in the hierarchy, and find the Locate File script component in the inspector. Change the Size field of the Files list to 2, and Elements 0 and 1 will appear below. Change the name of the first to “Data Path”, and select the Is Folder checkbox. Change the name of the second to “Config File”, and do not select the checkbox.

![pic 8](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.16%20PM.png)


One final piece of setup is necessary for the initialization screen. Select it in the scene hierarchy, and in the Init Screen script component in the inspector, change the size of the Disable On Start and Enable on Confirm fields to 1. Add the FB Canvas to both lists.

![pic 9](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.20%20PM.png)


Now when the experiment starts, the FB Canvas will be disabled and thus will not be able to block the Init Canvas. Once the user presses “Confirm” on the initialization screen, however, the FB Canvas will be re-enabled.
### 6.2.2 Preparing a configuration file
There are quite a few variables in the experiment whose values are hard-coded. We want these to be accessible to the experimenter without having to re-code the experiment, so we will store them in a text file. Open a text editor (e.g. TextEdit on a Mac, Notepad on Windows). Save the file as raw text to an appropriate location, with a name like “TutorialConfig.txt”.
Lines in a config file that begin with two forward slashes (“//”, with no quotation marks) will be ignored, so you can add comments to your files. Each variable takes one line, and consists of three elements, separated by tabs. First, the variable type (string, int, etc). Second, the name you wish to assign, and third, the value. Currently the config file reader will accept the four basic variable types in C# (string, bool, int, float), lists of all these types, arrays of all these types, and a number of other custom classes. It is easy to add more if needed. For this tutorial, we only need the basic types. We want to add all the variables whose values are currently hard-coded. The result should look something like this:

![pic 10](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.24%20PM.png)

### 6.2.3 Accessing configuration information in scripts
Add public SessionDetails and LocateFile objects to the Main Level:

```c#
public SessionDetails sessionDetails;
public LocateFile locateFile;
```

These need to be populated in Unity’s inspector, either by dragging their corresponding objects from the scene or clicking the button to the right of the fields and using the selection dialogue.

![pic 12](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.31%20PM.png)

We will now add an Initialization method to the first State in the Main Level, accessing the values from the Initialization Screen and the configuration file, and applying these to the appropriate variables:

```c#
intro.AddInitializationMethod(() =>
{
    string dataPath = locateFile.GetPath("Data Path");
    string configPath = locateFile.GetPath("Config File");
    ConfigReader.ReadConfig("exptConfig", configPath);

    bool storeData = ConfigReader.Get("exptConfig").Bool["storeData"];
    blockData.storeData = storeData;
    trialData.storeData = storeData;
    blockData.folderPath = dataPath;
    trialData.folderPath = dataPath;
    string participantID = sessionDetails.GetItemValue("Participant ID");
    blockData.fileName = participantID + "_BlockData.txt";
    trialData.fileName = participantID + "_TrialData.txt";
    blockData.CreateFile();
    trialData.CreateFile();
    blockLevel.numBlocks = ConfigReader.Get("exptConfig").Int["numBlocks"];
    blockLevel.numTrials = ConfigReader.Get("exptConfig").Int["numTrials"];
    trialLevel.stimOnDur = ConfigReader.Get("exptConfig").Float["stimOnDur"];
    trialLevel.responseMaxDur = ConfigReader.Get("exptConfig").Float["responseMaxDur"];
    trialLevel.fbDur = ConfigReader.Get("exptConfig").Float["fbDur"];
    trialLevel.itiDur = ConfigReader.Get("exptConfig").Float["itiDur"];
    trialLevel.posRange = ConfigReader.Get("exptConfig").Float["posRange"];
    trialLevel.minDistance = ConfigReader.Get("exptConfig").Float["minDistance"];
   trialLevel.rewardProb = ConfigReader.Get("exptConfig").Float["rewardProb"];
});
   intro.AddChildLevel(slideLevel);
   intro.SpecifyTermination(() => slideLevel.Terminated, mainTask);
```

The path provided by any LocateFile object can be accessed using the GetPath method. Note that the string argument must be exactly the same as the Name field in the LocateFile object. These data path strings can then be used however they are needed, in our case to point to the the configuration file to be read, and to set the Data Controllers’ data paths.

We then use the ReadConfig method to parse the configuration text file. This takes two arguments, one a string that will be used to refer to the collection of parsed variables from a file, and the second a string pointing to the file itself. One can thus have multiple configuration files if desired, so long as they are all referred to by a unique string. In order to access the parsed variables, use the ConfigReader.Get method. This takes an argument giving the name of the collection, and then requires the variable type to be specified, followed by a string referencing the variable name given in the text file. This string must be identical to that in the file, or it will not work. In the above example, we access a Boolean, two Int values, and several floats.

Now we can remove all the hard-coding from the scripts themselves. So instead of this line in the Trial Level script:

```c#
public float stimOnDur = 1f, responseMaxDur = 5f, fbDur = 0.5f, itiDur = 0.5f, posRange = 3f, minDista
nce = 1.5f, rewardProb = 0.85f;
```

we can now have:

```c#
public float stimOnDur, responseMaxDur, fbDur, itiDur, posRange, minDistance, rewardProb;
```

Similarly, in the Main Level we can remove the public numBlocks, trialsPerBlock and storeData variables completely.
At this point, the experiment should be ready to run. Note that after entering any values in the Initialization Screen, these will be preserved as default values on subsequent runs.
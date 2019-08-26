## 11.1 Description
This tutorial shows how to create an AI interface and a sample AI agent for any task. We develop a new task as an example for which we create the AI interface. For this new task, on each trial two objects are shown. Each object is made up of three different feature-dimensions (color, shape, and location), each of which has one of two possible feature-values (color: red, green; shape: cube, sphere; location: left, right). The participant/Agent has to choose one object, which yields reward 1 or 0 to indicate that the choice is right or wrong. On each block, a random feature value is selected as the rewarded value, and on each trial of that block the object containing the target feature in the target dimension is rewarded 1 with higher probability, and the other object is rewarded 1 with lower probability. These probabilities can be set via a config file. Additionally, action within a trial must be taken within a certain time period, value of which can be set via the task config file.
## 11.2 Experiment creation
### 11.2.1 Task Code
The code of this tutorial task is largely based on tutorial 5. According to the task design, on each block a feature-dimension pair is selected randomly as target. The ControlLevel_Trial_Tutorial10_complete provides a function SetTargetFeature() which the ControlLevel_Block_Tutorial10_complete calls at the beginning of each block to choose the target feature-dimension pair. SetTargetFeature() is defined as follows.

```c#
public void SetTargetFeature(){
    // dimensions: 0 - shape, 1 - color, 2 - location
    this.targetDimension = Random.Range(0, 3);
    this.targetFeature = Random.Range(0, 2);
}
```
At the beginning of each trial, before the objects are shown, the trial level ControlLevel_Trial_Tutorial10_complete sets the feature values on each dimension of the two objects by calling AssignFeaturesToStimuli(). To help with keeping track of the feature values for each object a new class Stim is created. AssignFeaturesToStimuli() creates two instances of the Stim class and assigns the features such that exactly one of the objects contains the target feature in the target dimension, and rest of the dimensions are assigned their feature- values randomly. The task uses two GameObjects as stimuli, the ‘Cube’ and ‘Sphere’. After populating the feature-values of the Stim objects, the physical properties of the ‘Cube’ and ‘Sphere’ are set to reflect the assigned feature values.
For the AI agent, the variables named skipText in both ControlLevel_Block_Tutorial10_complete and ControlLevel_Main_Tutorial10_complete must be set to True in Inspector. These variables can be set to False to play the human version of the task, which shows the instructional texts of the task.
### 11.2.2 AI Player
The AIPlayer is a reusable generic module that is to be used to create support for AI agents. This module can be found in _Scripts/USE_Modules/AIPlayer. It provides a scene AIPlayer which contains the necessary scripts to serve any AI Agent communicating via TCP protocol. For a new task, only one setting needs to be changed in the Inspector: the variable TaskSceneName, which should be set to the scene name of the target task. For this tutorial it is set to Tutorial10_complete. Two other useful settings are: PORT – the TCP port number for the TCP server; debug – which plays through the task as a random AI agent taking random action on each step. The scripts for the AI player in Inspector view are shown below.

![pic 6](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.02.56%20PM.png)

To build a version of a task for AI agents, AIPlayer scene has to be the starting scene. In the following subsections we present the step by step process of how to use the AI Player to interact with an AI agent.
### 11.2.3 AI Interface - Functions
As the AI player communicates via TCP protocol, it is possible to implement an AI agent in any language. But we provide an implementation of python-based TCP client that provides easy to use functionalities to interact with any task implemented in USE suite. A python agent is also provided as an example. We discuss that in a later section.
An AI agent uses the same set of functions to interact with any task. The signature of the functions at a conceptual level are shown below.

```c#
int getActionSize();
void reset(bool useScreenshot, string screenshot_path);
Observation step();
StepResult act(int action);
```

Currently, the AI Player supports discrete number of actions only. Support for continuous valued actions are planned for future release. Each action can be denoted by a numeric number. For example, for this tutorial task two actions can be taken by the user/agent: choosing the object on the left side, or choosing the object on the right side of the screen. The first action can be denoted with number 0, and the second one with number 1. The AI agent can query the number of valid actions using the function getActionSize() which returns an Integer.
The function reset() is used to start/restart the task. When this function is called, the AI player scene loads the task scene into it additively. The trial is not started when reset() is called. To actually start the trial the function step() is to be called which basically steps the task environment to the next step. For this tutorial task, it steps the task to the next trial where the
objects are displayed and the task waits for the User/Agent to act. The step() function returns the state of the environment in a specific format called Observation. An Observation may be formatted in one of two ways: image screenshot, or vector of numbers. For this tutorial task, the observation can be a screenshot image of the displayed objects, or for the vector format a list of number is returned. The list contains two pairs of three numbers, with the value of the k’th number denoting the feature value of the k’th dimension of each pair.
The first parameter useScreenshot of the reset() function is used to indicate what format for the Observation to be used. For the screenshot format, the screenshot of each step (e.g. trial for this tutorial task) is saved at the file path specified as second parameter of this function.
Finally, the act() function is used to take an action. It returns the following information: reward for the action taken, three boolean values indicating whether the trial, block, and experiment ended. The action to be taken is specified through the argument of this function as a number. Remember that, this number is an abstraction for some action. For this tutorial task, the actions are Mouse Clicks on either of the objects. How does this number indicating a particular action be transformed into mouse click on an object? That is precisely the role of a special class that need be implemented for each task. This class has to implement an abstract class AIInterface. Infact, any class derived from AIInterface class has to implement all the above functions, interpreting the parameters, and returning required information. We describe how we create an AI Interface for this tutorial in the next section.
One more functional construct is used for interaction between the agent and the task, that is the OnAbortTrial() callback. It is called by the task if the current trial is aborted. For this tutorial, this may be called when the trial is timed out.
### 11.2.4 AI Interface
The AIInterface for this tutorial is called AIInterfaceTutorial10. The class AIInterface is part of the namespace AIPlayer. AIInterfaceTutorial10 implements the AIInterface class in the following way.

```c#
using AIPlayer;
[System.Serializable]
public class AIInterfaceTutorial10 : AIInterface
{
…
}
```

The following functions are implemented by this class which are described at conceptual level in the previous section.

```c#
public abstract int getActionSize();
public abstract IEnumerator reset(bool useScreenshot, string
screenshot_path="screenshot.jpg");
public abstract IEnumerator step(Observation outObservation);
public abstract IEnumerator act(int action, StepResult outStepResult);
```

Now, we describe the key parts of the implementation of this class. Implementation for the getActionSize() is straightforward. It returns 2 as the number of valid actions.

```c#
public override int getActionSize()
{
return 2;
}
```

The reset() function as described above is used to start/restart the task. As this tutorial task has an initialization UI which takes in the file path for the task’s config file, we need to get past this UI automatically. For that, we declare an UnityEvent callback named CallOnStart.

```c#
public UnityEvent CallOnStart;
```
The reset() function invokes this callback. The completed AIInterfaceTutorial10 component class has to be added to the task scene, and the function to be called when CallOnStart callback is invoked, is to be set in the Inspector as in the following. We add the confirm() function of the InitScreen component as the function to be called upon invocation of CallOnStart.

![pic 12](https://github.com/att-circ-contrl/use/blob/master/Figures/Screen%20Shot%202019-08-01%20at%205.03.19%20PM.png)

The reset() function then calls its setup() function where its sets some callback handlers. These callbacks are OnStartTrial, OnGoPeriod, OnReward, OnAbortTrial of the ControlLevel_Trial_Tutorial10_complete component, OnBlockEnd of the ControlLevel_Block_Tutorial10_complete component, and OnExperimentEnd of the ControlLevel_Main_Tutorial10_complete component. These are the callbacks that are called by their owner components upon specific events as their names suggest. OnBlockEnd and OnExperimentEnd is called right after the end of each trial with a Boolean argument indicating whether the block, or experiment ended. Upon receiving the OnAbortTrial callback, the interface calls its HandleTrialAborted function implemented and provided by the AIInterface base class. Rest of the callbacks set some corresponding Booleans that are used by other functions.
After setting up the callback handlers, the reset() function waits till the trial is started. It does so via following.

```c#
while (!isTrialStarted)
{
      yield return new WaitForEndOfFrame();
}
```

The step() function receives Observation data structure as its parameter. It has to populate the Observation data structure with the state of the environment which for this tutorial is the feature-values of each objects, or the screenshot. For our implementation, even for screenshot mode of observation, we populate the observation vector.
For this tutorial, before the observation data structure can be set, it has to make sure that the trial is started, and the go period is started. The Stim instances in the ControlLevel_Trial_Tutorial10_complete component contains the feature-values, as well as references to the GameObjects. It creates a sorted list of the stim objects based on their screen location such that an object with lower value in screen-x position will be placed on the left side of an object with higher value in screen-x position. Then it populates the observation vector based on their sorted location.
The act() function acts the action specified through the parameter. This function transforms the action number to find the corresponding GameObject, and then uses the InputBroker to simulate a click on the screen position of that GameObject. After simulating the click, it waits till the reward is declared by the task. Then, it populates the StepResult data structure passed as a parameter-value.
Finally, as discussed before the completed AIInterfaceTutorial10 component class is added to the task scene. The variables in the inspector has to be set as shown in previous figure of the Inspector.
## 11.3 Python AI Agent
### 11.3.1 USE AI Client
The USE suite provides a python library with a simple API for AI agents to interact with tasks developed with USE. The library implements a TCP client that handles all communications with the target task. The library consists of a single class with the following functions that can be called by AI agents.

```c#
reset(callbackAbortTrial, use_screenshot=False, screenshot_path='screenshot.jpg')
get_action_size()
step()
act(action)
ack_abort_trial()
close()
```
The reset() function takes a callback handler function that will be called if a trial is aborted. It also takes arguments to specify the observation format, and a destination file path for the screenshot images to be written to. It does not return any value.
The get_action_size() returns a number indicating the number of valid actions. step() function takes no argument and returns an object data structure containing the current state of the task. act() takes in a numeric value and returns an object data structure containing the reward of the action taken as well as Booleans indicating whether the current trial, current block, and experiment ended. The ack_abort_trial() function can be used to signal acknowledgement to the server that the signal of trial being aborted is received. Finally the close() function closes the TCP connection. In the next subsection, we describe a sample Agent which describes how to use all these functions.
### 11.3.2 Sample AI Agent
We develop a very simple agent class that takes random action on each trial. It demonstrates how to use the USE_Client library. To use the agent, the task is to be started separately. We discuss this later, but first we discuss how an agent can be created.

First, we create a new file sample_agent.py. We import the necessary library classes, especially use_client from the USE_CLIENT python source file. Then we declare a class Agent and in its constructor we instantiate an object of the USE_Client class. Then, the reset() function of the use_client is called, which starts the task. The reset function requires a callback handler function that is called when the task signals that the current trial is aborted. We also specify that we want to use screenshot format for the observation data structure. Additionally, we query the number of actions using get_action_size() function and store its value into a variable action_size.

```c#
import random
from time import sleep
from use_client import USE_Client
class Agent:
    def __init__(self):
         self.aborted = False
         self.use = USE_Client(debug=False, PORT=9999)
         self.use.reset(callbackAbortTrial=self.callbackAbort, use_screenshot=True)
         self.action_size = self.use.get_action_size()
     def callbackAbort(self, abortCode):
         self.aborted = True
```

We declare another function play(). It will loop through the trials and blocks till the end of the experiment. Inside the loop, for each trial, the agent calls the step() function of the use_client. The step() function returns a dictionary data structure containing information on the state of the task environment. For our tutorial, the observation is the feature-values of the two objects for the current trial. Additionally, since we instructed the use_client to use screenshot format, the observation data structure includes the full file path to the screenshot image file. Once the observation data structure is returned, the agent can take an action based on the observation. We declare another function decide_action() which decides which action to take. For our tutorial purpose, we want to create an agent that uses no real intelligence. It decides on a random action for each trial.

```c#
def play(self):
    while True:
        obs = self.use.step()
        action = self.decide_action(obs)
```
The simplest way to decide an action randomly is as follows. Note that, the random.randint(a,b) returns a random integer N such that a <= N <= b.

```c#
def decide_action(self, obs):
    return random.randint(0, self.action_size - 1)
```

The random agent does not use the observation data structure at all. We can check the data structure of the observation by printing it on console, and use it accordingly.

```c#
print("observation:\n", obs)
```

Note that, for each trial, the tutorial task demands an action be taken by a certain time period. If the agent fails to take an action within that time period, the trial is aborted. So, the agent needs to handle it. And, to simulate the agent failing to take any action within the time limit, we make the agent wait for a random number of seconds before deciding an action. We extend the decide_action() function as following.

```c#
def decide_action(self, obs):
    i = random.randint(4, 6) # to test abort trial behavior
    while i > 0:
        i = i - 1
        sleep(1)
    return random.randint(0, self.action_size - 1)
```

We first pick 4 or 5 or 6 randomly, and wait for that many seconds. We assume, in the task config file, the variable (responseMaxDur) that corresponds to the time limit is set to 5. So, sometimes the agent may fail to take the action within the time limit.
If the time limit is elapsed on the task end, the task will signal that the trial is aborted. Previously, we defined the handler for abort trial callback. In that function we set a Boolean ‘abort’ to true. If the trial is aborted when the agent is still deciding on an action, the agent may decide to stop further computation for the aborted trial. The task server also expects from client an acknowledgment that the signal of trial being aborted is received. For that the use_client provides a function ack_abort_trial(). So, the full version of the decide_action() function is as follows.

```c#
def decide_action(self, obs):
    i = random.randint(4, 7) # to test abort trial behavior
    while i > 0:
        i = i - 1
        sleep(1)
        if self.aborted:
            self.aborted = False
            self.use.ack_abort_trial()
            return None
     return random.randint(0, self.action_size - 1)
```
Now that we have decided which action to take, we can use the act() function of the use_client to take that action on the task. The act() function returns the result of the action, which includes a scalar reward, and Booleans that indicate end of trial, block, and experiment. The act()may return ‘None’, which indicates the trial is aborted in between the time the act() function is called and the task server received the act() signal. We handle this case by discounting the trial and continuing on to the next trial. When the experiment is ended, we break out from the loop. The complete version of the play() function is as follows.

```c#
def play(self):
    while True:
        obs = self.use.step()
        action = self.decide_action(obs)
        if action is not None:
            response = self.use.act(action)
            if response is None:
               continue
            reward = response['reward']
            isTrialEnd = response['isTrialEnd']
            isBlockEnd = response['isBlockEnd']
            isExperimentEnd = response['isExperimentEnd']
            if isExperimentEnd:
                break
```
Finally, we need to create an object of this Agent class, and call its play() function.

```c#
agent = Agent()
agent.play()
```
Before the sample_agent.py file can be executed, we must make sure the task is running on the same PORT as the use_client is listening on. Once the task is running, we can execute the agent file as many times as we want. As noted above, the reset() function of the use_client starts/restarts the task.
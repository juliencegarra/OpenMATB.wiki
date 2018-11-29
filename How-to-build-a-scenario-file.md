### Table of contents
- [Scenario syntax](#scenario-syntax)
 * [Time](#time)
 * [Object](#object)
 * [Command](#command)
- [Recommended structure of a scenario file](#recommended-structure-of-a-scenario-file)
- [Example](#example)

## Scenario syntax

When OpenMATB is launched, the user is prompted to choose the scenario he/she wants to execute. From there, each and every experimental event will be handled through this *scenario file*, which contains a list of *commands*.

For instance, consider the following piece of scenario :

```
0:00:10;sysmon;start
0:00:20;sysmon;scale-1-failure;up
0:00:40;sysmon;light-2-failure;True
0:00:50;sysmon;stop
```

These lines correspond respectively to the following actions:

1. Start the system monitoring task at the 10th second
2. Trigger the failure of the first scale at the 20th second
3. Trigger the failure of the second light at the 40th second
4. Stop the system monitoring task at the 50th second

Aside from the lines that are ignored (empty or beginning with a `#`), each scenario line is composed by at least three instructions that are separated by a semicolon : `time;object;command`.


### Time

Time comes first and must be formatted as `H:mm:ss`. It corresponds to when the command must be triggered, relative to the start of the experiment (starting openMATB).

### Object

The object part states which plugin is concerned. This can be a task or an extension.
* **Tasks** are those which compose the OpenMATB itself. In the scenario, they are designated by their `alias`:
 * System monitoring (`sysmon`)
 * Tracking (`track`)
 * Scheduling view (`scheduling`)
 * Communication (`communications`)
 * Resources management (`resman`)
 * Resources management pump status (`pumpstatus`)
* **Extensions** are more peripheral and can be used to add some features. Again, extensions must be called by their `alias`:
 * Participant information (`participantinfo`): little module that prompts for the participant coded name. Displaying the `participantinfo` plugin blocks timing until the *Validate* button is clicked.
* Eye-tracker (`eyetracker`): Generic module that handles interaction with an eye-tracking system (works only under Windows).
* Generic scales (`genericscales`): Generic module that can display a custom questionnaire. Start a generic scale will stop timing until the *Validate* button is clicked. See [this page](Write-a-questionnaire) for more information.

### Command

Once the time and the object have been informed, the user must specify the command to be sent. There are two types of commands : *actions* and *parameters*.

#### Actions

Actions are commands that intend to send a specific signal to an object. For instance, if one wants to send a *start* signal to the resources management task, at a given point in time (e.g., `0:05:30`) he/she must type the following line:

```
0:05:30;resman;start
```
Possible actions are limited in number. In general, the most used actions are `start` and `stop`. If one omits to *start* a given task, it simply won't be displayed. In the same way, each started task must be stopped.

*Note 1:* For two plugins (`participantinfo` and `genericscales`), the `stop` signal is implicit. It means that these plugins only need to be started. For instance, the `participantinfo` plugin is automatically *stopped* once the user clicks on the *Validate* button.

*Note 2:* When a plugin is sent an action instruction (e.g., `start`), what happens is that the software execute the corresponding method in the plugin python file. For instance, the above scenario line leads the software to execute the `onStart()` method of the `resman.py` file. You can read the [technical documentation](Technical-documentation) for more explanations.

#### Parameters

Parameters are plugin states that are alterable. These are describing their internal functioning and can be altered at any time, even if the plugin has not been started yet. Consider the following example:

```
0:00:10;sysmon;scales-1-failure;up
```
Here, the user decided to trigger the failure of the scale 1, in the system monitoring task, at the 10th second. You should have noticed that the command is splitted into two parts (`scales-1-failure` and `True`). The first indicates the parameter to be modified, the second is the value the parameter is given. Depending on the plugin, some parameters must be accessed directly or through a hierarchical structure. For instance `scales-1-failure` stipulates that we want to modify the `failure` parameter of the `1`st element of the various `scales`.

This corresponds to the way parameters are organized in each task plugin. For instance, the command we just mentionned correspond to the way information is organized in the `sysmon.py` file:

```
[...]
 'feedback' : True,
 'feedbackduration': 1.5 * 1000,
 'scalestyle' : 1,

 'scales': {
                '1': {'name': 'F1', 'failure': 'no', 'keys': [QtCore.Qt.Key_F1]},
                '2': {'name': 'F2', 'failure': 'no', 'keys': [QtCore.Qt.Key_F2]},
                '3': {'name': 'F3', 'failure': 'no', 'keys': [QtCore.Qt.Key_F3]},
                '4': {'name': 'F4', 'failure': 'no', 'keys': [QtCore.Qt.Key_F4]}
            }
[...]
```
Here, you can see that if we want to change the value of `failure` for the first scale, we have to go through a hierarchy in the right order, that is, first `scales`, then `1`, and finally `failure`. The various components of a hierarchy structure must be separated by hyphen, hence `scales-1-failure`.

On the other hand, we can see that some parameters do not pertain to any hierarchy structure (e.g., `feedback`), so we can alter them more directly. For instance:

```
0:00:10;sysmon;feedback;False
```
Thus, to facilitate the use of the scenario file, one should know the different parameters available for each task, as well as the values that these parameters accept. A complete [list of parameters](#list-of-task-parameters) and accepted values is presented just below.

#### Ending an experiment
The end of the experiment must be explicitly stated, using the following command `H:mm:ss;end`. This allows the experimenter to stop all the tasks (e.g., at 0:10:00) before some new task starts (e.g., at 0:10:30) without having to quit the program.



## Recommended structure of a scenario file
When one executes a scenario file in OpenMATB, all the commands are first ordered as a function of their time of execution. As a consequence, one could overlook the order in which the scenario file is written. However, for the sake of clarity, and given the important number of commands such a scenario file could contain, we strongly recommend the organization mentionned below. This scenario example is empty. It only contains comments (#) that are structuring it. A more fully example is available below.

```
# Scenario title
# Comments

# 1. Set tasks parameters
# 1.a. System monitoring parameters
# 1.b.i. Resources management parameters
# 1.b.ii. Pumps status parameters
# 1.c. Tracking parameters
# 1.d. Communications parameters

# 2. Start appropriate tasks

# 3. Set scenario events

# 3.a. System monitoring events
# 3.b. Resources management events
# 3.c. Tracking events
# 3.d. Communications events

# 4. End tasks

```

## Example (1-minute scenario)

```
# Scenario template
# Durations are expressed in milliseconds
# Timestamps are stated in the following format H:MM:SS

# 1. Set tasks parameters


# 1.a. System monitoring parameters

0:00:00;sysmon;feedback;False
0:00:00;sysmon;scalestyle;1


# 1.b.i. Resources management parameters

0:00:00;resman;tank-b-target;1000


# 1.b.ii. Pumps status parameters
# Nothing

# 1.c. Tracking parameters

0:00:00;track;cursorcolor;#009900

# 1.d. Communications parameters

0:00:00;communications;callsignregex;[A-Z][A-Z]\d\d
0:00:00;communications;othercallsignnumber;5
0:00:00;communications;voicegender;male
0:00:00;communications;voiceidiom;french


# 2. Start appropriate tasks

0:00:00;pumpstatus;start
0:00:00;resman;start
0:00:00;track;start
0:00:00;sysmon;start
0:00:00;scheduling;start
0:00:00;communications;start


# 3. Set scenario events

# Retrieve participant information :

0:00:00;participantinfo;start
0:00:00;genericscales;filename;nasatlx_fr.txt
0:00:00;genericscales;start


# 3.a. System monitoring events

0:00:10;sysmon;scales-1-failure;down
0:00:30;sysmon;scales-4-failure;up
0:00:45;sysmon;lights-1-failure;True

# 3.b. Resources management events

0:00:00;resman;heuristicsolver;True
0:00:15;resman;pump-3-state;-1
0:00:25;resman;pump-3-state;0
0:00:25;resman;heuristicsolver;False
0:00:30;resman;pump-7-state;-1
0:00:40;resman;pump-7-state;0

# 3.c. Tracking events

0:00:20;track;automaticsolver;True
0:00:40;track;automaticsolver;False


# 3.d. Communications events
# /!\ Be careful to let sufficient time during two prompts to avoid sound overlaping

0:00:00;communications;radioprompt;own
0:00:25;communications;radioprompt;other
0:00:40;communications;automaticsolver;own
0:00:45;communications;radioprompt;own


# 4. End tasks at 1 minute

0:01:00;pumpstatus;stop
0:01:00;resman;stop
0:01:00;track;stop
0:01:00;sysmon;stop
0:01:00;communications;stop
0:01:00;scheduling;stop

0:01:01;end
```

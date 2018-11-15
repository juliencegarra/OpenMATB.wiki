### Table of contents
- [Scenario syntax](#scenario-syntax)
 * [Time](#time)
 * [Object](#object)
 * [Command](#command)
- [List of task parameters](#list-of-task-parameters)
 * [System monitoring](#system-monitoring-sysmon)
 * [Tracking](#tracking-track)
 * [Scheduling view](#scheduling-view-scheduling)
 * [Communications](#communications-communications)
 * [Resources management](#resources-management-resman)
 * [Resources management pump status](#resources-management-pump-status-pumpstatus)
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

## List of task parameters

### System monitoring (`sysmon`)

| Variable name          | Description                                                                                                                                                                                                                | Values                                                        |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| title                  | Characters displayed above the task                                                                                                                                                                                        | System monitoring                                             |
| taskplacement          | Task location in a 3x2 canvas                                                                                                                                                                                              | topleft, topmid, topright, bottomleft, bottommid, bottomright |
| taskupdatetime         | Delay between task updates in milliseconds.                                                                                                                                                                                | 200                                                           |
| alerttimeout           | Maximum duration of a target event in milliseconds.                                                                                                                                                                        | 5000                                                          |
| automaticsolver        | When True, any failure will be automatically corrected after an automaticsolverdelay duration.                                                                                                                             | True/False                                                    |
| automaticsolverdelay   | Delay between a failure onset and its automatic correction, in milliseconds.                                                                                                                                               | 1000                                                          |
| displayautomationstate | If True, the current automation state (MANUAL vs AUTO ON) of the task is displayed.                                                                                                                                        | True/False                                                    |
| allowanykey            | If True, the subject can use any system monitoring key, to signal a failure. For instance, he or she could use the F2 key to signal a failure for the F4 gauge.                                                            | True/False                                                    |
| scalesnumofboxes       | Number of boxes in the vertical scales. Must be odd to admit a middle.                                                                                                                                                     | 11                                                            |
| safezonelength         | Amplitude of cursor movements around the scale center when there are no failure.                                                                                                                                           | 3                                                             |
| feedback               | If True, a positive feedback is displayed (fixed slider and yellow rectangle at the very bottom of the scale) for a duration corresponding to feedbackduration.                                                            | True/False                                                    |
| feedbackduration       | Duration in milliseconds, during which positive feedback is displayed after a correct response had been given. Note that a positive feedback is also displayed when the response is given by mean of the automatic solver. | 1500                                                          |
| scalestyle             | Define the general appearance of the scales (MATB-I vs MATB-II)                                                                                                                                                            | 1/2                                                           |

#### Lights dictionary
Lights parameters are accessed through a variable hierarchy. Each light button (1 or 2) admits the parameters presented in the table below. As an example, if one wishes to alter the hexadecimal color value of the first light button, one should call the variable as lights-1-oncolor.


| Variable name | Description                                          | lights-1         | lights-2         | 
|---------------|------------------------------------------------------|------------------|------------------| 
| name          | String of characters displayed over the light button | F5               | F6               | 
| failure       | Is the gauge on failure currently ?                  | True/False       | True/False       | 
| on            | Is the gauge on [True] or off [False] ?              | True/False       | True/False       | 
| default       | What is the default state of the gauge ?             | on/off           | on/off           | 
| oncolor       | Hexadecimal color value of the light button          | #009900          | #FF0000          | 
| keys          | Response key associated with the gauge               | QtCore.Qt.Key_F5 | QtCore.Qt.Key_F6 | 

#### Scales dictionary
Each scale gauge (1, 2, 3 or 4) admits the parameters presented in the table below. As an example, if one wishes to cause a failure for the third scale, one should call the variable as scales-3-failure.

| Variable name | Description                                                           | scales-1         | scales-2         | scales-3         | scales-4         | 
|---------------|-----------------------------------------------------------------------|------------------|------------------|------------------|------------------| 
| name          | String of characters displayed over the light button                  | F1               | F2               | F3               | F4               | 
| failure       | Is the gauge on failure currently ? If yes, what is the target area ? | no/up/down       | no/up/down       | no/up/down       | no/up/down       | 
| keys          | Response key associated with the scale (see online documentation)     | QtCore.Qt.Key_F1 | QtCore.Qt.Key_F2 | QtCore.Qt.Key_F3 | QtCore.Qt.Key_F4 | 


### Tracking (`track`)

| Variable name          | Description                                                                                                                                       | Values                                                        | 
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------| 
| title                  | Characters displayed above the task                                                                                                               | Tracking                                                      | 
| taskplacement          | Task location in a 3×2 canvas                                                                                                                     | topleft, topmid, topright, bottomleft, bottommid, bottomright | 
| taskupdatetime         | Delay between task updates in milliseconds.                                                                                                       | 50                                                            | 
| cursorcolor            | Hexadecimal value that defines the cursor color.                                                                                                  | #0000FF                                                       | 
| cursorcoloroutside     | Hexadecimal value that defines the cursor color when it is outside the target area.                                                               | #0000FF                                                       | 
| automaticsolver        | Is the tracking task managed by an automatism ?                                                                                                   | True/False                                                    | 
| assistedsolver         | Is the tracking task assisted by an automatism ? Assisted means that any joystick input from the participant leads the cursor toward the center.  | True/False                                                    | 
| displayautomationstate | If True, the current automation state (MANUAL vs AUTO ON vs ASSIST ON) of the task is displayed.                                                  | True/False                                                    | 
| targetradius           | Radius proportion of the target area. 0.1 means that the radius of the target area is 10% of the task total width. 0 means no target area at all. | 0.1                                                           | 
| joystickforce          | The smaller this factor, the more the joystick movement is attenuated. Greater values leads to a more sensitive joystick.                         | 0.05                                                          | 
| cutofffrequency        | Cutoff frequency of the sinusoides, that are summed to generate the tracking cursor movements.                                                    | 0.06                                                          | 
| equalproportions       | If True, vertical and horizontal axes are the same size. If False, the horizontal axis extends over the entire available width.                   | True/False                                                    | 

### Scheduling view (`scheduling`)

| Variable name  | Description                                 | Values                                                        | 
|----------------|---------------------------------------------|---------------------------------------------------------------| 
| title          | Characters displayed above the task         | Scheduling                                                    | 
| taskplacement  | Task location in a 3×2 canvas               | topleft, topmid, topright, bottomleft, bottommid, bottomright | 
| taskupdatetime | Delay between task updates in milliseconds. | 1000                                                          | 

### Communications (`communications`)

| Variable name          | Description                                                                                                                                                                                                                                                                     | Values                                                        | 
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------| 
| title                  | Characters displayed above the task                                                                                                                                                                                                                                             | Communications                                                | 
| taskplacement          | Task location in a 3×2 canvas                                                                                                                                                                                                                                                   | topleft, topmid, topright, bottomleft, bottommid, bottomright | 
| taskupdatetime         | Delay between task updates in milliseconds.                                                                                                                                                                                                                                     | 50                                                            | 
| callsignregex          | Regular expression pattern for callsign generation.                                                                                                                                                                                                                             | [A-Z][A-Z][A-Z]\d\d\d                                         | 
| owncallsign            | Callsign of the subject. If empty, automatically generated according to callsignregex.                                                                                                                                                                                          | (empty)                                                       | 
| othercallsignnumber    | Number of irrelevant distracting callsigns.                                                                                                                                                                                                                                     | 5                                                             | 
| othercallsign          | List of distracting callsigns. If empty, automatically generated according to callsignregex and othercallsignnumber.                                                                                                                                                            | (empty)                                                       | 
| airbandminMhz          | Minimum radio frequency, in Mhz.                                                                                                                                                                                                                                                | 108                                                           | 
| airbandmaxMhz          | Maximum radio frequency, in Mhz.                                                                                                                                                                                                                                                | 137                                                           | 
| targetrangedistanceMhz | Defines the distance range in which the target frequency is selected, as a function of the current frequency. Input is a list. For instance, [5,6] argument leads the target frequency to be comprised at a distance from 5 to 6 Mhz of the current frequency (above or below). | [5,6]                                                         | 
| radiostepMhz           | One left/right key press leads to a decrease/increase of one radiostepMhz, if possible.                                                                                                                                                                                         | 0.1                                                           | 
| voiceidiom             | Voice idiom. The corresponding folder must be present in the Sound directory.                                                                                                                                                                                                   | english/french                                                | 
| voicegender            | Voice gender. The corresponding folder must be present in the selected idiom directory.                                                                                                                                                                                         | female/male                                                   | 
| radioprompt            | Used to initiate either a target (own) or a distractor (other) prompt [own or other]. Initially empty. Will be emptied at the end of the prompt.                                                                                                                                | (empty)/own/other                                             | 
| promptlist             | List of radio labels, in their order of appearance. Each corresponding file must be available in the sound folder. This list is used both for target and distractors radio lists.                                                                                               | [NAV1, NAV2, COM1, COM2]                                      | 
| automaticsolver        | Is the communication task managed by an automatism ?                                                                                                                                                                                                                            | True/False                                                    | 
| displayautomationstate | If True, the current automation state (MANUAL vs AUTO ON) of the task is displayed.                                                                                                                                                                                             | True/False                                                    | 

### Resources management (`resman`)

| Variable name                                                                                                                                  | Description                                                                                           | Values                                                        | 
|------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------| 
| title                                                                                                                                          | Characters displayed above the task                                                                   | Resources manager                                             | 
| taskplacement                                                                                                                                  | Task location in a 3×2 canvas                                                                         | topleft, topmid, topright, bottomleft, bottommid, bottomright | 
| taskupdatetime                                                                                                                                 | Delay between task updates in milliseconds.                                                           | 2000                                                          | 
| heuristicsolver                                                                                                                                | If True, the task is managed by an automatism which relies on the three following heuristics : (1) systematically activate pumps draining non-depletable tanks; (2) activate/deactivate pump whose target tank is too low/high (""Too"" means level is out of a tolerance zone around the target level, see below); (3) equilibrate between the two A/B tanks if one tank is full enough to feed the other                                                           | True/False                                                                                            |                                                               | 
| assistedsolver                                                                                                                                 | If True, the task is managed by an the heuristic solver (see above) but does not block manual inputs. | True/False                                                    | 
| displayautomationstate                                                                                                                         | If True, the current automation state (MANUAL vs AUTO ON vs ASSIST ON) of the task is displayed.      | True/False                                                    | 
| tolerancelevel                                                                                                                                 | Absolute distance to target level, below which performance may be considered acceptable.              | 500                                                           | 
| displaytolerance                                                                                                                               | Should the tolerance level be displayed ?                                                             | True/False                                                    | 
| pumpcoloroff                                                                                                                                   | Hexadecimal value coding the pump color when off                                                      | #AAAAAA                                                       | 
| pumpcoloron                                                                                                                                    | Hexadecimal value coding the pump color when on                                                       | #00FF00                                                       | 
| pumpcolorfailure                                                                                                                               | Hexadecimal value coding the pump color when on failure                                               | #FF0000                                                       | 

#### Pump dictionary
Each pump (1, 2, …, 8) admits the parameters presented in the table below. As an example, if one wishes to change flow for the fifth pump, one should call the variable as pump-5-flow. Be careful, modifying fromtank or totank variables won’t affect the graphical representation which is static for the moment.

| Variable name | Description                             | pump-1          | pump-2          | pump-3          | pump-4          | pump-5          | pump-6          | pump-7          | pump-8          | 
|---------------|-----------------------------------------|-----------------|-----------------|-----------------|-----------------|-----------------|-----------------|-----------------|-----------------| 
| flow          | Volume transferred per minute.          | 800             | 800             | 600             | 600             | 600             | 600             | 400             | 400             | 
| state         | Current pump state 0=off, 1=on, -1=fail | 0/1/-1          | 0/1/-1          | 0/1/-1          | 0/1/-1          | 0/1/-1          | 0/1/-1          | 0/1/-1          | 0/1/-1          | 
| keys          | Response key associated with each pump  | QtCore.Qt.Key_1 | QtCore.Qt.Key_2 | QtCore.Qt.Key_3 | QtCore.Qt.Key_4 | QtCore.Qt.Key_5 | QtCore.Qt.Key_6 | QtCore.Qt.Key_7 | QtCore.Qt.Key_8 | 
| hide          | Is this pump hidden ?                   | 0/1             | 0/1             | 0/1             | 0/1             | 0/1             | 0/1             | 0/1             | 0/1             | 

#### Tank dictionary
Each tank (a, b, c, d, e, f) admits the parameters presented in the table below. As an example, if one wishes to change the maximum level for the d tank, one should call the variable as tank-d-max.

| Variable name | Description                                              | tank-a | tank-b | tank-c | tank-d | tank-e | tank-f | 
|---------------|----------------------------------------------------------|--------|--------|--------|--------|--------|--------| 
| level         | Tank level                                               | 2500   | 2500   | 1000   | 1000   | 3000   | 3000   | 
| max           | Maximum tank level                                       | 4000   | 4000   | 2000   | 2000   | 4000   | 4000   | 
| target        | Optimal level to reach                                   | 2500   | 2500   | None   | None   | None   | None   | 
| depletable    | Is the tank depletable ? (zero means unlimited capacity) | 1      | 1      | 1      | 1      | 0      | 0      | 
| lossperminute | Volume that is lost each minute                          | 800    | 800    | 0      | 0      | 0      | 0      | 
| hide          | Is this tank hidden ?                                    | 0/1    | 0/1    | 0/1    | 0/1    | 0/1    | 0/1    | 


### Resources management pump status (`pumpstatus`)

| Variable name  | Description                                 | Values                                                        | 
|----------------|---------------------------------------------|---------------------------------------------------------------| 
| title          | Characters displayed above the task         | Pumps                                                         | 
| taskplacement  | Task location in a 3×2 canvas               | topleft, topmid, topright, bottomleft, bottommid, bottomright | 
| taskupdatetime | Delay between task updates in milliseconds. | 1000                                                          | 

## Recommended structure of a scenario file
When one executes a scenario file in OpenMATB, all the commands are first ordered as a function of their time of execution. As a consequence, one could overlook the order in which the scenario file is written. However, for the sake of clarity, and given the important number of commands such a scenario file could contain, we strongly recommend the organization mentionned below. This scenario example is empty. It only contains comments (#) that are structuring it. A more fully example is available [here](#example).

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

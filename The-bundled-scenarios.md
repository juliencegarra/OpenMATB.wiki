OpenMATB comes with ready-to-run scenarios, in `includes/scenarios`. Choose one in the scenario selector (it opens at start when `scenario_path` is empty in `config.ini`), set it in `config.ini` (e.g. `scenario_path=workload_levels/low_workload_block.txt`), or give it on the command line (`python main.py workload_peak.txt`). They are also good starting points: copy one and modify it (see [how to build a scenario file](https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file)).

The selector shows each scenario by its title, a `# title: ...` comment before its first command:

```
# title: Workload peak
```

## Discover OpenMATB

|File|Duration|Content|
|:----|:----|:----|
|`guided_tour_en.txt`, `guided_tour_fr.txt`|2 min 30|A guided tour of the environment, in English or in French: a welcome message, then each task is presented with its instructions and a few events|
|`basic.txt`|1 min|The four tasks and the scheduling panel, with a few events of each task: the template of the [scenario file page](https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file#example-1-minute-scenario)|
|`one_minute_mouse_demo.txt`|1 min|The demo of the website: the basic scenario, with the English voice, no questionnaire, and every task can be done with the mouse (no numeric keypad on a laptop)|

## Train the participants

|File|Duration|Content|
|:----|:----|:----|
|`training_session.txt`|About 10 min|Each task alone with its instructions, then all the tasks together, easy then medium. The positive feedbacks are on, to help the learning. Run it before the experimental blocks|

## Experimental designs

|File|Duration|Content|
|:----|:----|:----|
|`workload_levels/low_workload_block.txt`, `medium_workload_block.txt`, `high_workload_block.txt`|5 min each, then the NASA-TLX|Three blocks of the same structure, which differ only by the number of events and the difficulty (per minute: 1, 2 or 4 system monitoring failures; 0.8, 1.6 or 2.4 radio prompts; 0.2, 0.4 or 0.8 pump failures; tracking target of 0.75, 0.5 or 0.2; tank leaks of 300, 600 or 960 per minute). Run them in the order of your design (e.g. counterbalanced across participants)|
|`workload_peak.txt`|10 min|A sudden overload of two minutes between two moderate phases: the reaction to an overload (task shedding, priorities) and the recovery after it|
|`multitasking_cost.txt`|12 min|Each task alone (2 minutes each), then the four tasks together (4 minutes), with the same difficulty and number of events per minute: the performance difference is the cost of multitasking. An instruction screen announces each phase|
|`in_task_self_assessment.txt`|10 min|A one-item workload rating (1 to 5, inspired by the Instantaneous Self-Assessment technique) every 2 minutes, while the workload rises then falls (low, high, low). The rating pauses the tasks for 10 s at most: without an answer, the page closes and the timeout is logged|
|`lsl_synchronized_session.txt`|Resting baseline, then 5 min|For EEG, ECG, fNIRS or eye tracking recordings: a resting baseline, then a block, with Lab Streaming Layer markers (see [how to synchronize OpenMATB with neurophysiological streams](https://github.com/juliencegarra/OpenMATB/wiki/How-to-synchronize-OpenMATB-with-neurophysiological-streams%3F))|
|`Parasuraman_et_al_1993/low_reliability_block.txt`, `high_reliability_block.txt`|10 min each|The replication of Parasuraman, Molloy and Singh (1993) on automation-induced complacency: the automation of the system monitoring detects 56.25 % (low reliability) or 87.5 % (high reliability) of the 16 failures (see [the sample script](https://github.com/juliencegarra/OpenMATB/wiki/Sample-script:-Replication-of-Parasuraman,-Molloy-and-Singh-(1993)))|

The scenarios written by the [scenario generator](https://github.com/juliencegarra/OpenMATB/wiki/The-scenario-generator) are in `includes/scenarios/generated`.

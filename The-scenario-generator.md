You should read <a href="https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file">how to write correctly a scenario file</a> first.

## Presentation

Writing by hand the events of a long scenario (dozens of failures, prompts and leaks) is tedious. The scenario generator writes them for you, as a sequence of **blocks**: in each block, every task gets a **difficulty** (0 to 100 %), from which the generator computes the number of events or the parameter values. It comes in two versions, which share the same generation code (`scenario_generation.py`):

- `scenario_generator_ui.py`: a graphical interface;
- `scenario_generator.py`: a command-line script, configured in its first lines.

The generated scenario is a plain scenario file, written to `includes/scenarios/generated/<scenario name>_<ddmmyyyy_HHMMSS>.txt` (this folder is ignored by git). Select it in the scenario selector, or set `scenario_path=generated/<file name>` in `config.ini`. You can edit it as any other scenario.

![The scenario generator](https://github.com/juliencegarra/OpenMATB/blob/master/website/img/scenariogeneratorui.png)

## The graphical interface

```bash
python scenario_generator_ui.py
```

**Global settings** (left panel):

- **Scenario name**: the start of the file name;
- **Communications ratio** (0-100 %, 50 % by default): the proportion of `own` prompts among the communications prompts;
- **Refractory duration** (0-5 s, 1 s by default): the minimal delay after an event before the next one of the same task;
- **Audio prompt duration** (5-30 s, 13 s by default): the average duration of a communications prompt, used to fit the prompts in a block.

**Blocks** (right panel): add a block, then set its **duration** (30-300 s, 60 s by default) and, for each task (`track`, `sysmon`, `communications`, `resman`, `scheduling`), switch it on or off and set its difficulty. The gear button of a task sets its advanced parameters for this block (e.g. the `alerttimeout`): they are written at the start of the block, and the generator takes them into account. A block can be duplicated, moved up or down, or removed.

**Between the blocks**, you can insert instructions (from `includes/instructions`) or a questionnaire (from `includes/questionnaires`), for instance a NASA-TLX after each block.

**Presets**: *Save* writes the whole configuration to `includes/scenarios/presets/<scenario name>.json`, *Load* reads it back. **Preview** shows the scenario lines, **Generate** writes the file.

## The command-line script

```bash
python scenario_generator.py
```

Its configuration is in the constants at the top of `scenario_generator.py`. By default, it writes a `three_load_levels` scenario: three blocks of 60 seconds (`STEP_DURATION_SEC`), with the four tasks at a difficulty of 25 %, 55 % and 85 % (`DIFFICULTY_MIN`, `DIFFICULTY_MAX`, `DIFFICULTY_STEP_NUMBER`). The other constants are the refractory duration, the communications ratio and the audio prompt duration described above.

If the file `includes/scenarios/custom_generator.txt` exists, its lines are copied at the beginning of the generated scenario, and its parameter values are taken into account by the generation (e.g. a longer `alerttimeout` leaves room for fewer failures).

## How the difficulty is turned into events

In each block, a task that is switched on is started (or shown and resumed), and a task that is switched off is paused and hidden. All the tasks are stopped at the end of the last block.

|Task|What the difficulty sets|
|:----|:----|
|`sysmon`|The number of light failures, and the same number of scale failures: the difficulty is the proportion of the block during which a failure can be on (each failure lasts `alerttimeout` plus the refractory duration). The gauges are drawn at random, and the failures distributed in the block|
|`track`|The size of the target area: `targetproportion` = 1 - difficulty|
|`communications`|The number of prompts: the difficulty is the proportion of the block filled with prompts (each lasts the audio prompt duration plus the refractory duration). The `own` / `other` prompts follow the communications ratio|
|`resman`|The leak of the target tanks: `tank-a-lossperminute` and `tank-b-lossperminute` = difficulty × half of the total flow of the pumps 2, 4, 5 and 6|
|`scheduling`|The displayed duration: `minduration` = 12 × (1 - difficulty) + 2 minutes (from 14 to 2 minutes; 8, the default, at 50 %)|

A value set for the block in the advanced parameters (e.g. `targetproportion`) is kept: the generator does not compute it.

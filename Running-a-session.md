This page describes what happens when a participant runs a scenario, from the start of OpenMATB to the session file.

## Before the session

1. **Choose the scenario.** OpenMATB runs the scenario given on the command line (`python main.py myexperiment/scenario_1.txt`), else the `scenario_path` of `config.ini`. If both are empty, a selector lists the scenarios of `includes/scenarios` by their title (see [the bundled scenarios](https://github.com/juliencegarra/OpenMATB/wiki/The-bundled-scenarios)).
2. **Check the scenario.** Every line is checked (plugin, command, parameter, value) before the session starts. The result is written to `last_scenario_errors.log`, at the root of OpenMATB ("No error" when everything is right). If there is an error, a window says so and the session does not start: correct the scenario, then run it again. Some problems are only warnings (e.g. a deprecated command, ignored): the session can go on after `SPACE`.
3. **Note the session ID.** If `display_session_number` is True in `config.ini`, a window shows the session ID (e.g. `Session ID: 12`), the number of the session file. Note it in your lab book, then press `SPACE` to start.

## During the session

The scenario time starts when the first window is closed. The participant uses the keys of each task (see the task pages).

|Key|Action|
|:----|:----|
|`P`|Pause: the tasks stop until `SPACE` is pressed (with `hide_on_pause=True` in `config.ini`, the tasks are hidden during the pause)|
|`ESCAPE`|Ask to quit: `Q` quits, `SPACE` goes on|
|`F12`|Take a screenshot (`screenshot_<date>_<time>.png`, at the root of OpenMATB; logged as a `screenshot` row)|

The scenario time is paused during the pauses, the instructions and the questionnaires: the scenario times stay those of the scenario file. A pause can also be part of the scenario (`0:05:00;system;pause`), e.g. to wait for the experimenter.

All the inputs are logged, whether a task uses them or not: the keys (`keyboard`), the mouse (`mouse`), the joystick and the agent inputs.

## End of the session

The session ends when no task is running and no event remains: so, **stop every task you start** in the scenario. If the participant quits (`ESCAPE` then `Q`, or the window is closed), the running tasks are stopped and the session ends at once.

The session file is in `sessions/<YYYY-MM-DD>/<session ID>_<yymmdd_HHMMSS>.csv` (see [the session log file](https://github.com/juliencegarra/OpenMATB/wiki/The-session-log-file)). Its last row, `manual,,,end`, shows that the session ended properly. You can then [replay it](https://github.com/juliencegarra/OpenMATB/wiki/Replay-a-session) or [export it for the analysis](https://github.com/juliencegarra/OpenMATB/wiki/Export-the-sessions-for-the-analysis).

## Checklist for an experiment

- Run the whole scenario yourself once, then check `last_scenario_errors.log` and the session file.
- Set `fullscreen=True` and the right `screen_index` in `config.ini`, and the screen resolution you will use with the participants (the task areas and the texts follow the window size).
- Plug the joystick in before starting OpenMATB (see [the joystick](https://github.com/juliencegarra/OpenMATB/wiki/The-joystick)).
- Check the sound of the communications task (volume, headphones).
- Close the other applications, and disable the notifications of the system.

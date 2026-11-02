You should read [the session log file](https://github.com/juliencegarra/OpenMATB/wiki/The-session-log-file) first.

## Presentation

OpenMATB can replay a recorded session from its session file (`sessions/`). The replay rebuilds what the participant saw (the cursor of the tracking task, the radio frequencies, the gauges, the tank levels and pump states, the instructions and questionnaires), and shows the inputs: the last keys pressed and released, the joystick position and the mouse pointer. The pseudorandom values are drawn again from the session ID (or the `random_seed`) logged in the file.

![The replay](https://github.com/juliencegarra/OpenMATB/blob/master/website/img/replay.png)

## Launch a replay

```bash
python main.py -r      # Choose the session in a selector
python main.py -r 12   # Replay the session 12 (or give the path of a session file)
```

In the web version, a session file can be replayed in the browser, and `?session=12` in the page address opens the replay of this session (see [WEB.md](https://github.com/juliencegarra/OpenMATB/blob/master/WEB.md)).

## Controls

|Key|Action|
|:----|:----|
|`SPACE`|Play / pause|
|`LEFT` / `RIGHT`|Go back / forward 0.1 second|
|`HOME` / `END`|Go to the start / the end of the session|
|`UP` / `DOWN`|Increase / decrease the replay speed (x1 to x10)|
|`M`|Mute / unmute the communications prompts|
|`F12`|Take a screenshot|
|`ESCAPE`|Quit|

The timeline can also be clicked or dragged to any time of the session. The communications prompts follow the replay speed (up to x4; muted above).

## Time in the replay

The timeline is the time of the session, instructions, questionnaires and pauses included. The scenario time does not move while a blocking plugin (instructions, questionnaire) or a pause is shown: the replay maps one onto the other, so that the screens of the instructions and questionnaires are shown as long as in the session. The performance strip greys each task while it was not visible.

The tracking task is played with a joystick (or with the mouse, see below). Any joystick or gamepad recognized by the system works: OpenMATB reads it with pyglet, without any driver of its own.

## Plug it in

- **Plug the joystick in before starting OpenMATB**: it is searched for once, at start, and the first joystick found is used.
- Without a joystick, a warning says "No joystick found" at start: press `SPACE` to go on. The tracking cursor then drifts without any possible correction, unless the mouse control is enabled.
- In the web version, browsers reveal a joystick only once one of its buttons has been pressed: the start page shows the detected joystick (see [the web version](https://github.com/juliencegarra/OpenMATB/wiki/The-web-version)).

## Settings of the tracking task

|Parameter|Effect|
|:----|:----|
|`joystickforce`|Sensitivity of the joystick: the larger, the faster the cursor follows the stick (1 by default). The joystick moves are scaled to the size of the task area, so a given value gives the same difficulty in every window size|
|`inverseaxis`|`True`: pushing the stick moves the cursor down, as with the controls of an aircraft (False by default)|

See [the tracking task](https://github.com/juliencegarra/OpenMATB/wiki/The-tracking-task-(track)).

## The joystick buttons as keys

The buttons and the hat (the small directional pad) of the joystick can replace the keys of the `sysmon` and `communications` tasks. Their names are `JOY_BTN_1`, `JOY_BTN_2`... (one per button) and `JOY_HAT_LEFT`, `JOY_HAT_UP`, `JOY_HAT_RIGHT`, `JOY_HAT_DOWN`. For instance, to resolve the first scale failure with the trigger, and to tune the radios with the hat:

```
0:00:00;sysmon;scales-1-key;JOY_BTN_1
0:00:00;communications;keys-tunefrequencyup;JOY_HAT_RIGHT
0:00:00;communications;keys-tunefrequencydown;JOY_HAT_LEFT
```

The pumps of the `resman` task only accept keyboard keys. To find the number of a button, press it during a test session: its presses are logged (see below).

## Without a joystick: the mouse

With `0:00:00;system;mousecontrol;True` in the scenario, the tracking cursor can be dragged with the left mouse button (see [how to build a scenario file](https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file#system-commands)). It is convenient on a laptop (e.g. for a demo).

## In the session file

The stick position is logged at each change as `input` rows of the `joystick` module (`x` and `y`, from -1 to 1), and the buttons as `input` rows of the `Joystick` module (e.g. `JOY_BTN_1`, `press` / `release`). In the web version, the name of the joystick is also logged (a `joystick` row). The replay shows the stick position on a small indicator.

You should read <a href="https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file">how to write correctly a scenario file</a> first.

In OpenMATB, there are two ways to synchronize your data with neurophysiological devices, corresponding to two plugins: the `labstreaminglayer` plugin, and the `parallelport` plugin. As the tasks, these plugins must be stopped in the scenario.

In the web version, these two plugins work differently: with `web_serial_trigger=True` in `config.ini`, a USB trigger box replaces the parallel port, and the LSL bridge given by `web_lsl_bridge` replaces `pylsl` (see [WEB.md](https://github.com/juliencegarra/OpenMATB/blob/master/WEB.md#psychophysiology-in-the-browser-triggers-lsl-clocks)).

## The `labstreaminglayer` plugin
### Presentation

When you want to add neurophysiological measurements to your experiment, the most efficient way is to synchronize your various devices through the LSL protocol (see [this page](https://labstreaminglayer.org/#/)). OpenMATB offers the possibility to add a dedicated stream to your LSL setup.

### Basic operations

The use of the `labstreaminglayer` plugin is straight. Once started (at the top of your experiment), you can use the `marker` parameter to send any marker you want. For instance, if you want to send `Block-1` at 30 seconds, just do the following :

```
0:00:00;labstreaminglayer;start
0:00:30;labstreaminglayer;marker;Block-1
[...]
0:10:00;labstreaminglayer;stop
```

This marker will be available in an `OpenMATB` stream, that you can catch with a dedicated recorder. You can also decide to stream the whole session information into the `OpenMATB` outlet, with the `streamsession` parameter set to True. If so, the output stream will contain all the log information of the session (which is also available in the `sessions/` directory).

Last but not least, you have the possibility to trigger a pause at `labstreaminglayer` startup, by setting `pauseatstart` to True. It can be very useful to give you the time to add the `OpenMATB` stream to your record after it has been created: to do so, just set `pauseatstart` to True, before the plugin is started.

## List `labstreaminglayer` parameters

|Variable|Description|Possible values|Default|
|:----|:----|:----|:----|
|marker|Set this parameter with a string chain to send it through LSL|(string)|(empty)|
|streamsession|Should the whole session log be streamed through LSL?|(boolean)|False|
|pauseatstart|Should a pause screen be proposed at LSL start, to allow the user to add the stream in the LabRecorder?|(boolean)|False|


## Eye tracking

OpenMATB does not drive an eye tracker itself (the eye tracker plugins of the former versions are not available anymore). To record eye movements with a session:

1. **Synchronize the clocks with LSL.** Most eye trackers can stream their gaze to Lab Streaming Layer (e.g. Tobii Pro, Pupil Labs, EyeLink with pylsl), and OpenMATB sends its `OpenMATB` stream with the `labstreaminglayer` plugin. Record both streams with the LabRecorder: they share the same clock. With `streamsession` set to True, the whole session log is in the stream; otherwise, send markers at the relevant times (e.g. `0:00:00;labstreaminglayer;marker;start`).
2. **Relate the gaze to the tasks with the areas of interest.** At start, the session file logs the area of interest of each widget of each task (`aoi` rows: `module` is the task, `address` the widget, `value` the box `(x1, y1, x2, y2)` in pixels of the OpenMATB window, origin at the bottom left; the window size is logged in the `window` row). Set `highlight_aoi=True` in `config.ini` to see them on screen.


## The `parallelport` plugin

### Presentation

Parallel port is a more traditional way to send physical marker to compatible neurophysiological devices, so as to synchronize them to your experimental scenario. 

The parallel port is not supported on macOS. The `pyparallel` library it needs is optional: it is not installed by `requirements.txt` (`pip install pyparallel`; on Windows, also install the InpOut32 driver).

### Basic usage

The usage of `parallelport` plugin is even more simple than the `labstreaminglayer` plugin. Just start the plugin, and send `trigger` when desired. Be careful that, with parallel ports, you must send 8-bits values (1-255). So, for instance, sending the `40` values at 30 seconds would be achieved like this:

```
0:00:00;parallelport;start
0:00:30;parallelport;trigger;40
[...]
0:10:00;parallelport;stop
```

Depending on your setup, you might want to adjust the duration of the impulse, with the `delayms` parameter. After this delay, the parallel port will automatically turn back to its default state (0).

## List of `parallelport` parameters

|Variable|Description|Possible values|Default|
|:----|:----|:----|:----|
|trigger|Set this parameter with a 8-bit integer (1-255), to change the parallel port state|(positive integer)|0|
|delayms|Delay (ms) before the parallel port is set back to its default value (0)|(positive integer)|5|

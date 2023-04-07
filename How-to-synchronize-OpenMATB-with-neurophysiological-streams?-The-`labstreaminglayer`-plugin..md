You should read <a href="https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file">how to write correctly a scenario file</a> first.

## Presentation of the `labstreaminglayer` plugin.

When you want to add neurophysiological measurements to your experiment, the most efficient way is to synchronize your various devices through the LSL protocol (see [this page](https://labstreaminglayer.org/#/)). OpenMATB offers the possibility to add a dedicated stream to your LSL setup.

## Basic operations

The use of the `labstreaminglayer` plugin is straight. Once started (at the top of your experiment), you can use the `marker` parameter to send any marker you want. For instance, if you want to send `Block-1` at 30 seconds, just do the following :

```
0:00:00;labstreaminglayer;start
0:00:30;labstreaminglayer;marker;Block-1
[...]
```

This marker will be available in an `OpenMATB` stream, that you can catch with a dedicated recorder. You can also decide to stream the whole session information into the `OpenMATB` outlet, with the `streamsession` parameter set to True. If so, the output stream will contain all the log information of the session (which is also available in the `sessions/` directory).

Last but not least, you have the possibility to trigger a pause at `labstreaminglayer` startup, by setting `pauseatstart` to True. It can be very useful to give you the time to add the `OpenMATB` stream to your record after it has been created: to do so, just set `pauseatstart` to True, before the plugin is started.
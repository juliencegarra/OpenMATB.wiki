You should read <a href="https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file">how to write correctly a scenario file</a> first.

## Presentation of the `instructions` plugin.

OpenMATB offers the possibility to display written instructions at desired time. The functioning of this plugin slightly differs from the task plugins, since, in the scenario script, information of the plugin must be set before the plugin is started. For instance, suppose you saved your instruction in the `includes/instructions/myinstructions.txt`, and you want to display it at start. You would do the following:

```
# Starting instruction
# It is defined *before* plugin start
0:00:00;instructions;filename;myinstructions.txt
# So the plugin knows what to display when started
0:00:00;instructions;start

0:00:00;sysmon;start
0:00:00;track;start
0:00:00;scheduling;start
0:00:00;resman;start
0:00:00;communications;start

[...]
```

The instructions bundled with OpenMATB are `includes/instructions/instructions_example_en.txt` and the files of three subfolders: `guided_tour_en/` and `guided_tour_fr/` (the guided tour of the tasks: `welcome_screen.txt`, `full.txt`, `sysmon.txt`, `track.txt`, `communications.txt`, `resman.txt`, `scheduling.txt`) and `tasks_en/` (a training session: `welcome_training.txt`, `all_tasks.txt`, one file per task, `rest_baseline.txt`, `end_training.txt`). The filename may include its subfolder, e.g. `0:00:00;instructions;filename;guided_tour_en/full.txt`.

Starting the `instructions` plugin will automatically `pause` and `hide` all the other (task) plugins. These task will be automatically resumed, and showed when the instructions are finished.

What is fundamental with instructions is that they must be formatted in a simple HTML fashion. This allow you to use some HTML tags like `<h1>`, `<h2>`, `<p>`, `<center>`, `<em>`, `<strong>`. [Pyglet documentation on github](https://github.com/pyglet/pyglet/blob/master/pyglet/text/formats/html.py) mentions that the following attributes are fully supported : B BLOCKQUOTE BR CENTER CODE DD DIR DL EM FONT H1 H2 H3 H4 H5 H6 I IMG KBD LI MENU OL P PRE Q SAMP STRONG SUB SUP TT U UL VAR.

Moreover, HTML styling allows you to display images in the body of your instructions. For instance, if you want to display an image of the OpenMATB environment, along with instructions, just insert `<p><img src=openmatb.png></p>`. The `src` image must be available in the `includes/img` folder. No image resizing feature is available, so be careful to size your image by hand before using it.

If you want your instructions to be displayed over multiple screens, just add the `<newpage>` tag where relevant in your instructions.

Note that you can also use the `maxdurationsec` parameter to define a time limit to instructions reading: each page (screen) is shown at most this duration, in seconds (0, the default: no limit). The duration is counted in real time, without the time OpenMATB was paused. Along with the `allowkeypress` parameter (set to False), you can impose instructions to be displayed for the desired time, also when they are split into several screens. A page ended this way is logged as an `input,timeout,instructions,<page number>` row and a `page_timeout` performance, and the replay ends it at the same time.

## List of `instructions` parameters

|Variable|Description|Possible values|Default|
|:----|:----|:----|:----|
|title|Title of the plugin (not displayed: the title of a blocking plugin is not displayed)|(string)|(empty)|
|taskplacement|Task location in a 3x2 canvas|`topleft`, `topmid`, `topright`, `bottomleft`, `bottommid`, `bottomright`, `fullscreen`|fullscreen|
|taskupdatetime|Delay between plugin updates (ms)|(positive integer)|15|
|filename|Name of the instructions file to use, in `includes/instructions` (may include a subfolder, e.g. `guided_tour_en/full.txt`)|(string)|(empty)|
|maxdurationsec|Maximum displaying duration of each page (seconds, 0: no limit)|(positive integer)|0|
|allowkeypress|Can the participant go to the next page with the response key|(boolean)|True|
|response-text|String chain to prompt the subject to press a continuing key|(string)|'Press SPACE to continue’|
|response-key|Keyboard key to continue|(keyboard key: pyglet key name, uppercase, e.g. `SPACE`, `RETURN`)|SPACE|



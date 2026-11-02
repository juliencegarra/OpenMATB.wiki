You should read <a href="https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file">how to write correctly a scenario file</a> first.

## Presentation of the `performance` plugin.

<img align="right" src="https://github.com/juliencegarra/OpenMATB/blob/master/website/img/performance.png">

Often, it is necessary in MATB to maintain participant engagement into the task, by feeding them back their current performance level. The `performance` plugin does it, with a simple bar.

## Basic operations

For now, the functioning of the performance plugin is the following: a performance level is computed for each task (see below), and, as MATB intends to test multitask abilities, it displays the worst performance computed on all the tasks at hand, scaled from `levelmin` to `levelmax`. The plugin allows to display a critical level, with the `criticallevel` parameter. When the performance goes below this threshold, the bar color will turn to `criticalcolor`. By default, performance level is blocked when it passes below the critical level, but you can decide to display it anyway with the `shadowundercritical` parameter set to False.

## Performance computation

For the global performance to be displayed, each task performance must be computed and normalized. Note that the following decisions are arbitrary and based on our expertise with the MATB. If you want to modify the way the various performance scores are computed, please refer to [this page](https://github.com/juliencegarra/OpenMATB/wiki/How-to-modify-automatic-performance-computation%3F).

`sysmon` – The proportion of HIT among the 4 last signal detection events (HIT, MISS or FA), on a 0:1 scale. Hitting the four last events will lead to maximum performance. In consequence, no performance score is available until four `sysmon` signal detection events have occurred.

`track` – Time proportion spent in target for the last 5 seconds. No performance is available until 5 seconds of tracking task have elapsed.

`resman` – For each target tank (A and B), the time proportion spent in its tolerance area for the last 5 seconds; the score is the mean of the two tanks. No performance is available until 5 seconds of the resources management task have elapsed. Without a tolerance area (`toleranceradius` 0), the `resman` is left out of the computation.

`communications` – The proportion of good prompts among the four last prompts. A prompt is good when one of its answers selected the correct radio with the correct frequency: a prompt answered wrong, then corrected, counts as one good prompt, and a missed prompt (no answer before `maxresponsedelay`) is a bad one. An answer without any prompt to answer (false alarm) counts as a bad prompt of its own. In consequence, no performance score is available until four prompts have been answered or missed.

The global level is the worst of these scores (0 to 1), scaled to the bar: `levelmin + worst score × (levelmax - levelmin)`.

**NB:** The number of events (4) and the duration (5 seconds) are not parameters: to change them, see [how to modify automatic performance computation](https://github.com/juliencegarra/OpenMATB/wiki/How-to-modify-automatic-performance-computation%3F).

## List of `performance` parameters
|Variable|Description|Possible values|Default|
|:----|:----|:----|:----|
|title|Title of the task, displayed if the plugin is visible|(string)|Performance|
|taskplacement|Task location in a 3x2 canvas|`topleft`, `topmid`, `topright`, `bottomleft`, `bottommid`, `bottomright`, `fullscreen`|topright|
|taskupdatetime|Delay between plugin updates (ms)|(positive integer)|50|
|levelmin|Minimum performance level|(integer)|0|
|levelmax|Maximum performance level|(integer)|100|
|ticknumber|Steps (visual) from levelmin to levelmax|(integer)|5|
|criticallevel|Level below which performance is considered critical|(integer)|20|
|shadowundercritical|Should the performance level be shadowed when under criticallevel?|(boolean)|True|
|defaultcolor|Color of the fluctuating performance bar|(color, see below)|GREEN|
|criticalcolor|Color of the performance bar when performance is critical|(color, see below)|RED|

(color): one of the color names `WHITE`, `BLACK`, `GREEN`, `RED`, `BACKGROUND`, `LIGHTGREY`, `DARKGREY`, `GREY`, `BLUE`, `CYAN`, `YELLOW`, `WHITE_TRANSLUCENT` (in any case, e.g. GREEN or green), a hexadecimal value (`#RRGGBB` or `#RGB`) or `(R,G,B,a)` (0-255).

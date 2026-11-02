You should read [the presentation of the `performance` plugin](https://github.com/juliencegarra/OpenMATB/wiki/The-performance-plugin-(performance)) first.

## Why and where to modify the computation

The `performance` plugin displays a single, global performance level. The values it shows are **not** measured by the plugin itself: each task records its own raw metrics, and the `performance` plugin reads those metrics and turns them into a normalized score. Both steps are arbitrary choices based on our own expertise with the MATB, and both can be changed.

Two layers are involved:

1. **Each task logs raw performance events** through the `log_performance(name, value)` method (defined in `plugins/abstractplugin.py`). Every call appends `value` to a list stored in the task's `self.performance[name]` dictionary, and also writes one `performance` line to the session log file.
2. **The `performance` plugin aggregates those lists** in its `compute_next_plugin_state()` method (in `plugins/performance.py`). This is the method you will edit to change *how many* events are considered, over *which* time window, and *how* the global level is combined.

```
task plugin                         performance plugin
-----------                         ------------------
log_performance("cursor_in_target", 1)
        │  appends to self.performance[...]
        ▼
self.performance = {                compute_next_plugin_state():
   "cursor_in_target": [...],  ───►   reads plugin.performance[...]
   "signal_detection": [...],         normalizes to a 0:1 score
   ...                                stores it in self.performance_levels
}                                     global = worst of all scores
```

## The aggregation method, step by step

The relevant code lives in `Performance.compute_next_plugin_state()`. It loops over every running plugin, and for each known task it computes a score in the `[0, 1]` range, stored in `self.performance_levels[task_alias]`.

### `sysmon`
```python
perf_list = [p for p in plugin.performance["signal_detection"] if p in ["HIT", "FA", "MISS"]]
if len(perf_list) >= 4:
    self.performance_levels["sysmon"] = sum([int(p == "HIT") for p in perf_list[-4:]]) / 4
```
Only the signal-detection outcomes are considered. The score is the proportion of `HIT` among the **4 last** events (`HIT`, `MISS` or `FA`), on a `0:1` scale (4 hits → `1.0`). No score exists until 4 detection events have occurred.

### `track`
```python
frames_n = int(5000 / plugin.parameters["taskupdatetime"])
if len(plugin.performance["cursor_in_target"]) >= frames_n:
    # NaN values (no target defined) are left out
    perf_list_track = [v for v in plugin.performance["cursor_in_target"][-frames_n:] if not isnan(v)]
    if perf_list_track:
        self.performance_levels["track"] = sum(perf_list_track) / len(perf_list_track)
```
The proportion of time the cursor stayed in the target over the **last 5 seconds**. The `5000` is a millisecond window converted to a number of frames using the task's own `taskupdatetime`. No score until 5 seconds have elapsed. The `NaN` values (no target area: `targetproportion` 0) are left out.

### `resman`
Same logic as `track`, but averaged over **both** target tanks (`a_in_tolerance` and `b_in_tolerance`) over the last 5 seconds (the mean of the two tanks). The `NaN` values (no tolerance area: `toleranceradius` 0) are left out as well.

### `communications`
```python
# The last 4 prompts, not answers: a prompt answered wrong then corrected is one good prompt.
# An answer without target (FA, no prompt_number) counts as a bad prompt of its own
numbers = plugin.performance.get("prompt_number", [])
prompts_good = dict()
for n, (r, f) in enumerate(zip(plugin.performance["correct_radio"], plugin.performance["response_deviation"])):
    number = numbers[n] if n < len(numbers) else None
    key = number if isinstance(number, int) else ("answer", n)
    prompts_good[key] = prompts_good.get(key, False) or bool(r and round(f, 1) == 0)
if len(prompts_good) >= 4:
    all_good = list(prompts_good.values())[-4:]
    self.performance_levels["communications"] = sum(all_good) / len(all_good)
```
An answer is good only when **both** the correct radio was selected **and** the frequency deviation is zero. The answers are grouped by prompt (`prompt_number`): a prompt is good when one of its answers is good, so a prompt answered wrong, then corrected, is one good prompt. A missed prompt (logged with `correct_radio` False) is a bad prompt, and an answer without any prompt (false alarm, no `prompt_number`) counts as a bad prompt of its own. The score is the proportion of good prompts among the **4 last** ones.

### The global level
```python
if len(self.performance_levels) > 0:
    level_min, level_max = self.parameters["levelmin"], self.parameters["levelmax"]
    self.current_level = level_min + min(self.performance_levels.values()) * (level_max - level_min)
else:
    self.current_level = self.parameters["levelmax"]
```
The global level is simply the **worst** of all task scores, scaled from `levelmin` to `levelmax` (`0:100` by default). This reflects the multitasking philosophy of the MATB: doing well requires keeping *every* task above water.

## Common modifications

### Change the number of events or the time window
The "magic numbers" are the only thing you need to touch:

- `sysmon`: replace the `4` (the `>= 4` guard, the `[-4:]` slice and the divisor) with the number of recent events you want to average.
- `communications`: replace the `4` (the `>= 4` guard and the `[-4:]` slice) with the number of recent prompts you want to average.
- `track` / `resman`: replace `5000` (milliseconds) with a longer or shorter window. Keep the `int(window_ms / taskupdatetime)` conversion so it stays correct regardless of the task update rate.

> **Tip:** these numbers are not scenario parameters: they are hard-coded constants in `compute_next_plugin_state()`.

### Change the global combination policy
Replace the `min(...)` line to use another policy. For example, an unweighted average instead of the worst score:
```python
scores = list(self.performance_levels.values())
self.current_level = level_min + (sum(scores) / len(scores)) * (level_max - level_min)
```
Or a weighted average if some tasks matter more:
```python
weights = {"sysmon": 0.4, "track": 0.2, "resman": 0.2, "communications": 0.2}
total_w = sum(weights[t] for t in self.performance_levels)
score = sum(self.performance_levels[t] * weights[t] for t in self.performance_levels) / total_w
self.current_level = level_min + score * (level_max - level_min)
```

### Add a new task to the computation
Any plugin that calls `log_performance(name, value)` exposes a `self.performance[name]` list. To make a new task contribute to the global level, add an `elif p == "yourtask":` branch in the loop, read the relevant `plugin.performance[...]` list, normalize it to `[0, 1]`, and store the result in `self.performance_levels["yourtask"]`. The existing branches are the template to follow.

The raw metric names currently logged by each task are:

|Task|Useful `performance` keys|
|:----|:----|
|`sysmon`|`signal_detection` (`HIT` / `MISS` / `FA`)|
|`track`|`cursor_in_target` (0/1 per frame)|
|`resman`|`a_in_tolerance`, `b_in_tolerance` (0/1 per frame)|
|`communications`|`correct_radio` (bool), `response_deviation` (float), `prompt_number` (the prompt an answer belongs to)|

If your new task does not yet log anything, call `self.log_performance("my_metric", value)` from inside its own `compute_next_plugin_state()` (or wherever the event happens), exactly as the built-in tasks do.

## Reminder: critical level and shadowing

Once the global level is computed, the plugin applies the critical-level logic (still in `compute_next_plugin_state()`):

```python
self.under_critical = self.current_level < self.parameters["criticallevel"]
self.displayed_color = self.parameters["defaultcolor"] if not self.under_critical else self.parameters["criticalcolor"]
if self.under_critical and self.parameters["shadowundercritical"]:
    self.displayed_level = self.parameters["criticallevel"]   # clamp at the threshold
else:
    self.displayed_level = self.current_level
```

So `criticallevel`, `criticalcolor`, `defaultcolor` and `shadowundercritical` control the *display* and are configurable from the scenario, while everything described above controls the *computation* and currently requires editing `plugins/performance.py`.

You should read [the session log file](https://github.com/juliencegarra/OpenMATB/wiki/The-session-log-file) first.

## Presentation

A session file has one row per event or frame: it is complete, but not ready for statistics. The `session_exporter.py` script, at the root of the repository, turns one or several session files into three tables, ready for R, JASP, SPSS or a spreadsheet:

|File|One row per|Content|
|:----|:----|:----|
|`trials.csv`|Trial of a discrete task (`sysmon` failure, `communications` answer)|Its outcome, its response time, who resolved it|
|`summary.csv`|Session|The aggregated scores of each task, and the questionnaire answers|
|`timeseries.csv`|Sampling interval (1 s by default) of each session|The continuous measures of `track` and `resman`|

It only needs Python (no third-party library).

## Usage

```bash
python session_exporter.py sessions/2026-02-25/12_260225_101530.csv     # One session
python session_exporter.py sessions/2026-02-25/ --output-dir results/    # All the sessions of a folder
python session_exporter.py a.csv b.csv --sep semicolon --interval 0.5
```

|Option|Description|Default|
|:----|:----|:----|
|`inputs`|One or more session files, or folders that contain them (their `.csv` files)|(required)|
|`--output-dir`|Folder where the three files are written|`.` (current folder)|
|`--interval`|Sampling interval of `timeseries.csv`, in seconds|`1.0`|
|`--sep`|Separator of the output files: `comma`, `tab` or `semicolon` (e.g. for a French Excel)|`comma`|

The `session` column of each table is the name of the session file (without `.csv`): the tables of several sessions can be merged or filtered by it. A file without any performance row is skipped, with a warning.

## `trials.csv`

|Column|Description|
|:----|:----|
|`session`, `scenario_time`, `task`, `trial_number`|The session, the scenario time (s), the task (`sysmon` or `communications`) and the number of the trial|
|`gauge_name`, `signal_detection`|`sysmon`: the gauge, and `HIT`, `MISS` or `FA`|
|`sdt_value`, `response_was_needed`, `target_radio`, `responded_radio`, `target_frequency`, `responded_frequency`, `correct_radio`, `response_deviation`, `prompt_number`|`communications`: the outcome of the answer (`HIT`, `MISS`, `FA`, `BAD_RADIO`, `BAD_FREQ`), the expected and given radio and frequency, the frequency error, and the prompt the answer belongs to|
|`response_time_sec`|Response time, in seconds|
|`resolved_by`|`human`, or `agent` / `auto` when the automatic solver resolved the trial|

## `summary.csv`

Only the **human** performance is counted: the trials resolved by the automatic solver are left out, and so are the continuous data recorded while a task was automated.

- `duration_sec`: duration of the session (scenario time);
- `sysmon_*`: number of trials, `HIT` / `MISS` / `FA` counts, hit rate (`HIT / (HIT + MISS)`), mean, median and standard deviation of the response times;
- `track_*`: proportion of time in the target, mean and standard deviation of the distance to the center (in pixels, and `_relative` in half-sizes of the target, the same on every screen), number of excursions out of the target and mean time to come back;
- `comms_*`: counted per prompt, as the `performance` plugin: number of prompts (`comms_n_trials`) and of answers, prompts answered wrong then corrected, `HIT` / `MISS` / `FA` / `BAD_RADIO` / `BAD_FREQ` counts, hit rate (among the prompts that needed an answer), mean and median response times, mean frequency error;
- `resman_*`: for each target tank (`a`, `b`), proportion of time in the tolerance area, mean and standard deviation of the distance to the target level, number of excursions and mean time to come back; `resman_mean_deviation_ab`, the mean of both tanks;
- `scale_<title>_<n>`: the answer to each scale of the questionnaires (`<title>` is the short title of the scale, `<n>` the presentation number of the questionnaire), and `scale_pages_timed_out_<n>`, the number of its pages ended by `maxdurationsec`.

## `timeseries.csv`

One row per interval: `time_sec`, `track_in_target`, `track_deviation`, `track_deviation_relative`, `resman_a_in_tolerance`, `resman_b_in_tolerance`, `resman_a_deviation`, `resman_b_deviation`, and `track_auto` / `resman_auto` (was the task automated at this time?).

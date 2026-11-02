OpenMATB offers the possibility to present and record responses from a questionnaire, at any desired time. Available questionnaires can be found in the `includes/questionnaires` folder: `confiance_fr.txt`, `instantaneous_self_assessment_en.txt`, `nasatlx_en.txt`, `nasatlx_fr.txt`, `nasatlxshort_en.txt` and `questionnaire_example_en.txt`.

## Present a questionnaire
To present a questionnaire during the experiment, all one has to do is adding the corresponding statement at the desired time, in the relevant scenario file. For instance, if the english version of the Nasa-TLX has to be presented after 1 minute of multitasking, one should add the following to the scenario : 
```
# Scale name can be stated at any time (before it is presented)
0:00:00;genericscales;filename;nasatlx_en.txt
0:01:00;genericscales;start
```

## Create a custom scale
For the need of the experiment, one might want to create a custom scale. To do so : 
1. Copy-paste `questionnaire_example_en.txt`
2. Rename it like you want
3. Complete the file with the scale items, following the given template (see below)

Each item of the scale must be formatted like the following

`[Short_title;]Question;minimumName/maximumName;minimumValue/maximumValue/defaultValue`

(`minimumName` and `maximumName` are the two labels that limit the scale, e.g., LOW and HIGH. The short title is optional: without it, the question is also the title)

```
# This is a scale template

# For each item, you must indicate the question, the name of the minimal scale value (e.g., Very Low),
# the name of the maximal scale value (e.g., Very high), as well as the minimum, maximum
# and default value for each question.

# Each item must be formatted like the following :
# [Short_title;]Question;minimumName/maximumName;minimumValue/maximumValue/defaultValue
# minimumName and maximumName are the two labels that limit the scale

# Item 1
Short title;Question;Minimum/Maximum;0/50/25

# Item 2
Short title;Question;Minimum/Maximum;0/50/25

# ...

```

A questionnaire can be split into several screens with the `<newpage>` tag, and a screen can get a title with `<h1>your title</h1>` (see `questionnaire_example_en.txt`). The answers of all the screens are logged when the questionnaire ends.

As for instructions, the `maxdurationsec` parameter limits the time each screen is shown (seconds, real time, 0 by default: no limit). A screen ended this way keeps the current values of its scales, and is logged as an `input,timeout,genericscales,<page number>` row and a `page_timeout` performance, so that the analysis can tell it apart from a screen validated by the participant.

## Answer a questionnaire

The participant selects a scale with the `UP` and `DOWN` arrow keys, sets its value with the `LEFT` and `RIGHT` arrow keys (or with the mouse), and validates the screen with the response key (`SPACE` by default).

## List of `genericscales` parameters

|Variable|Description|Possible values|Default|
|:----|:----|:----|:----|
|filename|Name of the questionnaire file to use, in `includes/questionnaires` (may include a subfolder)|(string)|(empty)|
|maxdurationsec|Maximum displaying duration of each screen (seconds, 0: no limit)|(natural integer)|0|
|allowkeypress|Are the keys enabled (the arrow keys and the response key)? With False, the scales can only be set with the mouse, and only `maxdurationsec` ends a screen|(boolean)|True|
|response-text|String chain to prompt the subject to press the validation key|(string)|Press SPACE to validate|
|response-key|Keyboard key to validate|(keyboard key: pyglet key name, uppercase, e.g. `SPACE`, `RETURN`)|SPACE|
|showvalue|Should the current value of each scale be displayed next to it?|(boolean)|False|

As for the `instructions` plugin, starting `genericscales` pauses and hides the task plugins, which are resumed and shown when the questionnaire ends, and the plugin stops by itself.

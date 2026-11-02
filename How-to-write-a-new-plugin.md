This page is advanced: it requires basic Python skills. You should read [how to write correctly a scenario file](https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file) first.

A plugin is a Python class, in the `plugins` folder, that the scenario can start, stop, pause, hide and configure. The tasks (`sysmon`, `track`...) and the other plugins (`instructions`, `parallelport`...) are all built this way, so they are the best examples to follow. `plugins/generictrigger.py` is the smallest one.

## How OpenMATB finds a plugin

The scenario alias of a plugin is its class name in lower case: the line `0:00:00;counter;start` creates the `Counter` class of the `plugins` module. So:

1. write the class in `plugins/counter.py`;
2. import it in `plugins/__init__.py`: `from .counter import Counter  # noqa: F401`.

The plugin is created (without arguments) when the scenario is loaded, if the scenario mentions its alias.

## A minimal example

The following plugin displays how many times the participant pressed a key, and logs each press:

```python
# plugins/counter.py
from __future__ import annotations

from typing import Any, Callable

from core import validation
from core.widgets import Simpletext
from plugins.abstractplugin import AbstractPlugin


class Counter(AbstractPlugin):
    def __init__(self, label: str = "", taskplacement: str = "topright", taskupdatetime: int = 100) -> None:
        # The title (translated with _()), the default location and the update period (ms)
        super().__init__(_("Counter"), taskplacement, taskupdatetime)

        # One validation method per parameter that the scenario can set
        self.validation_dict: dict[str, Callable[..., Any]] = {"key": validation.is_key}

        self.parameters.update(dict(key="SPACE"))
        self.keys.add(self.parameters["key"])  # The keys the plugin listens to
        self.presses: int = 0

    def create_widgets(self) -> None:
        super().create_widgets()  # The title, the frame, the automation state...
        self.add_widget("count", Simpletext, container=self.task_container, text="0")

    def compute_next_plugin_state(self) -> bool:
        # Called every taskupdatetime ms, while the plugin is started and not paused
        if not super().compute_next_plugin_state():
            return False
        # ... the logic of the task
        return True

    def refresh_widgets(self) -> bool:
        # Update the display (only when the plugin is visible)
        if not super().refresh_widgets():
            return False
        self.get_widget("count").set_text(str(self.presses))
        return True

    def do_on_key(self, keystr: str, state: str, emulate: bool = False) -> str | None:
        keystr = super().do_on_key(keystr, state, emulate)  # None if the key must be ignored
        if keystr is None or state != "press":
            return keystr
        self.presses += 1
        self.log_performance("presses", self.presses)
        return keystr
```

And in a scenario (the scheduling panel also uses `topright`, so it is not started here):

```
0:00:00;counter;key;ENTER
0:00:00;counter;start
0:01:00;counter;stop
```

## What `AbstractPlugin` gives

**Parameters.** `self.parameters` holds the values that the scenario can set (`title`, `taskplacement` and `taskupdatetime` are already there). A nested dictionary gives the hierarchical names: `self.parameters["light"]["1"]["color"]` is set with `light-1-color`. Every parameter that the scenario may set needs a validation method in `self.validation_dict` (see `core/validation.py`: `is_boolean`, `is_color`, `is_natural_integer`, `is_key`...): otherwise the scenario check reports a warning. Its value reaches the plugin already converted (e.g. a boolean, a color tuple).

**Actions.** `start`, `stop`, `pause`, `resume`, `show` and `hide` are methods of `AbstractPlugin`: override them only to add something, and call `super()`.

**The update cycle.** At each frame, the scheduler calls `update()`, which runs `compute_next_plugin_state()` every `taskupdatetime` ms (not while paused), then `refresh_widgets()`. Keep the logic in the first one and the display in the second one.

**Widgets.** `create_widgets()` is called when the plugin starts. `self.task_container` is the area of the task (under its title); `reduce_and_translate()` gives a part of it. The widgets are in `core/widgets` (`Simpletext`, `SimpleHTML`, `Frame`, `Slider`...). Change them through their methods (e.g. `set_text`): they log their state, which is what the [replay](https://github.com/juliencegarra/OpenMATB/wiki/Replay-a-session) reads. The area of each widget is logged (`aoi` rows).

**Keys and joystick.** Add the keys to `self.keys`, and override `do_on_key(keystr, state, emulate)`: it receives the keyboard keys and the joystick buttons (`JOY_BTN_1`...), pressed or released. A parameter whose name contains `key` updates `self.keys` when the scenario changes it. The tracking task receives the joystick position in `get_joystick_inputs(x, y)`.

**Logging.** `self.log_performance(name, value)` writes a `performance` row to the session file, and keeps the values in `self.performance[name]` (the [performance plugin](https://github.com/juliencegarra/OpenMATB/wiki/How-to-modify-automatic-performance-computation%3F) reads them there). `self.logger.log_manual_entry(text)` writes a `manual` row.

**Automation.** A plugin with an `automaticsolver` parameter is played by the agent when it is True (see [the automation agents](https://github.com/juliencegarra/OpenMATB/wiki/The-automation-agents)).

**Location.** `taskplacement` is one of the six areas of the window (`topleft`... `bottomright`), `fullscreen`, or `invisible` for a plugin without display (e.g. `parallelport`). The six areas are used by the default tasks: a new visible plugin takes the area of a task that is not started, or `fullscreen`.

## Before using it

- Test it with a short scenario, then check the session file and the replay.
- If the plugin has parameters, describe them in `parameters.csv` and, if it is useful to others, propose it to the project.

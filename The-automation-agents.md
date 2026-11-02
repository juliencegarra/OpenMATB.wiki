You should read <a href="https://github.com/juliencegarra/OpenMATB/wiki/How-to-build-a-scenario-file">how to write correctly a scenario file</a> first.

## Presentation

When the `automaticsolver` parameter of a task is True, the task is played by an **agent**. Since version 1.5, the agent plays like a participant: it sends the same keys and joystick moves (e.g. `F1` to resolve the first scale failure, the arrow keys and `ENTER` in the communications task). Its inputs are logged in the session file as `input` rows of the `agent` module, so that the replay shows them and the analysis can tell them apart from the participant's (the `resolved_by` performance of a trial is `agent` or `auto`; see [the session log file](https://github.com/juliencegarra/OpenMATB/wiki/The-session-log-file)).

```
0:00:00;sysmon;start
# The system monitoring is played by the agent between 0:01:00 and 0:03:00
0:01:00;sysmon;automaticsolver;True
0:03:00;sysmon;automaticsolver;False
```

While a task is automated, the participant's inputs on this task are ignored, and the task displays `AUTO` instead of `MANUAL` (if `displayautomationstate` is True).

## Choose the agent

A scenario uses the `default` agent, unless a `system;agent` command selects another one (for all the tasks):

```
0:00:00;system;agent;default
```

The available agents are listed in `agents/__init__.py` (`AGENT_REGISTRY`). In the current version, `default` and `supervisory` are the same agent. An unknown agent name is reported as an error of the scenario.

## The `default` agent

|Task|What it does|
|:----|:----|
|`sysmon`|Presses the key of a failing gauge `automaticsolverdelay` ms after the failure started (task time, pauses excluded). It resolves every failure (scales and lights)|
|`track`|Pushes the joystick fully toward the center of the target, on both axes, at every update|
|`communications`|For each prompt waiting for an answer: selects the target radio, tunes its frequency, then validates (`ENTER`)|
|`resman`|Turns the pumps on and off with three rules: (1) the pumps that draw from a non-depletable tank are on; (2) a pump is turned on when its target tank is under its target level - 50, off when it is over its target level + 50; (3) the pumps between the tanks A and B balance them|

## Write your own agent

This section requires basic coding skills. An agent is a class that inherits from `AbstractAgent` (`agents/abstract_agent.py`):

```python
from typing import Any

from agents.abstract_agent import AbstractAgent


class SlowAgent(AbstractAgent):
    """Resolves the system monitoring failures after 5 s, and nothing else"""

    def __init__(self) -> None:
        super().__init__(name="slow", automode_string="AUTO")

    def on_plugin_update(self, plugin: Any, scenario_time: float) -> None:
        # Called at each update of each task whose automaticsolver is True
        if plugin.alias == "sysmon":
            for gauge in plugin.get_gauges_on_failure():
                if gauge["_response_start"] is not None and plugin.task_time - gauge["_response_start"] >= 5:
                    self.send_key(plugin, gauge["key"])

    def on_failure_started(self, plugin: Any, gauge: dict) -> dict:
        # Called when a sysmon failure starts: the failure still ends after alerttimeout if not resolved
        return {"delay": plugin.parameters["alerttimeout"]}
```

Then add it to `AGENT_REGISTRY` in `agents/__init__.py` (`"slow": SlowAgent`), and select it in the scenario: `0:00:00;system;agent;slow`. The agent is created without arguments.

`AbstractAgent` gives the agents:

- `send_key(plugin, keystr, state="press")`: sends a key to the task, as the participant would, and logs it;
- `send_joystick(plugin, x, y)`: moves the joystick (`x` and `y` from -1 to 1) of the tracking task, and logs it;
- `compute_tracking_compensation(...)`: a proportional joystick compensation toward the center;
- `compute_comms_action(active_radio, target_radio, keys)`: the next key to answer a communications prompt;
- `allows_human_input` (False by default): set it to True to let the participant use the keys of the automated tasks too (e.g. an assisting agent; the mouse stays disabled).

`agents/default_agent.py` is the example to follow for the four tasks.

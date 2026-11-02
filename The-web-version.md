Since version 1.5, OpenMATB also runs in a web browser, with no installation for the participants: the same scenario files, plugins, session files and replay as the desktop version. Python runs in the page thanks to [Pyodide](https://pyodide.org), and pyglet 3 draws with WebGL. A demo runs on the [website](https://juliencegarra.github.io/OpenMATB/) (Demo tab).

This page is an overview: the details are in [WEB.md](https://github.com/juliencegarra/OpenMATB/blob/master/WEB.md).

## Build and host

```bash
python web/build.py --serve    # Build web/dist and test it on http://localhost:8000
```

`web/dist` is a static site: it can be hosted on any web server (served over HTTP: `file://` does not work), e.g. GitHub Pages. Each [release](https://github.com/juliencegarra/OpenMATB/releases/latest) also contains the web version ready to host: the static site, a JATOS study, and SCORM and cmi5 packages. Set `config.ini` (scenario, language, where the session files go) before building: it is part of the site.

The start page lets the participant choose the language, run the scenario or replay a session. These choices can also be given in the page address: `?lang=fr_FR`, `?scenario=basic.txt`, `?mode=replay`, `?session=12`; `?demo=1` runs the demo without recording anything.

## Collect the session files

By default, the session file is downloaded on the participant's computer at the end. `web_session_output` in `config.ini` sends it elsewhere (a comma-separated list, e.g. `webdav, download`):

|Value|Where the file goes|
|:----|:----|
|`download` (default)|Downloaded on the participant's computer|
|`webdav`|A folder of a web server (`web_webdav_url`), every 10 s and at the end|
|`jatos`|The results of a [JATOS](https://www.jatos.org) study, compressed, every 10 s and at the end|
|`datapipe`|Google Drive, Dataverse or Zenodo through [DataPipe](https://pipe.jspsych.org) (`web_datapipe_experiment`), compressed, at the end|
|`none`|Only kept in the browser storage|

The files are also kept in the browser storage, so they can be replayed later from the same browser. The compressed files (`.csv.gz`) can be replayed as they are, and read directly by `pandas.read_csv`.

## Run it from a learning management system

`python web/build.py --scorm` (SCORM 1.2; `--scorm 2004`) and `python web/build.py --cmi5` build a package to import in Moodle, Canvas, Blackboard, SCORM Cloud... The LMS records the start, the completion, the time spent and the name of the session file. The session file itself is not stored in the LMS (too large): it goes where `web_session_output` says.

## Differences with the desktop version

- **Browser**: use **Chrome or Edge**. Firefox pauses the page for 0.1 to 1 s every few seconds: the start page warns about it (`web_browser_check`: `warn`, `block` or `off`).
- **Hidden page**: the scenario is paused when the page is hidden (tab change, minimized window). The session file logs it (`visibility` entries), as the pauses of the page longer than 100 ms (`freeze` entries), the browser and the system.
- **Sound** starts after the first click (the "Start" button), as required by browsers.
- **Joysticks** are read with the browser Gamepad API: a joystick is revealed once one of its buttons has been pressed (the start page shows it).
- **Response times** run from the drawing of the first frame showing the stimulus to the browser timestamp of the key: see [response time accuracy in the web version](https://github.com/juliencegarra/OpenMATB/wiki/Response-time-accuracy-in-the-web-version).
- **Session numbers** are random 6-digit numbers.

## Psychophysiology in the browser

Browsers cannot reach a parallel port or Lab Streaming Layer directly:

- **USB trigger box** (Chrome or Edge): with `web_serial_trigger=True`, the values of the `parallelport` plugin are written to a serial port (Brain Products TriggerBox, BioSemi USB trigger interface, an Arduino...). The scenarios do not change. The port is chosen on the start page.
- **Lab Streaming Layer**: run `python web/lsl_bridge.py` on the participant's computer (it needs `pylsl`) and set `web_lsl_bridge=ws://127.0.0.1:8766`. The bridge creates the same `OpenMATB` stream as the desktop version.

See also [how to synchronize OpenMATB with neurophysiological streams](https://github.com/juliencegarra/OpenMATB/wiki/How-to-synchronize-OpenMATB-with-neurophysiological-streams%3F).

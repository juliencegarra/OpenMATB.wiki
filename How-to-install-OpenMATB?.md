## Requirements

OpenMATB requires Python 3.10 (or above) and only depends on the following third-party libraries:

- [pyglet](https://github.com/pyglet/pyglet) (version 2, pinned in `requirements.txt`; the web version uses pyglet 3)
- [pyparallel](https://github.com/pyserial/pyparallel) (optional, only for the `parallelport` plugin: it is not installed by `requirements.txt`, use `pip install pyparallel`, and on Windows also install the InpOut32 driver; the parallel port is not supported on macOS)
- [rstr](https://github.com/leapfrogonline/rstr)
- [pylsl](https://github.com/chkothe/pylsl)

The program is compatible with Windows, Mac and Linux systems, and also runs in a web browser (see [WEB.md](https://github.com/juliencegarra/OpenMATB/blob/master/WEB.md)). To run perfectly, the software requires only a personal computer and a joystick for the tracking task (or the mouse, with `system;mousecontrol;True`).

## Cross-platform installation

The first thing to do is to [install python 3.10](https://www.python.org/downloads/) (or above) on your computer.

To execute OpenMATB on most platforms, simply clone the current repository to a given local folder. Then, make sure you installed the correct python libraries with pip. The correct library versions are written in `requirements.txt`. You can use the `-r` flag of `pip` to install everything at once.

(In the commands below, replace `python` with `py`, under Windows)

```bash
python -m pip install -r requirements.txt
```

You can now launch OpenMATB by executing the `main.py` file with python 3.10 (or above).

```bash
python main.py
```

### Virtual environment

If you want to create a dedicated python installation (so various python projects won’t overlap), you might want to create a virtual environment in your local repository. To do so, follow the instructions detailed on this [related page](https://docs.python.org/3/tutorial/venv.html).

**Warning:** be sure to create the virtual environment into a directory named `.venv`. If you want to use another name, make sure to change the `main.py` [shebang](https://docs.python.org/3/tutorial/appendix.html#tut-scripts) (`#! .venv/bin/python3`) that allows its direct execution with the distribution installed in the virtual environment.

Once the virtual environment is set, you must activate it to install the required dependencies into it:

- **Under Linux and macOS**: `source .venv/bin/activate`
- **Under Windows**: `.venv\Scripts\activate.bat` (see [this page](https://docs.python.org/3/tutorial/venv.html) for more information).

Now that your virtual environment is activated, just install the dependencies as you would do for a "global" python distribution.

```bash
python -m pip install -r requirements.txt
```

Finally, you can simply execute the `main.py`. Two possibilities here :

1. You can activate the OpenMATB virtual environment and type `python main.py` in the shell;
2. Or you can execute `main.py` and let the shebang find the virtual distribution for you. In that case, (a) no need to activate the virtual environment, (b) be sure that you made the `main.py` file executable.


### Use of compiled source

If you don't mind not seeing all the source files, you might want to use compiled versions of the software. The good thing here is that you install neither python nor its dependencies to make OpenMATB work.

- **For Windows**: the [installer](https://github.com/juliencegarra/OpenMATB/releases/latest/download/OpenMATB-Setup.exe) or the [portable version](https://github.com/juliencegarra/OpenMATB/releases/latest/download/OpenMATB-Portable.zip) of the [latest release](https://github.com/juliencegarra/OpenMATB/releases/latest)
- **For Linux**: coming soon

The releases also contain the web version, ready to host (static site, JATOS study, SCORM and cmi5 packages).

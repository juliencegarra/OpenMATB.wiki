OpenMATB is compiled with [Nuitka](https://nuitka.net/) into a standalone folder, which runs without any Python installation. The Windows installer and the portable version of each [release](https://github.com/juliencegarra/OpenMATB/releases/latest) are built this way by the GitHub Actions workflow `.github/workflows/build-windows.yml` (**Build and release**).

## The release workflow

The workflow runs when a release tag is pushed (e.g. `1.5.1`), or by hand from the **Actions** tab of the repository (**Build and release** > **Run workflow**). Run by hand, it only builds the files (downloadable as artifacts of the run), unless a `release_tag` is given (e.g. `1.5.1`): the files are then added to that existing release.

It builds:

- the Windows version (Python 3.11, on `windows-latest`):
  1. Nuitka compiles `main.py` into the `main.dist` folder (see the command below);
  2. [Inno Setup](https://jrsoftware.org/isinfo.php) 6 builds the installer `OpenMATB-Setup.exe` from `main.dist`, with the script `installer/openmatb.iss`;
  3. the portable version, `OpenMATB-Portable.zip`, is the `main.dist` folder zipped (as an `OpenMATB` folder);
- the web packages (`python web/build.py --release release`): static site, JATOS study, SCORM and cmi5 packages (see [WEB.md](https://github.com/juliencegarra/OpenMATB/blob/master/WEB.md)).

## Compile by hand under Windows

Install Nuitka and the dependencies (`pylsl` and `pyparallel` are optional):

```bash
python -m pip install nuitka ordered-set
python -m pip install -r requirements.txt
```

Then, from the root of the repository:

```bash
python -m nuitka --standalone --assume-yes-for-downloads --windows-console-mode=disable --output-filename=OpenMATB.exe --include-data-dir=./includes=includes --include-data-dir=./locales=locales --include-data-file=config.ini=config.ini --include-data-file=VERSION=VERSION --include-data-file=LICENSE=LICENSE --include-data-file=README.md=README.md --remove-output main.py
```

The `main.dist` folder contains `OpenMATB.exe` and all the files it needs: zip it to get a portable version. To build the installer, install [Inno Setup](https://jrsoftware.org/isinfo.php) 6 and run (with the version number of the `VERSION` file):

```
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" /DMyAppVersion=1.5.1 installer\openmatb.iss
```

The installer is written to `installer/Output/OpenMATB-Setup-<version>.exe`.

## Compile under Linux

The `linux_compilation.sh` script runs the same Nuitka compilation (without the Windows options), from the `.venv` virtual environment:

```bash
source .venv/bin/activate
python3 -m nuitka --standalone --include-data-dir="./includes"="includes" --include-data-dir="./locales"="locales" --include-data-file="config.ini"="config.ini" --include-data-file="VERSION"="VERSION" --include-data-file="LICENSE"="LICENSE" --include-data-file="README.md"="README.md" --remove-output main.py
```

The `VERSION` file is needed, since OpenMATB reads it at start (before version 1.5.2, the script did not include it: add `--include-data-file="VERSION"="VERSION"`). The program is then `main.dist/main.bin`.

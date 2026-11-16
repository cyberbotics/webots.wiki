## Extra packages

Some extra packages may be useful:
- `swig` is needed to compile the Java API wrappers.
- `mingw-w64-ucrt-x86_64-boost` is needed to compile the ROS controller.
- `mingw-w64-ucrt-x86_64-opencv` is needed to compile the OpenCV howto demo.

These packages may be installed individually with the `pacman -S <package_name>` command line.
Alternatively, you can install all of them from the following script:

``` shell
./scripts/install/msys64_installer.sh --all
```

## Test and Debugging packages

Some extra packages are useful to contribute to the development:
- `mingw-w64-ucrt-x86_64-clang` and `mingw-w64-ucrt-x86_64-cppcheck` are needed to check the coding style.
- `mingw-w64-ucrt-x86_64-gdb` is needed for debugging.

To install all these packages in addition to the previous ones, launch the script with the '--dev' argument instead:

``` shell
./scripts/install/msys64_installer.sh --dev
```

## Python

This is needed only if you want to run Python robot controllers such as the [SUMO](http://sumo.dlr.de/index.html) interface, or Python-based scripts such as the Webots web service or the [OSM](https://www.openstreetmap.org) importer. You must install a recent version of Python (64 bit) from https://www.python.org. We recommend to install Python for all users in `C:\Program Files\Python3xx`. Then, you should update your `~/.bash_profile` file by uncommenting the appropriate line(s) to set the `PYTHON_HOME`. Don't forget to reload your `.bash_profile`:

``` shell
source ~/.bash_profile
````

Pip is installed in `C:\Program Files\Python3xx\Scripts` and should be used to install Python modules. Updating it is recommended from a MSYS2 console running in Administrator mode:

![msys2_admin](https://user-images.githubusercontent.com/1264964/46080459-4580e680-c19a-11e8-843d-79c30ca805e5.png)

```
python -m pip install --upgrade pip
```

## Webots web service

This is needed only to run Webots as a web service (*simulation_server.py* in the cloud).

Install Python and the following modules:

``` shell
python -m pip install websocket-client
python -m pip install tornado
python -m pip install nvidia-ml-py3
python -m pip install psutil
python -m pip install wmi
python -m pip install pypiwin32
python -m pip install requests
```

Install `subversion` (needed by *simulation_server.py* to checkout GitHub repositories):
```
pacman -Syuu subversion
```


## Automobile tools

This is needed only if you want to use the automobile tools (including the OpenStreetMap importer)

Install Python and follow the instructions here: https://www.cyberbotics.com/doc/automobile/openstreetmap-importer#windows

## InnoSetup

This is needed only if you want to create a Webots binary setup package for distribution on Windows.

Install InnoSetup version 6.2.1 or later from http://www.jrsoftware.org/isdl.php or from this script:

``` shell
./scripts/install/inno_setup_installer.sh
```

## Visual Studio Code

This is needed only if you don't already have a good source code editor installed on your computer.

## Java

This is needed only if you want to compile and run Webots Java controllers.

Install version 25 (or later) of the 64-bit version of the [OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download) by downloading the `msi` installer. Then, you should update your `~/.bash_profile` file to set the `JAVA_HOME` appropriately.

## MATLAB

This is needed only if you want to program robots using MATLAB.

Install the latest version of MATLAB and update your `~/.bash_profile` file to set the `MATLAB_HOME` appropriately.

## Update packages

This operation should be performed regularly to be up-to-date with the latest version of the packages.

_Note: it may sometimes break Webots if an updated package is broken or incompatible with the previous one._

```
pacman -Syuu
cd $WEBOTS_HOME/scripts/install/
./msys64_installer.sh
```

## Web interface with wren.js

This is needed only if you want to compile the renderer of the web interface: `wrenjs.js`, `wrenjs.wasm`, `wrenjs.data` and `enum.js` in `resources/web/wwi`.
It needs pyclibrary and Emscripten.

#### pyclibrary

Install [Python](#python) first.
Then create a virtual environment holding pyclibrary in the `dependencies` folder of Webots, where the Makefile looks for it.
Run the following commands from the Webots home folder:
```
"$PYTHON_HOME/python" -m venv dependencies/pyclibrary-venv
dependencies/pyclibrary-venv/Scripts/python -m pip install pyclibrary
```

If you defined `WEBOTS_DEPENDENCY_PATH` in your `~/.bash_profile`, create the virtual environment in that folder instead.

#### Emscripten

Install the Emscripten package of MSYS2:
```
pacman -S mingw-w64-ucrt-x86_64-emscripten
```

Then uncomment the following line in your `~/.bash_profile`, or add it if your profile is older than this line of `scripts/install/bash_profile.windows`:
```
export EMSDK=/ucrt64/lib/emscripten
```

Reload your `.bash_profile`:
```
source ~/.bash_profile
```

`make` then compiles the renderer with the rest of Webots.
To compile the renderer alone, run the following command from the Webots home folder:
```
make -C src/wren release
```

#### Emscripten from emsdk

Alternatively, you can install Emscripten with emsdk, as on Linux.
Run the following commands in a MSYS2 terminal:
```
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
```

Then uncomment the line `source $HOME/emsdk/emsdk_env.sh >/dev/null 2>&1` in your `~/.bash_profile`, or add it.

If you encounter an error like `[WinError 2] The system cannot find the file specified: '\\\\?\\C:/'`, replace the first line of `fix_potentially_long_windows_pathname` from `emsdk.py` by:
```
def fix_potentially_long_windows_pathname(pathname):
  if MSYS or not WINDOWS:
```

## Installation Procedure

### Prerequisites: MSYS2 Development Environment and Git

MSYS2 is used a development environment on Windows, you can install it as follow:

- Install MSYS2 from https://msys2.github.io (select the 64 bit version and follow the installation instructions). In the rest of these instructions we assume it is installed in `C:\msys64`.
- Install git with `pacman -S git`.

### Clone the Github Repository

From the MSYS terminal create these sub-directories in your home directory and clone the repository:

``` shell
cd ~
mkdir develop
cd develop
git config --global credential.helper store
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
git config --global push.default simple
git clone https://github.com/omichel/webots.git
cd webots
git submodule init
git submodule update
```

### Setup environmental variables

Add the following lines at the end of `~/.bash_profile`:
``` shell
export LANG=en_US.UTF-8
export JAVA_HOME=/C/Program\ Files/Java/jdk1.8.0_181                             # Optionally defines the path to Java home.
export PYTHON27_HOME=/C/Program\ Files/Python27                                  # Optionally defines the path to Python 27 home.
export PYTHON37_HOME=/C/Program\ Files/Python37                                  # Optionally defines the path to Python 37 home.
export MATLAB_HOME=/C/Program\ Files/MATLAB/R2018b                               # Optionally defines the path to MATLAB home.
export VISUAL_STUDIO_PATH="/C/Program Files (x86)/Microsoft Visual Studio 10.0"  # Optionally defines the path to Microsoft Visual Studio home.
export WEBOTS_DISABLE_SAVE_PERSPECTIVE_ON_CLOSE=1                                # If defined, Webots will not save perspective changes when closed.
export WEBOTS_DISABLE_WORLD_LOADING_DIALOG=1                                     # If defined, the loading world progress dialog will never be displayed.
export WEBOTS_ALLOW_MODIFY_INSTALLATION=1                                        # If defined, you are allowed to modify files in the Webots home using Webots.
alias edit="PATH=/mingw64/bin:/usr/bin:/c/WINDOWS/system32 /C/Users/$USER/AppData/Local/atom/bin/atom.cmd"
alias reset_atom="edit --clear-window-state"
alias develop="source ~/.webots.sh \"/C/msys64/home/$USER/develop/webots-develop/webots\""
alias master="source ~/.webots.sh \"/C/msys64/home/$USER/develop/webots-master/webots\""
alias installed="source ~/.webots.sh \"/C/Program Files/Webots\""
alias mingw="source ~/.mingw.sh"
master
```

Create two new bash scripts `~/.webots.sh`:
```shell
#/bin/bash

WINDOWS_DRIVE=${1:1:1}:\\${1:3}
export WEBOTS_HOME=${WINDOWS_DRIVE////\\}
export PATH="$1/msys64/mingw64/bin":/mingw64/bin:/usr/bin:$PYTHON37_HOME:$PYTHON37_HOME/Scripts:$JAVA_HOME/bin:/c/WINDOWS/system32:/c/WINDOWS:$MATLAB_HOME/bin
cd "$1/.."
```

And `~/.mingw.sh`:
```shell
#/bin/bash

export PATH=/mingw64/bin:/usr/bin:/c/WINDOWS/system32
cd ~
```

### Install the MSYS Dependencies

``` shell
./src/install_scripts/msys64_installer.sh
```

### Build Webots

You are know ready to compile Webots and all the required resources.
The first time you compile Webots some dependencies will be automatically downloaded and installed in the Webots development environment.

```
make release -jX  # X is the number of cores.
```

In addition to the default `release` target, the following targets are also available:
* **debug**: Compiles with debugging symbols.
* **profile**: Compiles with debugging and profiling symbols (required to run [GNU gprof](https://sourceware.org/binutils/docs/gprof) for example).
* **distrib**: Compiles Webots in `release` mode and then create the distribution package.
* **clean**: Clean the compilation outputs.
* **cleanse**: Deep clean (some additional files such as dependencies are removed too).

## Optional Installations

### Optional msys64 packages

Some extra msys64 packages may be useful:
- `swig` is needed to compile the Python and Java API wrappers.
- `mingw-w64-x86_64-libssh` and `mingw-w64-x86_64-libzip` are needed to compile the Robotis OP2 robot window.
- `mingw-w64-x86_64-boost` is needed to compile the ROS controller.
- `mingw-w64-x86_64-opencv` is needed to compile the OpenCV howto demo.
- `cmake` is needed to compile the Thymio II dashel library and associated controller.
- `mingw-w64-x86_64-clang` and `mingw-w64-x86_64-cppcheck` are needed to check the coding style.

These packages may be installed individually with the `pacman -S <package_name>` command line.
Alternatively, you can install all of them from the following script:

``` shell
./src/install_scripts/msys64_installer.sh --all
```


### Python

This is needed only if you want to run Python robot controllers such as the [SUMO](http://sumo.dlr.de/index.html) interface, or Python-based scripts such as the Webots web service or the [OSM](https://www.openstreetmap.org) importer. You must install the 64-bit version of Python 3.7 and/or Python 2.7 from https://www.python.org and install it for example in `C:\Program Files\Python37` and/or `C:\Program Files\Python27`.

Pip is installed in `C:\Python37\Scripts` (respectively in `C:\Python27\Scripts`) and should be used to install Python modules. Updating it is recommended from a MSYS2 console running in Administrator mode:

![msys2_admin](https://user-images.githubusercontent.com/1264964/46080459-4580e680-c19a-11e8-843d-79c30ca805e5.png)

```
python -m pip install --upgrade pip
```

### Webots web service

This is needed only to run Webots as a web service (simulation_server.py in the cloud).

Install Python 3.7 and the following modules:

``` shell
python -m pip install websocket-client
python -m pip install tornado
python -m pip install nvidia-ml-py
python -m pip install psutil
python -m pip install wmi
python -m pip install pypiwin32
python -m pip install requests
```

### Automobile tools

This is needed only if you want to use the automobile tools (including the OpenStreetMap importer)

Install Python 3.7 or 2.7  and follow the instructions here: https://www.cyberbotics.com/doc/automobile/openstreetmap-importer#windows

### Java

This is needed only if you want to compile and run Webots Java controllers.

Install the 64-bit version of the Java SE 8 Development Kit (JDK) from the [oracle web site](https://www.oracle.com/technetwork/java/javase/downloads/index.html) (assuming version 1.8.0_181). 

### Microsoft Visual C++

This is needed only if you want to compile robot controllers with Visual C++, including [naoqisim](https://github.com/omichel/naoqisim).

Install Microsoft Visual C++ 2010 Express from http://microsoft-visual-cpp-express.soft32.com (I could not find it from Microsoft web site) in order to generate Microsoft Visual C++ .lib files and compile Webots robot controllers with Microsoft Visual C++. The 2010 version is required if you want to compile the [naoqisim](https://github.com/omichel/naoqisim) controller as it has dependencies on this version.

### MATLAB

This is needed only if you want to program robots using MATLAB.

Install the latest version of MATLAB.

### InnoSetup

This is needed only if you want to create a Webots binary setup package for distribution on Windows.

Install InnoSetup unicode from http://www.jrsoftware.org/isdl.php

### Atom

This is needed only if you don't already have a good source code editor installed on your computer.
Also, it is very helpful to use Atom to hack Webots because the Webots development environment has a number of tools and goodies specific to Atom.

Get it from [here](https://atom.io/).

## Update MSYS64 packages

This operation should be performed regularly to be up-to-date with the latest version of the MSYS64 packages.

_Note: it may sometimes break Webots if an updated package is broken or incompatible with the previous one._

```
pacman -Syuu
cd $WEBOTS_HOME/../src/install_scripts/
./msys64_installer.sh
```

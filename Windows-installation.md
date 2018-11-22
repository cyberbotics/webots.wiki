## Prerequisites: MSYS2 Development Environment and Git

MSYS2 is used a development environment on Windows, you can install it as follow:

- Install MSYS2 from https://msys2.github.io (select the 64 bit version and follow the installation instructions). In the rest of these instructions we assume it is installed in `C:\msys64`.
- Install git with `pacman -S git`.

## Clone the Github Repository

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

## Setup environmental variables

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

## Install the MSYS Dependencies

``` shell
./src/install_scripts/msys64_installer.sh
```

## Install Optional Dependencies [optional]

If needed, follow these [instructions](/omichel/webots/wiki/Windows-optional-installations/) to install optional dependencies.

## Build Webots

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


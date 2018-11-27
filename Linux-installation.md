## Prerequisites Packages

The following Linux packages are needed and can easily be installed from the terminal:

``` shell
sudo apt-get update
sudo apt-get install git g++ cmake libusb-dev swig python2.7-dev libglu1-mesa-dev libglib2.0-dev libfreeimage-dev libfreetype6-dev libxml2-dev libzzip-0-13 libssl-dev libboost-dev libjpeg8-dev libavcodec-extra libpci-dev libgd-dev libtiff5-dev libssh-dev libzip-dev python-pip libreadline-dev libassimp-dev
```

On Ubuntu 16.04:

``` shell
sudo apt-get install libpng12-dev libav-tools python3.5-dev
```

On Ubuntu 18.04:

``` shell
sudo apt-get install libpng-dev ffmpeg python3.6-dev
```

## Clone the Github Repository

Create the development directory in your home directory and clone the repository:
``` shell
cd ~
git clone https://github.com/omichel/webots.git
cd webots
git submodule init
git submodule update
```

## Setup your bash profile

Check the content of `src/install_scripts/bashrc.linux` and append it at the end of your `~/.bashrc`: 

```shell
cat src/install_scripts/bashrc.linux >> ~/.bashrc
```

Restart the terminal.

## Install Optional Dependencies [ optional ]

If needed, follow these [instructions](/omichel/webots/wiki/Windows-optional-dependencies/) to install optional dependencies.

## Build Webots

You are now ready to compile Webots by typing `make -jX` where `X` represents the number of threads for a speedy multi-threaded compilation. For example, type `make -j12` on a CPU with four cores and hyper-threading. `make help` displays additional targets for debugging, profiling, cleaning, etc.


## Environment variables  [TODO: remove]

It is convenient to add the following environment variables into your `~/.bashrc` file:
```
export WEBOTS_HOME=$HOME/webots/webots              # Defines the path to Webots home.
export LD_LIBRARY_PATH=$WEBOTS_HOME/lib             # Add the Webots libraries to the library path (useful when launching Webots directly without using the launcher).
export WEBOTS_ALLOW_MODIFY_INSTALLATION=1           # If defined, you are allowed to modify files in the Webots home using Webots.
export WEBOTS_DISABLE_SAVE_PERSPECTIVE_ON_CLOSE=1   # If defined, Webots will not save perspective changes when closed.
export WEBOTS_DISABLE_WORLD_LOADING_DIALOG=1        # If defined, the lodaing world progress dialog will never be displayed.
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64  # Defines the path to Java home.
```
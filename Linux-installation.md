## Installation Procedure

### Prerequisites Packages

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

### Clone the Github Repository

Create the development directory in your home directory and clone the repository:
``` shell
cd ~
git clone https://github.com/omichel/webots.git
cd webots
git submodule init
git submodule update
```

### Install Optional Dependencies [ optional ]

If needed, follow these [instructions](/omichel/webots/wiki/Windows-optional-dependencies/) to install optional dependencies.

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

### Java

To build the JAVA APi you will need to install either `openjdk-8-jdk` or `sun-java8-jdk`.

### Python 3.6 on Ubuntu 16.0 

To install Python 3.6 on Ubuntu 16.04, you will need to add a new PPA:

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.6-dev
```

### Webots web service

This is needed only to run Webots as a web service (simulation_server.py in the cloud).

Install the following modules:

```
sudo pip install --upgrade pip
sudo pip install websocket-client tornado nvidia-ml-py psutil requests
```

### Automobile tools

This is needed only if you want to use the automobile tools (including the OpenStreetMap importer)

Follow the instructions here: https://www.cyberbotics.com/doc/automobile/openstreetmap-importer

### Environment variables

It is convenient to add the following environment variables into your `~/.bashrc` file:
```
export WEBOTS_HOME=$HOME/webots/webots              # Defines the path to Webots home.
export LD_LIBRARY_PATH=$WEBOTS_HOME/lib             # Add the Webots libraries to the library path (useful when launching Webots directly without using the launcher).
export WEBOTS_ALLOW_MODIFY_INSTALLATION=1           # If defined, you are allowed to modify files in the Webots home using Webots.
export WEBOTS_DISABLE_SAVE_PERSPECTIVE_ON_CLOSE=1   # If defined, Webots will not save perspective changes when closed.
export WEBOTS_DISABLE_WORLD_LOADING_DIALOG=1        # If defined, the lodaing world progress dialog will never be displayed.
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64  # Defines the path to Java home.
```
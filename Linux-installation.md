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

Create the development directory in your home directory and clone the repository.

*Note*: instead of cloning https://github.com/omichel/webots.git, we recommend to create your own [fork](https://github.com/omichel/webots/fork) and clone it, so that you can commit your changes directly on it.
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
source ~/.bashrc
```

Restart the terminal.

## Install Optional Dependencies [ optional ]

If needed, follow these [instructions](/omichel/webots/wiki/Linux-Optional-Dependencies) to install optional dependencies.

## Build Webots

Compile Webots and automatically download the required resources in the `depencencies` folder:

`make -jX`

*Note:* `X` represents the number of threads for a speedy multi-threaded compilation. For example, type `make -j12` on a CPU with four cores and hyper-threading.

`make help` displays additional targets for debugging, profiling, cleaning, etc.

Once compiled, type `./webots` to launch it.
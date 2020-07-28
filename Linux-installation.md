## Prerequisites Packages [master]

The following Linux packages are needed and can easily be installed from the terminal:

``` shell
sudo apt update
sudo apt install git g++ cmake execstack libusb-dev swig python2.7-dev libglu1-mesa-dev libglib2.0-dev libfreeimage-dev libfreetype6-dev libxml2-dev libzzip-0-13 libboost-dev libavcodec-extra libgd3 libssh-gcrypt-dev libzip-dev libreadline-dev pbzip2 libpci-dev libxcb-keysyms1 libxcb-image0 libxcb-icccm4 libxcb-randr0 libxcb-render-util0 libxcb-xinerama0
```

On Ubuntu 16.04:

``` shell
sudo apt install libssl-dev libav-tools python3.5-dev python-pip
```

On Ubuntu 18.04:

``` shell
sudo apt install libssl1.0-dev ffmpeg python3.6-dev python3.7-dev python-pip
```

On Ubuntu 20.04:

``` shell
sudo apt install libssl1.1-dev ffmpeg python3.8-dev python-pip-whl
```

Before R2020b:

```
sudo apt install libassimp-dev
```

## Clone the Github Repository

Install git:
```
sudo apt install git
```

Create the development directory in your home directory and clone the repository.

*Note*: instead of cloning https://github.com/cyberbotics/webots.git, we recommend to create your own [fork](https://github.com/cyberbotics/webots/fork) and clone it, so that you can commit your changes directly on it.
``` shell
git config --global credential.helper store
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
git config --global push.default simple
git clone --recurse-submodules -j8 https://github.com/cyberbotics/webots.git
cd webots
```

## Install Prerequisites Packages [develop]

The Webots dependencies can be installed with the following script:

```
./src/install_scripts/linux_optional_compilation_dependencies.sh
```

## Setup your bash profile

Check the content of `src/install_scripts/bashrc.linux` and append it at the end of your `~/.bashrc`:

```shell
cat src/install_scripts/bashrc.linux >> ~/.bashrc
source ~/.bashrc
```

## Install Optional Dependencies [ optional ]

If needed, follow these [instructions](/cyberbotics/webots/wiki/Linux-Optional-Dependencies) to install optional dependencies.

## Build Webots

Compile Webots and automatically download the required resources in the `depencencies` folder:

`make -jX`

*Note:* `X` represents the number of threads for a speedy multi-threaded compilation. For example, type `make -j12` on a CPU with four cores and hyper-threading.

`make help` displays additional targets for debugging, profiling, cleaning, etc.

Once compiled, type `./webots` to launch it.

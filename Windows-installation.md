## MSYS2 Development Environment and Git

MSYS2 is the primary development environment for Webots on Windows:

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

## Setup environmental variables and aliases

Check the content of `src/install_scripts/bash_profile.windows` and append it at the end of your `~/.bash_profile`:

``` shell
cat src/install_scripts/bash_profile.windows >> ~/.bash_profile
```

## Install the MSYS Dependencies

``` shell
./src/install_scripts/msys64_installer.sh
```

## Install Optional Dependencies [optional]

If needed, follow these [instructions](/omichel/webots/wiki/Windows-optional-dependencies/) to install optional dependencies.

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


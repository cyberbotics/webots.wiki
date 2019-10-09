Some basic source tests are performed per commit on each open pull-request using [travis](https://travis-ci.com/) and [appveyor](https://www.appveyor.com/). Only the modified source files (with respect to the target branch) are tested.
In addition, if you need to launch more extensive tests you can launch the following tests:

***

## Travis (Linux and macOS)

To start manually the tests, go to [travis](https://travis-ci.com/), login and click on "More options / Trigger Build" menu item. 

Each test includes the previous ones, except if the keyword ends with `_only`.

### Source Tests (Ubuntu 16.04 with Python 3.7)

This test is always triggered, it contains all the tests in the following folders (applied only to the modified files):
  - https://github.com/cyberbotics/webots/tree/develop/docs/tests
  - https://github.com/cyberbotics/webots/tree/develop/tests


### Source Tests Complete (Ubuntu 16.04 / 18.04 with Python 2.7 / 3.7, macOS)

This test can be triggered by setting the commit message to `travis_sources` (or manually in travis with this key), it contains all the tests in the following folders (applied on all the files of the repository):
  - https://github.com/cyberbotics/webots/tree/develop/docs/tests
  - https://github.com/cyberbotics/webots/tree/develop/tests

### Unit Tests (Ubuntu 16.04 with Python 3.7)

This test can be triggered by setting the commit message to `travis_unit` or `travis_unit_only` (or manually in travis with this key), it tests:
  - The complete compilation (`make debug` mode).
  - The test suite (except the `speaker` test).
  - The ros compilation and complete test.

### Distribution Test (Ubuntu 16.04 / 18.04 with Python 2.7 / 3.7, macOS)

This test can be triggered by setting the commit message to `travis_distrib` or `travis_distrib_only` (or manually in travis with this key), it tests:
  - The creation of the package (complete compilation in `make distrib` mode).

### Create a Draft Release (LUbuntu 16.04 / 18.04 with Python 2.7 / 3.7, macOS)

It is possible to create a draft release from any branch by tagging the desired commit (see the [release procedure](/cyberbotics/webots/wiki/Release-Procedure#create-the-package) for more information).

### Run a Travis-like environment

With the following command you can run an environment very similar to Travis:
```
sudo docker run -it ubuntu:16.04 /bin/bash
apt update && apt install -y openjdk-8-jdk git g++ cmake libusb-dev swig python2.7-dev libglu1-mesa-dev libglib2.0-dev libfreeimage-dev libfreetype6-dev libxml2-dev libzzip-0-13 libssl-dev libboost-dev libjpeg8-dev libavcodec-extra libpci-dev libgd-dev libtiff5-dev libssh-dev libzip-dev python-pip libreadline-dev libassimp-dev libpng12-dev libav-tools python3.5-dev npm
apt update && apt install -y xvfb lsb-release wget unzip zip libnss3 libnspr4 libxcomposite1 libxcursor1 libxi6 libxrender1 libxss1 libasound2 libdbus-1-3 xserver-xorg-video-dummy xpra xorg-dev libgl1-mesa-dev mesa-utils libgl1-mesa-glx xvfb libxkbcommon-x11-dev
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export AUDIODEV=null
export DEBIAN_FRONTEND=noninteractive
export DISPLAY=:99
export LIBGL_ALWAYS_SOFTWARE=true
export WEBOTS_HOME=/home/webots
Xvfb :99 -screen 0 1024x768x16 &
cd /home
git clone https://github.com/cyberbotics/webots.git
cd webots
git submodule init
git submodule update
make debug
```

For Ubuntu 18.04 change the first two lines into:
```
sudo docker run -it ubuntu:18.04 /bin/bash
apt update && apt install -y openjdk-8-jdk git g++ cmake libusb-dev swig python2.7-dev libglu1-mesa-dev libglib2.0-dev libfreeimage-dev libfreetype6-dev libxml2-dev libzzip-0-13 libssh-gcrypt-dev libssl1.0-dev libboost-dev libjpeg8-dev libavcodec-extra libpci-dev libgd-dev libtiff5-dev libzip-dev python-pip libreadline-dev libassimp-dev libpng-dev ffmpeg python3.6-dev python3.7-dev npm libxslt1-dev libssh-4 pbzip2
```
***

## AppVeyor (Windows)

The AppVeyor GUI settings has a number of projects configured for Webots. Each project can be launched automatically (scheduled builds or push events) or manually from the AppVeyor GUI.

## webots-test-sources

Launched on every push event, uses the `.appveyor.yml` configuration file and simply tests the source files modified in the corresponding pull request.

## webots-test-sources-develop

Launched every night to perform a full source test on the develop branch. It uses the ` .appveyor-test-sources-scheduled.yml` configuration file.

## webots-test-sources-revision

Launched every night to perform a full source test on the revision branch. It uses the ` .appveyor-test-sources-scheduled.yml` configuration file.

## webots-tag

Launched only on a tag push event. It creates a release and uploads it to GitHub Releases. It uses the `.appveyor-build-tag.yml` configuration file.

## webots-nightly-revision

Launched every night. It creates a release from the current `revision` branch and uploads it to GitHub Releases. It uses the `.appveyor-build.yml` configuration file.

## webots-nightly-develop

Launched every night. It creates a release from the current `develop` branch and uploads it to GitHub Releases. It uses the `.appveyor-build.yml` configuration file.

## webots-test-suite-revision [not yet implemented]

Launched every night to perform the test suite on the revision nightly build.

## webots-test-suite-develop [not yet implemented]

Launched every night to perform the test suite on the develop nightly build.
It is possible to compile and run Webots in a Docker image. This setting is really close to the one of the Travis tests.

## Install Docker

Follow the installation instructions here: https://docs.docker.com/install/

## Use Docker Image for Webots R2020b Development

You can start an Ubuntu 20.04 image with all the Webots dependencies installed and Webots cloned and compiled on the `R2020b` tag (the image will be downloaded the first time):
```
sudo docker run -it cyberbotics/webots:R2020b-rev1-ubuntu20.04 bash
```

***

## Create your own Image

### Start an Ubuntu 16.04/18.04 Docker Image in Bash Mode.

A Ubuntu 16.04 image can be started with the following command (the image will be downloaded the first time):
```
sudo docker run -it ubuntu:16.04 bash
```

For Ubuntu 18.04 use instead:
```
sudo docker run -it ubuntu:18.04 /bin/bash
```

### Get and Compile Webots

From the docker run the following command to install the Webots dependencies:
```
apt update && apt install -y openjdk-8-jdk git g++ cmake libusb-dev swig python2.7-dev libglu1-mesa-dev libglib2.0-dev libfreeimage-dev libfreetype6-dev libxml2-dev libzzip-0-13 libssl-dev libboost-dev libjpeg8-dev libavcodec-extra libpci-dev libgd-dev libtiff5-dev libssh-dev libzip-dev python-pip libreadline-dev libassimp-dev libpng12-dev libav-tools python3.5-dev npm libxcb-keysyms1 libxcb-image0 libxcb-icccm4 libxcb-randr0 libxcb-render-util0 libxcb-xinerama0
apt update && apt install -y xvfb lsb-release wget unzip zip libnss3 libnspr4 libxcomposite1 libxcursor1 libxi6 libxrender1 libxss1 libasound2 libdbus-1-3 xserver-xorg-video-dummy xpra xorg-dev libgl1-mesa-dev mesa-utils libgl1-mesa-glx xvfb libxkbcommon-x11-dev
```

For Ubuntu 18.04 change the first line into:
```
apt update && apt install -y openjdk-8-jdk git g++ cmake libusb-dev swig python2.7-dev libglu1-mesa-dev libglib2.0-dev libfreeimage-dev libfreetype6-dev libxml2-dev libzzip-0-13 libssh-gcrypt-dev libssl1.0-dev libboost-dev libjpeg8-dev libavcodec-extra libpci-dev libgd-dev libtiff5-dev libzip-dev python-pip libreadline-dev libassimp-dev libpng-dev ffmpeg python3.6-dev python3.7-dev npm libxslt1-dev libssh-4 pbzip2
```

Then you can clone the repo and compile Webots:
```
cd ~
git clone https://github.com/cyberbotics/webots.git
cd webots
export WEBOTS_HOME=$PWD
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
git submodule init
git submodule update
make -jX
```

### Publish the Image

You have to commit the current docker container:
```
sudo docker commit CONTAINER cyberbotics/webots:R2019b-rev1
# replace 'CONTAINER' by the ID of the container, you can get it with: 'sudo docker container ls'
```

Then login to the cyberbotics account and publish it:
```
sudo docker login
sudo docker push cyberbotics/webots:R2019b-rev1
```

***

## Run Webots

In order to run Webots you will need to start a virtual screen and set a few environmental variables:
```
export AUDIODEV=null
export DEBIAN_FRONTEND=noninteractive
export DISPLAY=:99
export LIBGL_ALWAYS_SOFTWARE=true
Xvfb :99 -screen 0 1024x768x16 &
cd ~/webots
```

You can now start Webots (gui will not be visible), do not forget to start it with the `--stdout --stderr --batch --no-sandbox` options.

## Run Streaming Server in Docker Container

You can easily reuse the cyberbotics/webots image to run a simulation server in Docker.
Here is an example of Dockerfile :

```FROM cyberbotics/webots:R2019b-rev1
RUN apt install nano psmisc
RUN pip install websocket-client tornado nvidia-ml-py psutil requests
ENV AUDIODEV=null
ENV DEBIAN_FRONTEND=noninteractive
ENV DISPLAY=:99
ENV LIBGL_ALWAYS_SOFTWARE=true
ENV WEBOTS_HOME=/root/webots
ENV QTWEBENGINE_DISABLE_SANDBOX=1
ADD server/config /root/webots/resources/web/server/config
ADD server/key /root/webots/resources/web/server/key
ADD server.sh /root/server.sh
RUN chmod 654 /root/server.sh
CMD ["/root/server.sh", ""]
```

With the `server.sh` script:
```
#!/bin/sh
Xvfb :99 -screen 0 1024x768x16 &
cd $WEBOTS_HOME/resources/web/server
./server.sh start
while true; do sleep 1000; done
```

Note that you need to copy the `config` and `key` files specific to your application.
In this example these files are used:
- `key/localhost`
- `config/simulation/local.json`
- `config/session/local.json` 

Then, when running it, you have to open the ports, for example executing:
```
sudo docker run -d -p 1999:1999 -p 2000:2000 -p 2001:2001 -it <streaming-server-image>
```

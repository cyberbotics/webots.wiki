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

A Ubuntu image can be started with the following command (the image will be downloaded the first time):
* Ubuntu 16.04
    ```
    sudo docker run -it ubuntu:16.04 /bin/bash
    ```
* Ubuntu 18.04
    ```
    sudo docker run -it ubuntu:18.04 /bin/bash
    ```

But if you want to run Webots with GUI and GPU acceleration, then you should consider starting one of [nvidia/cudagl](https://hub.docker.com/r/nvidia/cudagl) Ubuntu images. For example:
* Ubuntu 16.04
    ```
    sudo docker run -it nvidia/cudagl:10.0-devel-ubuntu16.04 /bin/bash
    ```
* Ubuntu 18.04
    ```
    sudo docker run -it nvidia/cudagl:10.0-devel-ubuntu18.04 /bin/bash
    ```

* Ubuntu 20.04
    ```
    sudo docker run -it nvidia/cudagl:10.0-devel-ubuntu20.04 /bin/bash
    ```

### Get and Compile Webots

First, from the docker run clone the repo of Webots:
```
apt update && apt install -y git
cd ~
git clone https://github.com/cyberbotics/webots.git
cd webots
export WEBOTS_HOME=$PWD
git submodule init
git submodule update
```

Install the Webots dependencies running the scripts contained in the Webots repo:
```
scripts/install/linux_optional_compilation_dependencies.sh
apt update && apt install -y unzip zip xvfb xserver-xorg-video-dummy xpra xorg-dev libgl1-mesa-dev mesa-utils libgl1-mesa-glx  
```

If you didn't use the `nvidia/cudagl` Docker image, you should also install these additional packages:
```
apt update && apt install -y xserver-xorg-video-dummy xpra xorg-dev libgl1-mesa-dev mesa-utils libgl1-mesa-glx  
```

Setup the Java home path depending on the Ubuntu distribution:
* Ubuntu 16.04
    ```
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    ```
* Ubuntu 18.04
    ```
    export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
    ```
* Ubuntu 20.04
    ```
    export JAVA_HOME=/usr/lib/jvm/java-14-openjdk-amd64
    ```

Then, compile Webots:
```
make -jX
```

***

## Run Webots Headless

In order to run Webots you will need to start a virtual screen and set a few environmental variables:
```
export AUDIODEV=null
export DEBIAN_FRONTEND=noninteractive
export DISPLAY=:99
export LIBGL_ALWAYS_SOFTWARE=true
Xvfb :99 -screen 0 1024x768x16 &
cd ~/webots
```

You can now start Webots (GUI will not be visible), do not forget to start it with the `--stdout --stderr --batch --no-sandbox` options.

Additional instructions to run Webots with the GUI could be found [here](https://cyberbotics.com/doc/guide/installation-procedure#installing-the-docker-image).

## Run Streaming Server in Docker Container

You can easily reuse the cyberbotics/webots image to run a simulation server in Docker.
Here is an example of Dockerfile :

```
FROM cyberbotics/webots:R2020b-rev1-ubuntu18.04

RUN apt update
RUN apt install -y nano psmisc python3-pip
RUN pip3 install websocket-client tornado nvidia-ml-py psutil requests distro
RUN pip3 install -U pynvml --user
ENV AUDIODEV=null
ENV DEBIAN_FRONTEND=noninteractive
ENV DISPLAY=:99
ENV LIBGL_ALWAYS_SOFTWARE=true
ENV WEBOTS_HOME=/usr/local/webots
ENV QTWEBENGINE_DISABLE_SANDBOX=1
COPY server/config /usr/local/webots/resources/web/server/config
COPY server/key /usr/local/webots/resources/web/server/key
COPY server.sh /usr/local/server.sh
RUN chmod 654 /usr/local/server.sh
CMD ["/usr/local/server.sh", ""]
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
- `config/simulation/local.json`, for example:
    ```
    {
      "keyDir": "$WEBOTS_HOME/resources/web/server/key"
    }
    ```
- `config/session/local.json`, for example:
    ```
    {
      "port": 1999,
      "server": "localhost",
      "simulationServers": [
        "localhost:2000"
      ]
    }
    ``` 

You can build your Docker image using the following instruction:
```
cd <Dockerfile-path>
docker build -t <streaming-server-image> .
```

Then, when running it, you have to open the ports, for example executing:
```
sudo docker run -p 1999-2100:1999-2100 -it <streaming-server-image>
```

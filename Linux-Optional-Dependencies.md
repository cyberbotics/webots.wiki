## Install Optional Packages

The Webots optional dependencies can be installed with the following script:
```
sudo scripts/install/linux_optional_compilation_dependencies.sh

```
Restart the terminal.


## Webots web service

This is needed only to run Webots as a web service.

Install the following for Python 3:
```
sudo apt install python3-pip
sudo -H pip3 install --upgrade pip
sudo -H pip3 install websocket-client tornado nvidia-ml-py3 psutil requests distro
```

Install *subversion* (used by `simulation_server.py` to checkout GitHub repositories):
```
sudo apt install subversion
```

[optional] Install *docker* (possibly used by `simulation_server.py` to launch Webots):
```
sudo apt install docker
```

## Automobile tools

This is needed only if you want to use the automobile tools (including the OpenStreetMap importer)

Follow the instructions here: https://www.cyberbotics.com/doc/automobile/openstreetmap-importer
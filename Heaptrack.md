## Using Heaptrack on Linux

[Heaptrack](https://github.com/KDE/heaptrack) can be used to detect memory management and threading bugs, and profile Webots programs in detail. Its nice GUI allows to easily track memory leaks and memory usage of specific parts of the code.

<img src="https://user-images.githubusercontent.com/61198661/235180631-1d87e5dd-0b51-4d64-b1a2-0227fd74227a.png" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="676" height="450" />

### Installation

Install Heaptrack using default package manager:
```
sudo apt-get install heaptrack heaptrack-gui
```

### Usage

Note that Webots should be compiled in debug mode before running Heaptrack.

Basic usage example from the main `webots` folder:
```
heaptrack bin/webots-bin [optional args]
```

Once you have completed the actions you wish to register, you can close Webots.

If heaptrack_gui is installed, the interface is started automatically showing critical memory usage parts of the application.
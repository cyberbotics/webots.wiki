This page explains how to set-up a cluster of Linux machines equipped with NVIDIA graphics cards that runs Webots instance as a web service.

# Installation

## Configure the computer to reboot after power outage

Press DEL to enter the BIOS settings when the computer starts.
In the BIOS settings, select:
`POWER / APM Configuration / Restore on AC Power Loss: [Power On]`

## Install Ubuntu 18.04 Desktop

- Select "Minimal installation (Web browser and basic utilities)".
- Check "Install third-party software for graphics, etc."
- Select "Log in automatically" when creating the default user account.

## Install NVIDIA drivers

- From the "Software Updater" application, go to the "Additional Drivers" tab, select the latest NVIDIA driver, select "Apply Changes" and then "Restart" as suggested.
- Check that the NVIDIA driver was successfully installed: `sudo apt install mesa-utils` and then `glxinfo | less` should confirm the X server is running the latest NVIDIA driver.

## Configure the X server to work headless

`sudo nvidia-xconfig -a --allow-empty-initial-configuration --virtual=1920x1080`

## Enable SSH

- `sudo apt install openssh-server`.
- From the graphical user interface, open the System Settings, Sharing, Remote Login (should be "on").

## Enable Remote Desktop

- `sudo apt install vino`.
- From the graphical user interface, open the System Settings, Sharing, enable Screen Sharing
Select "Require a Password" and set a password.

To be be able to connect from Windows [RealVNC](https://www.realvnc.com/en/connect/download/viewer/windows/), disable encryption with `sudo gsettings set org.gnome.Vino require-encryption false` and restart the PC.

More information here: https://www.howtogeek.com/429190/how-to-set-up-remote-desktop-on-ubuntu/

## Install Webots from the Ubuntu Software Center or from the snap command

- `sudo snap install webots`

## Install apache2

- `sudo apt install apache2`


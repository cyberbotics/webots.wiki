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

## Configure the X server to work headless

`sudo nvidia-xconfig -a --allow-empty-initial-configuration --virtual=1920x1200`

## Enable SSH

From the graphical user interface, open the System Settings, Sharing, Remote Login

# Enable Remote Desktop

From the graphical user interface, open the System Settings, Sharing, Screen Sharing
Select "Require a Password" and set a password.

To be be able to connect from Windows [RealVNC](https://www.realvnc.com/en/connect/download/viewer/windows/), disable encryption with `sudo gsettings set org.gnome.Vino require-encryption false`

More information here: https://www.howtogeek.com/429190/how-to-set-up-remote-desktop-on-ubuntu/

## Install Webots from the Ubuntu Software Center (snap)


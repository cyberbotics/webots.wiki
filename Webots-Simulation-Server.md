This page explains how to set-up a cluster of Linux machines equipped with NVIDIA graphics cards that runs Webots instance as a web service.

# Installation

## Install Ubuntu 18.04

## Configure the BIOS of the computer to reboot in case of power outage

## Configure the X server to work headless

`sudo nvidia-xconfig -a --allow-empty-initial-configuration --virtual=1920x1200`

## Enable SSH and Remote Desktop

See https://www.howtogeek.com/429190/how-to-set-up-remote-desktop-on-ubuntu/

## Install Webots from the Ubuntu Software Center (snap)


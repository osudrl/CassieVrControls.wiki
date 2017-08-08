# Vive/SteamVR Setup Guide

This is a guide for setting up the HTC Vive's hardware and software to integrate with SteamVR.  This is only the beginning of

## Hardware Setup

### Base Stations

According to SteamVR software and the [pre-installation guide](https://support.steampowered.com/kb_article.php?ref=2001-UXCM-4439), the base stations need to be mounted with the following guidelines:

* Not more than 16 feet apart
* Above 6.5 feet off the ground
* Need to face each other somewhat
* Pointed 30-45 degrees towards the floor

Note that each base station needs power and that the power cords are not very long.

### Link Box Connection

Power the link box and plug the USB and the HDMI into the computer.

## Software Setup

### Software Setup: Windows

1. Update/Install proper game-ready Nvidia drivers from Nvidia's website.

![https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RaUV2NkRvSlg2b28](NVidia driver selection)

### Software Setup: Linux

Install proper Nvidia development graphics driver and other required packages

```shell
sudo apt purge nvidia*
sudo add-repository ppa:graphics-drivers
sudo apt update

# The "<num>" represents the number of the most recent Nvidia driver. 
# At the time of this being written, nvidia-384-dev packages was installed.
sudo apt install nvidia-<num>-dev

sudo apt install steam libudev-dev libvulkan-dev libsdl2-dev libglfw3-dev

# Navigate to the development folder
git clone https://github.com/ValveSoftware/openvr.git

# (Optional) Clone the OpenVR Tracking Example Repository to
#   test out the installation (or to use the tracking capabilities)
git clone https://github.com/flipturnapps/OpenVR-Tracking-Example.git

```

### Install SteamVR (both Windows and Linux)

SteamVR is only availible as a tool downloadable in the Steam desktop client.

Steam Login Prompt: <br></br>
<img src="http://i.imgur.com/wexptoG.png" width="400"> 


Go to Library and switch listing from games to VR:
<img src="http://i.imgur.com/RwhGdJj.png" width="400"> 


SteamVR should be an option under Tools:
<img src="http://i.imgur.com/3PMLnKL.png" width="400">


SteamVR running after pressing Play.  Base stations and controllers are disconnected:
<img src="http://i.imgur.com/w7hQe0Q.png" width="400">


This is what SteamVR should look like when functioning properly with everything connected:
<img src="http://i.imgur.com/J9sEumj.png" width="400">


## (Optional) Test the installation and development environment

Clone (if necessesary) and follow the instructions on the [project's](https://github.com/flipturnapps/OpenVR-Tracking-Example) [README](https://github.com/flipturnapps/OpenVR-Tracking-Example/blob/master/README.md) file.

## Troubleshooting

If there are any problems or OpenVR error messages, particularly with development and installation on Linux, see the [troubleshooting guide](https://github.com/flipturnapps/CassieVrControls/wiki/Troubleshooting).


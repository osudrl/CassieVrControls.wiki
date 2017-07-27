# Vive Setup Guide

## Vive Setup for Linux

1. Install proper Nvidia development graphics driver and other required packages

```shell
sudo apt purge nvidia*
sudo add-repository ppa:graphics-drivers
sudo apt update

# The "<num>" represents the number of the most recent Nvidia driver. 
# At the time of this being written, nvidia-384-dev packages was installed.
sudo apt install nvidia-<num>-dev

sudo apt install steam libudev-dev libvulkan-dev libsdl2-dev libglfw3-dev

```

2. Update/Login to Steam and install SteamVR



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


3. (Optional) Test the installation of SteamVR and OpenVR with the [OpenVR Tracking Example project](https://github.com/flipturnapps/OpenVR-Tracking-Example).

* Clone Valve's [OpenVR](https://github.com/ValveSoftware/openvr) repository.
* Follow the instructions on the [project's](https://github.com/flipturnapps/OpenVR-Tracking-Example) [README](https://github.com/flipturnapps/OpenVR-Tracking-Example/blob/master/README.md) file.

4. If there are any problems or OpenVR error messages, see the [troubleshooting guide](https://github.com/flipturnapps/CassieVrControls/wiki/Troubleshooting).


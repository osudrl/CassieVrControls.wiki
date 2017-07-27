# Vive Setup Guide

# Vive Setup for Windows

TODO write Windows setup instructions

# Vive Setup for Linux

1. Install proper Nvidia development graphics driver and other required packages

```shell
sudo apt purge nvidia*
sudo add-repository ppa:graphics-drivers
sudo apt update

# The "<num>" represents the number of the most recent Nvidia driver. 
# At the time of this being written, nvidia-384-dev packages was installed.
sudo apt install nvidia-\<num\>-dev

sudo apt install steam libudev-dev libvulkan-dev libsdl2-dev libglfw3-dev

```

2. Update/Login to Steam and install SteamVR




This is a guide for setting up the HTC Vive's hardware and software to integrate with SteamVR.  By the end of the guide, you should have a working development environment on either Windows or Linux as testable by the 
[testing step](https://github.com/flipturnapps/CassieVrControls/wiki/Vive-Setup-Guide#optional-test-the-installation-and-development-environment).

>For complete Quick Start guide on actual Vive development, see 
[OpenVR Quick Start](https://github.com/flipturnapps/CassieVrControls/wiki/OpenVR-Quick-Start)
 **after completing this hardware/software setup guide**.

## Hardware Setup

### Base Stations (aka Lighthouses)

According to SteamVR software and the [pre-installation guide](https://support.steampowered.com/kb_article.php?ref=2001-UXCM-4439), the base stations need to be mounted with the following guidelines:

* Not more than 16 feet apart
* Above 6.5 feet off the ground
* Need to face each other somewhat
* Pointed 30-45 degrees towards the floor

This base station is mounted to a block of wood and only stands about 5 ft. above the floor.  It has been working for testing purposes, but starts having issues when someone stands in between the two lighthouses and blocks "optical sync" communication between the two.

<img src="https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RTVFBcS1KVFV6RFE" width="400"> 


<img src="https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RWUhiT1BFR1E0Mzg" width="400"> 

<br></br>

>Note: each base station needs power and that the power cords are not very long.

### Link Box Connection

Power the link box and plug the USB and the HDMI into the computer.

<img src="https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RdTc2VUFMcWV3Vzg" width="400"> 

## Software Setup

### Software Setup: Windows

1. Update/Install proper game-ready Nvidia drivers from [Nvidia's download page](http://www.nvidia.com/Download/index.aspx).

![NVidia driver selection](https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RaUV2NkRvSlg2b28)

On Windows, this is the best way to get up-to-date drivers for Nvidia graphics cards.  Select the correct card and version of windows from the dropdown menus and install the graphics driver.

>If your machine has two graphics cards, such as an Intel integrated graphics card for normal operations and a Nvidia high-performace card for rendering games/VR, the "Preferred graphics processor" may need to be changed in a Start Menu application called "Nvidia control panel" as explained in the first 
[section](https://github.com/flipturnapps/CassieVrControls/wiki/Troubleshooting#problems-like-compositor-not-starting-properly) 
of the 
[VR Troubleshooting guide](https://github.com/flipturnapps/CassieVrControls/wiki/Troubleshooting).

Next, [Steam](http://store.steampowered.com/about/) needs to be installed.

![Steam download](https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RTkhXZlFpVkRKU00)

[Goto](https://github.com/flipturnapps/CassieVrControls/wiki/Vive-Setup-Guide#install-steamvr-both-windows-and-linux) 
the SteamVR installation step.

### Software Setup: Linux (on Ubuntu)

Install proper Nvidia development graphics driver and other required packages

```shell
sudo apt purge nvidia*
sudo add-repository ppa:graphics-drivers
sudo apt update

# The "<num>" represents the number of the most recent Nvidia driver. 
# At the time of this being written, the nvidia-384-dev package was installed.
sudo apt install nvidia-<num>-dev

# Install the other required packgages in aptitude
sudo apt install steam libudev-dev libvulkan-dev libsdl2-dev libglfw3-dev

# Navigate to the development folder
git clone https://github.com/ValveSoftware/openvr.git

# (Optional) Clone the OpenVR Tracking Example Repository to
#   test out the installation (or to use the tracking capabilities)
git clone https://github.com/flipturnapps/OpenVR-Tracking-Example.git

```

### Install SteamVR (both Windows and Linux)

>SteamVR is only availible as a tool downloadable in the Steam desktop client.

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

Clone the [tracking example repo](https://github.com/flipturnapps/OpenVR-Tracking-Example) and follow the instructions on the [project's README](https://github.com/flipturnapps/OpenVR-Tracking-Example/blob/master/README.md) file.

![OpenVR track example](https://drive.google.com/uc?export=download&id=0B9PdoAmuZj5RZUJRX24wQmRhUGs)

## Troubleshooting

If there are any problems or OpenVR error messages, particularly with development and installation on Linux, see the [troubleshooting guide](https://github.com/flipturnapps/CassieVrControls/wiki/Troubleshooting).

## Next Steps

For the next step in actual Vive development, see 
[OpenVR Quick Start](https://github.com/flipturnapps/CassieVrControls/wiki/OpenVR-Quick-Start)
 after completing this hardware/software setup guide.

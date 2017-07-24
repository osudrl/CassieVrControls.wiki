# Introduction

One way to harness the power of Vive tracking is to use [Valve's OpenVR API](https://github.com/ValveSoftware/openvr) which is a C/C++ library that allows the developer to interface with SteamVR (which is how the HTC Vive interacts with the operating system).  However, there isn't just one way to interface with OpenVR.  This page goes through the progress made in working with OpenVR.

# Resources and Research

## Interfacing with the Valve's [OpenVR](https://github.com/ValveSoftware/openvr) API directly in C++

[This example](https://github.com/Omnifinity/OpenVR-Tracking-Example) sets up the basic framework for working with OpenVR by tracking the HMD and the controllers in 3D space and printing the coordinates to the terminal.  As of now, the original project only compiles in Windows, but **[this fork](https://github.com/flipturnapps/OpenVR-Tracking-Example)** of the repository compiles and runs cross-platform on both Windows and Linux.  Follow the instructions in its [readme file](https://github.com/flipturnapps/OpenVR-Tracking-Example/blob/master/README.md) for instructions in building the example from source and for troubleshooting.

<img src="http://i.imgur.com/AUSndW8.png" width="400">
<img src="http://i.imgur.com/QcLUkPC.png" width="400">


Because of bugs with SteamVR on Linux, room setup cannot be run properly and therefore the coordinates that get outputted from the tracking example are very strange.
Hopefully SteamVR's room setup will be patched soon and this will no longer be an issue.


### Supplemental troubleshooting resources
* [Guide](https://www.gamingonlinux.com/articles/first-steps-with-openvr-and-the-vive-on-linux.7229) to openvr on linux.
* [Another GitHub issue](https://github.com/ValveSoftware/openvr/issues/232) where the person who opened the issue followed the same guide I was following and had the same issue.
* [This huge thread](https://github.com/ValveSoftware/openvr/issues/213) discusses the development and testing of SteamVR on linux.
* Steam's [SteamVR-for-Linux](https://github.com/ValveSoftware/SteamVR-for-Linux) readme.
* MuJoCo's VR simulation is introduced in [this thread](http://www.mujoco.org/forum/index.php?threads/mjvive-cpp-with-mujoco-1-50-and-openvr-1-0-7.3451/#post-3935) with [source code here](http://www.mujoco.org/book/source/mjvive.cpp) to provide an example of a successful implementation of the OpenVR library.
* [These](https://github.com/Omnifinity/OpenVR-Tracking-Example) two [example](https://github.com/JamesBear/directx11_hellovr) repositories can be helpful in learning the API.


## Using a [python OpenVR library](https://github.com/cmbruns/pyopenvr)

The following pyopenvr issue threads were helpful in getting both pyopenvr and Valve's openvr working on Linux:
* [Link:](https://github.com/cmbruns/pyopenvr/issues/26) missing linux 64bit library.
* [Link:](https://github.com/cmbruns/pyopenvr/issues/30) troubleshooting an OpenVr error message ```VRClientDLLNotFound```
* [Link:](https://github.com/cmbruns/pyopenvr/issues/5) getting both openvr and the python wrapper working on Linux.



## OpenVR wrappers

It is unclear why developers have been choosing to go through some of the following OpenVR wrappers, but maybe getting them to work with SteamVR is easier than working with OpenVR directly.  These options haven't really been explored yet, but if nothing else is working, it may be worth trying these resources.

#### VRUI

[An external tool called vrui](http://www.vronlinux.com/articles/quake-iii-arena-maps-in-vr-under-linux-with-vive-vrui.38) may be an alternative way to interface with OpenVR and this may be set up with [this guide](http://doc-ok.org/?p=1508).

#### OSVR

[This article](http://www.vronlinux.com/articles/collabora-is-analyzing-vives-lighthouse-signals.26) references the [OSVR project](https://github.com/OSVR/SteamVR-OSVR) which might be an alternative to using the OpenVR SDK.


# Problems and Troubleshooting

## SteamVR's preferred graphics card
One of the most difficult problems with attempting to run VR on Linux is SteamVR using the integrated graphics over the high-performance card.  There is a [tutorial](http://ubuntuhandbook.org/index.php/2016/04/switch-intel-nvidia-graphics-ubuntu-16-04/) to get Ubuntu systems to switch to a Nvidia GPU with the proper drivers.

However, even after setting the default to the preferred graphics card, SteamVR failed to initialize and had crashed on every boot attempt.


<img src="http://i.imgur.com/nfNqr2Q.png" width="400">


My eventual fix for this issue was to upgrade the system's GPU.  After putting a decent NVIDIA GPU in the tower, SteamVR would boot with no issue.


## OpenVR error messages

For SteamVR-specific error messages,
```
Unable to init VR runtime: Reason (###)
```
a few of these problems have been solved and documented on my [OpenVR-Tracking-Example fork](https://github.com/flipturnapps/OpenVR-Tracking-Example) on its [readme file](https://github.com/flipturnapps/OpenVR-Tracking-Example/blob/master/README.md).


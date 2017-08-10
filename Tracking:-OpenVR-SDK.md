# Introduction

One way to use Vive tracking is [Valve's OpenVR API](https://github.com/ValveSoftware/openvr): a C/C++/C# library that allows the developer to interface with SteamVR.  However, there isn't just one way to interface with OpenVR.  This page goes through the progress made in working with OpenVR.

## Quick Links

* [OpenVR Quick Start](https://github.com/osudrl/CassieVrControls/wiki/OpenVR-Quick-Start)
* [My Tracking Example Repo](https://github.com/osudrl/OpenVR-Tracking-Example)
* [openvr SDK](https://github.com/ValveSoftware/openvr)
* [openvr.h](https://github.com/ValveSoftware/openvr/blob/master/headers/openvr.h)
* [Valve's openvr wiki](https://github.com/ValveSoftware/openvr/wiki)

## Interfacing with the Valve's [OpenVR](https://github.com/ValveSoftware/openvr) API directly in C++

[This example](https://github.com/osudrl/OpenVR-Tracking-Example) sets up the basic framework for working with OpenVR and runs cross-platform on both Windows and Linux.  Follow the instructions in its [readme file](https://github.com/osudrl/OpenVR-Tracking-Example/blob/master/README.md) for instructions in building the example from source and for troubleshooting.

<img src="http://i.imgur.com/AUSndW8.png" width="400">
<img src="http://i.imgur.com/QcLUkPC.png" width="400">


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


# Problems and Troubleshooting

See the [Vive troubleshooting guide](https://github.com/osudrl/CassieVrConrols/wiki/Vive-Troubleshooting) in this wiki.

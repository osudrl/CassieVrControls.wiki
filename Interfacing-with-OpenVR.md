# Resources and Research

## Interfacing directly in Linux

So far, work has been to interface with [Valve's OpenVR API](https://github.com/ValveSoftware/openvr) on [Linux using this guide](https://www.gamingonlinux.com/articles/first-steps-with-openvr-and-the-vive-on-linux.7229).  Work has been to get the [samples](https://github.com/ValveSoftware/openvr/tree/master/samples) working to show that the Vive is properly working.

Valve released a linux-specific [documentation page](https://github.com/ValveSoftware/SteamVR-for-Linux) about their VR on Linux.  

### Potentially Helpful Resources

* [This reddit user](https://www.reddit.com/r/Vive/comments/674jyv/the_vive_works_in_linux/)  found a way to get his Vive working on Linux.
* [A Github issue](https://github.com/ValveSoftware/openvr/issues/10) on the openvr repository about troubleshooting the hellovr demo for Linux.
* [Another GitHub issue](https://github.com/ValveSoftware/openvr/issues/232) where the person who opened the issue followed the same guide I was following and had the same issue.
* [This huge thread](https://github.com/ValveSoftware/openvr/issues/213) discusses the development and testing of SteamVR on linux.
* [This Github user](https://github.com/ChristophHaag) forked the openvr sdk to get it to work for Linux a few months ago and may be a resource to reach out to.
* Steam's [SteamVR-for-Linux](https://github.com/ValveSoftware/SteamVR-for-Linux) readme.
* MuJoCo's VR simulation is introduced in [this thread](http://www.mujoco.org/forum/index.php?threads/mjvive-cpp-with-mujoco-1-50-and-openvr-1-0-7.3451/#post-3935) with [source code here](http://www.mujoco.org/book/source/mjvive.cpp) to provide an example of a successful implementation of the OpenVR library.

## Interfacing with OpenVR on Windows

These two examples in addition to the OpenVR github samples and the mujoco example can help with trying to interface with OpenVR on Windows.

https://github.com/Omnifinity/OpenVR-Tracking-Example

https://github.com/JamesBear/directx11_hellovr

## VRUI

[An external tool called vrui](http://www.vronlinux.com/articles/quake-iii-arena-maps-in-vr-under-linux-with-vive-vrui.38) may be an alternative way to interface with OpenVR and this may be set up with [this guide](http://doc-ok.org/?p=1508).

## OSVR

[This article](http://www.vronlinux.com/articles/collabora-is-analyzing-vives-lighthouse-signals.26) references the [OSVR project](https://github.com/OSVR/SteamVR-OSVR) which might be an alternative to using the OpenVR SDK.

## Using a python OpenVR library

This hasn't been much looked into, but a [github repo](https://github.com/cmbruns/pyopenvr) supposedly interfaces with the Vive and is discussed [here on reddit](https://www.reddit.com/r/Vive/comments/4iy1fr/new_python_bindings_for_vive_openvr_developer_sdk/).

# Problems and Troubleshooting

One of the most difficult problems with attempting to run VR on Linux is SteamVR using the integrated graphics over the high-performance card.  There is a [tutorial](http://ubuntuhandbook.org/index.php/2016/04/switch-intel-nvidia-graphics-ubuntu-16-04/) to get Ubuntu systems to switch to a Nvidia GPU with the proper drivers.

However, even after switching the preferred graphics card, SteamVR fails to initialize and has crashed on every boot attempt.
![Linux SteamVR crash](http://i.imgur.com/nfNqr2Q.png)

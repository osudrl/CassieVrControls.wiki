## Resources and Research
So far, work has been to interface with [Valve's OpenVR API](https://github.com/ValveSoftware/openvr) on [Linux using this guide](https://www.gamingonlinux.com/articles/first-steps-with-openvr-and-the-vive-on-linux.7229).  Work has been to get the [samples](https://github.com/ValveSoftware/openvr/tree/master/samples) working to show that the Vive is properly working.

Valve released a linux-specific [documentation page](https://github.com/ValveSoftware/SteamVR-for-Linux) about their VR on Linux.  

Resources:
* [This reddit user](https://www.reddit.com/r/Vive/comments/674jyv/the_vive_works_in_linux/)  found a way to get his Vive working on Linux.
* [An external tool called vrui](http://www.vronlinux.com/articles/quake-iii-arena-maps-in-vr-under-linux-with-vive-vrui.38)
* [This Github user](https://github.com/ChristophHaag) forked the openvr sdk to get it to work for Linux a few months ago and may be a resource to reach out to.
* [A Github issue](https://github.com/ValveSoftware/openvr/issues/10) on the openvr repository about troubleshooting the hellovr demo for Linux.
* Another GitHub



## Problems and Troubleshooting

One of the most difficult problems with attempting to run VR on Linux is SteamVR using the integrated graphics over the high-performance card.  There is a [tutorial](http://ubuntuhandbook.org/index.php/2016/04/switch-intel-nvidia-graphics-ubuntu-16-04/) to get Ubuntu systems to switch to a Nvidia GPU with the proper drivers.

However, even after switching the preferred graphics card, SteamVR fails to initialize and has crashed on every boot attempt.
![Linux SteamVR crash](http://i.imgur.com/nfNqr2Q.png)

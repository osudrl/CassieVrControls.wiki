## Resources and Research
So far, work has been to interface with [Valve's OpenVR API](https://github.com/ValveSoftware/openvr) on Linux using [this guide](https://www.gamingonlinux.com/articles/first-steps-with-openvr-and-the-vive-on-linux.7229).  Work has been to get the [samples](https://github.com/ValveSoftware/openvr/tree/master/samples) working to show that the Vive is properly working.

Valve released a linux-specific [documentation page](https://github.com/ValveSoftware/SteamVR-for-Linux) about their VR on Linux.  

[This](https://www.reddit.com/r/Vive/comments/674jyv/the_vive_works_in_linux/) reddit user found a way to get his Vive working on Linux.

## Problems and Troubleshooting

One of the most difficult problems with attempting to run VR on Linux is SteamVR using the integrated graphics over the high-performance card.  There is a [tutorial](http://ubuntuhandbook.org/index.php/2016/04/switch-intel-nvidia-graphics-ubuntu-16-04/) to get Ubuntu systems to switch to a Nvidia GPU with the proper drivers.

However, even after switching the preferred graphics card, SteamVR fails to initialize and has crashed on every boot attempt.
![Linux SteamVR crash](http://i.imgur.com/nfNqr2Q.png)

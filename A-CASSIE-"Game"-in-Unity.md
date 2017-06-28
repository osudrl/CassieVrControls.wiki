# Getting Started

I followed [this tutorial](https://www.raywenderlich.com/149239/htc-vive-tutorial-unity) and had no problems getting unity and SteamVR set up, after I uninstalled the newest version of unity and installed Unity 5.5.4 instead [see here](##Version-Issue). 


Webpage Tutorials:

* [raywenderlich.com](https://www.raywenderlich.com/149239/htc-vive-tutorial-unity)

Video Tutorials: 

* [Setup and Button Events](https://www.youtube.com/watch?v=LZTctk19sx8)
* ~[Using VRTK](https://www.youtube.com/watch?v=tyFV9oBReqg)~






d



dd
d
d
d
d
d

d


dd
d

dd




# Problems Troubleshooted

## Version Issue

*[SOLVED]* Controller models don't show up in Unity game

This issue is when you load into your unity scene and start playing the game in VR, but **the controllers don't show up in VR space**. At first, I blamed this problem on the following error message I kept getting when either loading the SteamVR plugin or launching the game in VR.  Unsure what the error message really refers to, but here are some resources that have helped other people in fixing it.

* Error Text: *"Failed to load IVRRenderModels interface version IVRRenderModels_005"*
* Supposedly solved on [steam forums](https://steamcommunity.com/app/358720/discussions/0/357286663674402763/) with [this script replacement](https://onedrive.live.com/?authkey=%21AFZ3fXxpGE3lX0Y&v=TextFileEditor&id=B9202A93C3266FE3%21269733&cid=B9202A93C3266FE3&parId=B9202A93C3266FE3%21269732)
* Potential solution on [unity forums](http://answers.unity3d.com/questions/1336442/steam-vr-failed-to-load-ivrrendermodels-interface.html)
* A post about this error on [reddit](https://www.reddit.com/r/SteamVR/comments/6dp2vr/steamvr_breaks_in_unity_561/)

The solution that worked for me was to **use Unity 5.5.4 rather than 5.6.2**.  This problem may be fixed as bugs are patched in the software and the up-to-date version is further updated.  But as soon as I uninstalled unity and reinstalled 5.5.4, the controllers showed up in VR for me.

If the problem is solved, or the project isn't experiencing this problem, the controllers will be visible in the Unity world:
![Unity when it's not having this issue](http://i.imgur.com/5Ljcomg.png)

### TLDR: Use Unity 5.5.4 rather than a newer version.
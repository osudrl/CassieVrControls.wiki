# Getting Started

## Setting Up The Vive

### Base Stations

According to SteamVR software and the [pre-installation guide](https://support.steampowered.com/kb_article.php?ref=2001-UXCM-4439), the base stations need to be mounted with the following guidelines:

* Not more than 16 feet apart
* Above 6.5 feet off the ground
* Need to face each other somewhat
* Pointed 30-45 degrees towards the floor

Note that each base station needs power and that the power cords are not very long.

### SteamVR software

So far, the only way I have gotten Vive development to work is through the SteamVR software downloadable through the steam web store for free.  Install steam [here](http://store.steampowered.com/about/) and download SteamVR.

### Setup for Development

Although there seems to be a traditional SDK for download on the [HTC website](https://developer.viveport.com/us/develop_portal/), so far I found that the easiest way to get started developing for the Vive is to use Unity.

**I followed [this tutorial](https://www.raywenderlich.com/149239/htc-vive-tutorial-unity) and had no problems** getting unity and SteamVR set up, after I uninstalled the newest version of unity and installed [Unity 5.5.4](https://unity3d.com/unity/whats-new/unity-5.5.4) from the [Unity Archive](https://unity3d.com/get-unity/download/archive) instead (see below).  If the webpage tutorial is too confusing or long, [this video](https://www.youtube.com/watch?v=LZTctk19sx8 "Setup and Button Events") may work better.

The tutorial goes through some simple VR game staples such as:
* Grabbing objects with the triggers
* Shooting lasers from the tips of the controllers
* Teleportation around the room

Even if grabbing objects and lasers aren't applicable, the first three sections (Getting Started, Setting up SteamVR, Handling Input) help get a working VR project started quickly.

# Problems Troubleshooted

## *[SOLVED]* Controller models don't show up in Unity game

This issue is when you load into your unity scene and start playing the game in VR, but **the controllers don't show up in VR space**. At first, I blamed this problem on the following error message I kept getting when either loading the SteamVR plugin or launching the game in VR.  Unsure what the error message really refers to, but here are some resources that have helped other people in fixing it.

Error Text: *"Failed to load IVRRenderModels interface version IVRRenderModels_005"*

* ~Supposedly solved on [steam forums](https://steamcommunity.com/app/358720/discussions/0/357286663674402763/) with [this script replacement](https://onedrive.live.com/?authkey=%21AFZ3fXxpGE3lX0Y&v=TextFileEditor&id=B9202A93C3266FE3%21269733&cid=B9202A93C3266FE3&parId=B9202A93C3266FE3%21269732)~
* ~Potential solution on [unity forums](http://answers.unity3d.com/questions/1336442/steam-vr-failed-to-load-ivrrendermodels-interface.html)~
* ~A post about this error on [reddit](https://www.reddit.com/r/SteamVR/comments/6dp2vr/steamvr_breaks_in_unity_561/)~

The solution that worked for me was to **use Unity 5.5.4 rather than 5.6.2**.  This problem may be fixed as bugs are patched in the software and the up-to-date version is further updated.  But as soon as I uninstalled unity and reinstalled 5.5.4, the controllers showed up in VR for me.

If the problem is solved, or the project isn't experiencing this problem, the controllers will be visible in the Unity world:
![Unity when it's not having this issue](http://i.imgur.com/5Ljcomg.png)

### TLDR: Use Unity 5.5.4 rather than a newer version.

## Problems like "Compositor not starting properly"

When first starting, I had a lot of issues with the SteamVR software crashing on startup due to problems with the compositor starting properly.  After about a day of troubleshooting, I this issue went away when I changed a setting in my Nvidia Control Panel to globally prefer using my Nvidia high performance card over my integrated graphics card.

I changed the following setting from "Auto Select" to "High-performance graphics":
![Choosing Nvidia card](http://i.imgur.com/0lQSaEQ.png)

I'm not confident that changing that setting was the change that fixed the problem, but as well as I know issues and crashes where the error message complains about the "Compositor" mean that SteamVR is trying to use the wrong graphics card on the PC.
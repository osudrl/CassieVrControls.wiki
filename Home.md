# Robot VR Tools - An Introduction

The HTC Vive can be used to track and control the walking robot CASSIE.  While controlling a CASSIE game or demo is a feature expected to be implemented in the future,
the main focus right now is to use the HTC Vive coupled with the SteamVR software to track the position of the robot in the real world.  

My vive quick start guide for linux can be found [here](https://github.com/flipturnapps/CassieVrControls/wiki/Vive-Setup-Guide).

# Tracking

## Using Valve's OpenVR SDK 

Valve released the [OpenVR SDK](https://github.com/ValveSoftware/openvr) to allow development for the Vive in C/C++. 

Work so far on using openvr is documented on [this wiki page](https://github.com/flipturnapps/CassieVrControls/wiki/Interfacing-with-OpenVR) and mostly the [OpenVR tracking example repository](https://github.com/flipturnapps/OpenVR-Tracking-Example).

## Unity's SteamVR plugin

By developing a [Unity](https://unity3d.com/) game that uses the [SteamVR plugin](https://www.assetstore.unity3d.com/en/#!/content/32647), a virtual scene can be easily generated using Unity's builtin tools. In addition to easily accessing tracking data, a game in Unity could also be a quick way to
 make a demo or controller using virtual reality for the robot.

Work in Unity is documented on [this wiki page](https://github.com/flipturnapps/CassieVrControls/wiki/A-CASSIE-%22Game%22-in-Unity).

# OpenVR Quick Start

This guide will outline absolute essentials of interfacing with OpenVR to get tracking and other data from the HTC Vive.  The guide will have sections on: 
* Hardware and software setup
* Essential VR namespace calls
* Interpreting OpenVR's output
* Compiling and linking with OpenVR

# Hardware and Software setup

The setup process includes:
* Mounting of the base stations
* Connecting the HTC Vive to the link box
* Connecting the link box to the machine
* Installing proper drivers and dependencies
* Installing Steam and SteamVR
* Cloning openvr from Valve

The setup process is covered in detail in the 
[Vive Setup Guide](https://github.com/flipturnapps/CassieVrControls/wiki/Vive-Setup-Guide)
 for both Windows and Linux (Ubuntu) operating systems.

 # Essential VR Namespace Calls

```c++
EVRInitError eError = VRInitError_None;

/*
VR_Init (
  	arg1: Pointer to EVRInitError type (enum defined in openvr.h)
  	arg2: Must be of type EVRApplicationType

  		The type of VR Applicaion.  This example uses the SteamVR instance that is already running.  
        Because of this, the init function will fail if SteamVR is not already running. 

        Other EVRApplicationTypes include:
        	* VRApplication_Scene - "A 3D application that will be drawing an environment.""
        	* VRApplication_Overlay - "An application that only interacts with overlays or the dashboard.""
        	* VRApplication_Utility
*/

vr_pointer = VR_Init(&eError, VRApplication_Background);
```

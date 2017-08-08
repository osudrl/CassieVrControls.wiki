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

## VR Init

Before the VRSystem can be used, the system first needs to be initialized.  The following snippet will initialize the VR System and check/print any errors that occur.
```c++
EVRInitError eError = VRInitError_None;
vr_pointer = VR_Init(&eError, VRApplication_Background);
if (eError != VRInitError_None)
{
	vr_pointer = NULL;
	printf("Unable to init VR runtime: %s \n", 
		VR_GetVRInitErrorAsEnglishDescription(eError));
	exit(EXIT_FAILURE);
}
```

VR_Init takes two arguments, the first is an error pointer and the second is the Application Type.  In this case, `VRApplicatoin_Background` is the Application Type, but other EVRApplicationTypes include:
* VRApplication_Scene - A 3D application that will be drawing an environment.
* VRApplication_Overlay - An application that only interacts with overlays or the dashboard.
* VRApplication_Utility -  This application type is appropriate for things like installers.




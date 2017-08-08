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

## Namespace and Include

### Namespace
When interfacing with OpenVR in an application like the following steps details, it is best to include `using namespace vr` towards the top of the module's header file.

Without the "namespace" line, all VR calls and references need to be preceded by `vr::`.  `VR_Init` becomes `vr::VR_Init` and `EVRInitError` becomes `vr::EVRInitError`.  The rest of this guide asssumes you are using the vr namespace.

### Include Statement

The openvr header needs to be included for any VR functions to work.  I have had succcess including **"headers/openvr.h"** instead of just **"openvr.h"** because then only the path to the root of the openvr repository clone needs to be provided to compile the final product.  More on linking and referencing openvr in the "Compiling and Linking with OpenVR" section of this guide.

### TLDR

If you are unsure what to include and what your header file should look like at this point in the guide, copy the following snippet and move on.

```c++
//myvr.h - Sample header file stub
#include <headers/openvr.h>
using namespace vr;

//You may want to put the global variables in a class, or just leave them here.
IVRSystem* vr_pointer = NULL;

```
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

VR_Init takes two arguments, the first is an error pointer and the second is the Application Type.  In this case, `VRApplication_Background` is the Application Type, but other EVRApplicationTypes include:
* **VRApplication_Scene** - A 3D application that will be drawing an environment.
* **VRApplication_Overlay** - An application that only interacts with overlays or the dashboard.
* **VRApplication_Utility** -  This application type is appropriate for things like installers.

In the `VRInit` line, `vr_pointer` is declared as a global variable in the header file for use throughout the application.

## VR Shutdown

Technically, the only thing thats needed to shutdown the VR system/application is calling `VR_Shutdown()`, but in a larger application, this small function may be more helpful.

```c++
Shutdown() 
{
	if (vr_pointer != NULL)
	{
		VR_Shutdown(); 
		vr_pointer = NULL;
	}
}
```



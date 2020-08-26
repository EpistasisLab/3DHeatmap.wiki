Notes on the VR needs of the project and the ever-changing world of VR plugins and SDK's.

# Current VR state (8/25/20 commit 8fe92937a9ef7)

## SteamVR SDK 1.23
This is the old one. Must be downloaded from old releases in the SteamVR Unity SDK github project.
We're using this because it supports VRTK 3.3.

## VRTK
### Version 3.3
This is the OLD version of VRTK and is no longer maintained. The newer one is VRTK 4, but it's still (as of early 2020 at least) hard to use and missing functionality like UI interaction and tooltips. So for now we've been using 3.3.

VRTK 3.3 only runs on SteamVR SDK 1.23, and not on the current SteamVR 2, so we won't be using it going forward.

This is used to provide
* menu/UI interaction via pointer from the controller
* tooltips that show functionality of the buttons
* some wrapper functionality for basic controller interaction. See VRManager object | [Left|Right]Controller -> VRControllerEventHandler
* some wrapper functionality for getting things like play-area position and headset position

It provides wrapper functionality for different SDKs, for example the Oculus (OVR) sdk can be added to the project under the VRTK_SDKManager object. This was done already but the tooltip functionality wasn't working for the oculus touch controllers and I couldn't get it debugged, so I disabled the 'Oculus' object under VRTK_SDKSetups. This means that the VRTK manager won't use it when it detects an Oculus at startup, and will fall back to using the SteamVR SDK that will handle the Oculus.

## Oculus SDK
This has been added to the project, but disabled - see above under VRTK 3.3.
This is not the newer one that supports OpenXR, it was added some time ago.

## Controller input mapping
Is currently handed via the VRTK 3.3 VRTK_ControllerEvents, whose events are handled by this project's wrapper VRControllerEventHandler, which maps input to the code in VRManager. Going forward, we'll want to use and update this wrapper to work with whatever VR SDK and input system we use, so that the code in VRManager can remain the same regardless of VR SDK. We may need different wrappers for different input systems, if OpenXR is not yet a viable option.

# Moving forward
The key question is what set of VR SDKs to use going forward and to get things ported to Quest.

## OpenXR
This looks like the future for all integrating all VR systems with Unity, but is not 100% developed and supported yet.

Michael Dardour comments
> Ive been using the beta in this github: https://github.com/ValveSoftware/steamvr_unity_plugin. When I first started using it, it requested I worked off Unity Version 2020.1 however now I believe it says it works on the latest 2019 version. I'll admit their documentation is a little lacking, but their quickstart guide is a little helpful. Setting the SteamVR Input is mandatory especially if you want to try out the interactions example that they provide. I'd recommend using the interactions scene to try and get by. The subfolder for the Interactions test scene should be Assets/SteamVR/InteractionSystem/Sample. If you are getting alot of purple artifacts then I'd suggest restarting with a fresh project, I think those are caused by the pipeline but I am not 100% sure on that.

### Oculus Rift and Quest
From what I understand, the newest Oculus SDK for Unity supports OpenXR. But I don't know how input mapping/interaction works.

#### Quest and VRTK 4 (ie not 3.3)
Here's a somewhat recent tutorial
https://medium.com/@handspringer/build-a-vr-game-with-vrtk-for-the-oculus-quest-part-1-9cf9f767f109

### SteamVR
Unity/Valve support for OpenXR in unity is in beta, but I believe it's functional for rendering to headsets and getting pose state. But I believe input/interaction is still handled thru unity XR Interaction System (is that the right name?).
### Specific functionality
How do we get the UI interaction and tooltips that VRTK 3.3 is providing? VRTK 3.3 won't be usable after we update the various SDKs.

Which tools have what we need and will work with the SDKs we choose?
* VRTK 4?
* Unity XR Interaction Toolkit?
* OpenXR?
* Might need to copy the code for UI interaction and tooltips from VRTK 3.3 and make our own versions.


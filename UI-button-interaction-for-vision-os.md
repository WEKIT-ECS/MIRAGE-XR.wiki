# Scene setup required

## XR origin, ray cast, plane management

In scene `Start`, the GameObject `MixedRealityPlayspace` needs to have an `XROrigin`, the `ARRaycastManager` (from AR Foundation), `ARPlaneManager` (from AR Foundation), and `InputActionManager` (from XR Interaction). The InputActionManager needs to have `XRI Default Input Actions` (XR Interaction Samples - Starter Assets) and `XRI PolySpatial Input Actions` to be added (from XR Interaction Samples from the VisionOS sample) -- add the Samples via Package Manager!

![image](https://github.com/user-attachments/assets/fd86007a-3924-445b-ab04-2e1c4d47ba68)

## Camera setup

Next, `MainCamera` needs to also have a `VolumeCamera` attached, with `Unbounded_VolumeCameraConfiguration` selected. Consequently also a `VolumeCameraResizer` with `Scale to fit`. `MixedRealityInputModule` might have to be inactivated, same as `ConeCastGazeProvider`. 

![image](https://github.com/user-attachments/assets/6ff9c2cb-9b97-4c9b-bbea-c0f84786dcc1)

Two `Tracked Pose Driver` game objects complement this: the first one from the `Input System` package, the second one is system-level (coming from XR legacy input helpers package, probably not needed). They both set up XR device position/rotation/state information for the `Input System`.

![image](https://github.com/user-attachments/assets/63f5f63f-08b1-4708-b4bf-6a379a4eef02)

## XR rig

The `XRI_simple_rig` prefab from the XR Interaction samples needs to be added to the `Root` game object, removing the `Scene Camera`. Since XR origin and AR session are already initiated somewhere else, they can be removed / deactivated. This leaves only the `XRInteractionManager` component here - and the child game objects setting up input mappings.

![image](https://github.com/user-attachments/assets/fbc55701-e12c-48df-ab27-beee5e7954d3)

`Primary Interaction Group` and `Secondary Interaction Group Variant` can have the XRInteractionManager directly assigned:

![image](https://github.com/user-attachments/assets/2f87839d-25bc-4a33-9bf7-c2097c89495f)

Poke and NearFarInteractors should allow for UI interaction:

![image](https://github.com/user-attachments/assets/d389929f-2b16-438a-a215-ea58fb3f8e4f)

![image](https://github.com/user-attachments/assets/6fb090bc-7bc1-4a13-af52-56728a183855)

# Set up the PolySpatialInputAction mappings in project settings

PolySpatial and XRInteraction samples both provide InputMaps (in `Assets/Samples/PolySpatial/InputMaps` and in `Assets/Samples/XRInteractionToolkit/3.0.5/VisionOS/Input`). Select the **XRIPolySpatialInputActions** and assign them via button click as project-wide input actions.

The **XRIPolySpatialInputActions** input actions should look like this: 

![image](https://github.com/user-attachments/assets/00f0f396-bdf9-44cb-9385-00f8a1a42080)

and

![image](https://github.com/user-attachments/assets/ad57df6d-2945-4cde-9b5d-caef0385e54c)

And `PolySpatialXRHMD` should be added to the Settings panel:

![image](https://github.com/user-attachments/assets/3b555b65-e619-4ce1-9ea0-f75a6862f692)

## OpenXR settings

`Eye Gaze Interaction Profile` needs to be added to the `OpenXR` settings:

![image](https://github.com/user-attachments/assets/9e8938c7-b5e8-46c2-a087-a2aa1531529a)

The `Apple visionOS` settings remain unchanged:

![image](https://github.com/user-attachments/assets/bc77c019-71c8-4139-826d-9b7c72524cd5)

Mind it that the setting `Upper Limb Visibility` currently is not set by the play-to-device mode for unbounded volume cameras, but only is enforced when building (PolySpatial 1.3.9).

## PolySpatial settings

unchanged:

![image](https://github.com/user-attachments/assets/9de10485-7800-4aa5-ab50-0c915a5b8648)

# Make GameObject interactable

![image](https://github.com/user-attachments/assets/90322b10-4da9-4f5c-b3e9-00090eed2216)

# Fix broken shader

If there is a shader errors flagged in line 146, replace this line with 
`#if defined(SHADOWS_SHADOWMASK) && (UNITY_ALLOWED_MRT_COUNT > 4)`
in the the Unity shader graph core package. File name: `PBRDeferredPass.hlsl`

# Packages

For builds, PolySpatial 1.3.9 requires to reduce the dependency for the collections package to 1.2.3, which also 
makes the gltf package fall down to an earlier version that is not yet dependent on a higher collections package.

----

OLD:

# Alternative script injection

You may also need the **XRTouchSpaceInteractor** script with the same input action reference.

![image](https://github.com/user-attachments/assets/e409b64e-6593-42cc-b686-04aad10297b0)

Buttons can use the simple script **VisionOSButtonInteraction** to invoke a unity event. The script looks like this:
```
using System;
using UnityEngine;
using UnityEngine.Events;
using PolySpatial.Samples;

namespace MirageXR
{
    public class VisionOSButtonInteraction : SpatialUI
    {
        public UnityEvent onClick;

        public override void Press(Vector3 position)
        {
            Debug.Log("Button pressed");
            onClick?.Invoke();
        }

    }
}
```

The script can be assigned like this in one of the spatial view scripts, this is from the **MainScreenSpatialView** script:
```
#if UNITY_VISIONOS
        void Start()
        {
                _buttonSidebarCollapse.gameObject.AddComponent<VisionOSButtonInteraction>();
                _buttonSidebarExpand.gameObject.AddComponent<VisionOSButtonInteraction>();
                _buttonSettings.gameObject.AddComponent<VisionOSButtonInteraction>();
                _buttonSorting.gameObject.AddComponent<VisionOSButtonInteraction>();
                _buttonAddNewActivity.gameObject.AddComponent<VisionOSButtonInteraction>();
        }
        public void SetActionOnButtonSidebarCollapseClick(UnityAction action) => _buttonSidebarCollapse.gameObject.GetComponent<VisionOSButtonInteraction>().onClick.AddListener(action);
        public void SetActionOnButtonSidebarExpandClick(UnityAction action) => _buttonSidebarExpand.gameObject.GetComponent<VisionOSButtonInteraction>().onClick.AddListener(action);
        public void SetActionOnButtonSortingClick(UnityAction action) => _buttonSorting.gameObject.GetComponent<VisionOSButtonInteraction>().onClick.AddListener(action);
        public void SetActionOnButtonAddNewActivityClick(UnityAction action) => _buttonAddNewActivity.gameObject.GetComponent<VisionOSButtonInteraction>().onClick.AddListener(action);
        public void SetActionOnInputFieldSearchValueChanged(UnityAction<string> action) => _searchField.SafeSetListener(action);

#else
        public void SetActionOnButtonSidebarCollapseClick(UnityAction action) => _buttonSidebarCollapse.SafeSetListener(action);
        public void SetActionOnButtonSidebarExpandClick(UnityAction action) => _buttonSidebarExpand.SafeSetListener(action);
        public void SetActionOnButtonSortingClick(UnityAction action) => _buttonSorting.SafeSetListener(action);
        public void SetActionOnButtonAddNewActivityClick(UnityAction action) => _buttonAddNewActivity.SafeSetListener(action);
        public void SetActionOnInputFieldSearchValueChanged(UnityAction<string> action) => _searchField.SafeSetListener(action);
#endif
```

# Remove MRTk data providers

Most (all?) data providers can be removed as we phase it out.

MRTK config data providers:
![image](https://github.com/user-attachments/assets/19cc27df-544f-4bee-953b-b40f6335cfd7)

Check branch **herman1412/visionos-build-test** for working button interaction
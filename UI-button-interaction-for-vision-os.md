# Set up the PolySpatialInputAction mappings

PolySpatial provides an InputMap in `Assets/Samples/PolySpatial/InputMaps`. Select the **PolySpatialInputActions** and assign them via button click as project-wide input actions.

The **PolySpatialInputActions** input actions should look like this: 
![image](https://github.com/user-attachments/assets/75017483-1ca2-4a4f-ab19-a88f3cb54ff2)

# Scene set up

The start scene will need to contain a manager with the **SpatialUIManager** script and the **PolySpatialInputActions** input actions reference assigned to it. You may also need the **XRTouchSpaceInteractor** script with the same input action reference.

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

MRTK config data providers:
![image](https://github.com/user-attachments/assets/19cc27df-544f-4bee-953b-b40f6335cfd7)

Check branch **herman1412/visionos-build-test** for working button interaction
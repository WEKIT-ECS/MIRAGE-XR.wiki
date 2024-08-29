# How to create new spatial User Interface dialogues

`UI_Kit_Spatial` is intended for creating spatial Augmented Reality user interfaces (UIs) and thus provides a collection of UI elements that can be added to a scene as prefabs or directly through the GameObject context menu, similar to Unity's standard elements. 

When setting up `screens` as prefabs, you need to:

1. Create the view prefab using:

    * UI elements from JetStyle (Menu GameObject/VisionUI), see also [JetStyle UI ToolKit](https://github.com/jetstyle/Apple-Vision-Pro-UI-Kit) ![jetstyleUIelements](https://github.com/user-attachments/assets/4115086e-ed67-45c2-9a9e-5ec7c3579c35)

    * Our own complex UI elements (residing in /Assets/MirageXR/Design/MobileUI/Prefabs/UI_KIT_Spatial)
    * (Maybe fallback UI elements from the mobile, but probably better not)

2. Create new **view script** 

    * ![view-script](https://github.com/user-attachments/assets/96b278fd-2d1e-48df-9b68-4da41068c594)

> [!Note]
> The view script should contain listeners for all UI interaction that triggers controller functionality (e.g. `OnToggleOrientationValueChanged`: this then should call the controller method for changing the value in the data model, so the views can be switched easily between platforms) 

3. Create new **controller script**: should contain business logic for functionality (e.g., `OnCaptureImage`)

4. Attach controller and view scripts to the prefab root GameObject 

    * ![attachScriptToRootGO](https://github.com/user-attachments/assets/b526fdfd-c902-4a7e-8c20-a48b1d29fd56)

> [!Note]
> For now, store all main screens into `/Assets/MirageXR/Design/MobileUI/Prefabs/UI_KIT_Spatial` or with `/Assets/MirageXR/ContentType/[theType]/Editors/Hololens` (we will rename these editor paths to `Spatial` soon)

# Example screen

Below is an example layout of the main screen using a sidebar menu, the activity list, a search bar, and the tab-switching functionality:

<img width="654" alt="Screenshot 2024-07-04 at 02 09 20" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/737c71e6-dfb2-49e3-9f9c-5f569b451d4c">

# List of MirageXR UI Elements

1. Button: A simple round button with an icon.
2. ProgressBar: A pseudo progress bar that displays the percentage of elements. Use with the script `CustomHorizontalProgressBar.cs`. Pass the number of elements to the method `UpdateProgressBar(int A, int B, int C)`.
<img width="553" alt="Screenshot 2024-07-04 at 01 55 23" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/d6efc161-6679-433b-ade7-55e6d3c8c1bd">

3. Sidebar_Spatial: The main composite element for the main menu. Use with the script `SidebarView.cs`.
    * TitleText_Spatial
    * MainLabelText_Spatial
    * Button_Round_Simple_Spatial
    * SidebarSectionToggle_Spatial: is a toggle group consisting of individual toggle items of SidebarItem_Spatial type. Use with the script `TwoStateButton_Sidebar.cs`. 
    * SidebarItem_Spatial
<img width="270" alt="Screenshot 2024-07-04 at 01 56 23" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/b41d1677-a95d-4281-b175-5304d709672c">
<img width="439" alt="Screenshot 2024-07-04 at 02 29 21" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/5b970969-dc0e-4e4e-b842-a7021d0e84cb">

4. Slider_closed: A collapsed version of Sidebar_Spatial.
<img width="125" alt="Screenshot 2024-07-04 at 02 00 29" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/dec0ef51-cbeb-457f-9356-39bc1763e96a">

5. Toggles:
    * RoundToggle_Spatial
    * Toggle_HomeScreen: Use with the script `SwitchToggleWithText_Spatial.cs`.
    * ToggleGroup_Spatial: Use with the script `SwitchToggleImageAndText_Spatial.cs`.
<img width="596" alt="Screenshot 2024-07-04 at 02 05 09" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/fb85d8be-0e2b-4762-b7ae-c52ebef0ed11">

6. InputField_Search_Spatial
<img width="808" alt="Screenshot 2024-07-04 at 02 05 54" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/0dc688bb-e247-42a1-b494-b2c71afeb829">

7. Texts:
    * TitleText_Spatial: Text for headers.
    * MainLabelText_Spatial: Standard text.
    * GrayUnderlinedText_Spatial: Underlined text for activity items.

8. ActivityItem_Spatial: An element for the activity list. Use inside the standard Scroll Rect.
<img width="805" alt="Screenshot 2024-07-04 at 02 06 55" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/1bbaf50d-d6e5-4579-9e7b-7657aac7041c">

9. AddNewActivity_Spatial: An element for adding a new activity.
<img width="531" alt="Screenshot 2024-07-04 at 02 07 46" src="https://github.com/WEKIT-ECS/MIRAGE-XR/assets/34060044/bd27326f-5ae3-4f02-a285-ac2168ad35d6">

> [!Note]
> Elements not included in UI_Kit_Spatial can be found in the mobile UI_Kit and under Gameobject/VisionUI.

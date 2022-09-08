## # Dialog

The `Dialog` can be accessed through the `RootView` instance.

`RootView_v2.Instance.dialog`

`Dialog` has three different forms of display:
* Middle

Can display a **description** and has a **close button**, but has only **two choices**.
The `canBeClosedByOutTap` parameter indicates whether the window can be closed when clicked outside the dialog box boundary.

```
        RootView_v2.Instance.dialog.ShowMiddle(
            "Middle Dialog Test!",
            "description",
            "Left", () => Debug.Log("Left - click!"),
            "Right", () => Debug.Log("Right - click!"),
            isCanBeClosedByOutTap);
```

```
    public void ShowMiddle(string label, string description, string textLeft, Action onClickLeft, string textRight, Action onClickRight, bool canBeClosedByOutTap = true)
    {
        var contents = new List<DialogButtonContent> { new DialogButtonContent(textLeft, onClickLeft), new DialogButtonContent(textRight, onClickRight) };
        Show(DialogType.Middle, label, description, contents, canBeClosedByOutTap);
    }
```

![middle](https://user-images.githubusercontent.com/20320355/189007005-c851873d-d2bc-47e0-bdc7-371960c79108.gif)

* Middle Multiline

![middle_m](https://user-images.githubusercontent.com/20320355/189007056-d8b30c05-50df-494a-abab-277d6355dfd9.gif)

* Bottom Multiline

![bottom_m](https://user-images.githubusercontent.com/20320355/189007065-41527fac-46bf-4bf7-946e-1117c4f6f8d0.gif)

The start scene will need to contain a manager with the **SpatialUIManager** script and the **PolySpatialInputActions** input actions reference assigned to it. You may also need the **XRTouchSpaceInteractor** script with the same input action reference.
![image](https://github.com/user-attachments/assets/e409b64e-6593-42cc-b686-04aad10297b0)

The **PolySpatialInputActions** input actions should look like this: 
![image](https://github.com/user-attachments/assets/75017483-1ca2-4a4f-ab19-a88f3cb54ff2)

Buttons can use the simple script **VisionOSButtonInteraction** to invoke a unity event. The script looks like this:
![image](https://github.com/user-attachments/assets/9832fae8-56a1-4305-9de8-6cef9c219665)

The script can be assigned like this in one of the spatial view scripts (you may want to move this logic):
![image](https://github.com/user-attachments/assets/6cea4ad2-4d9b-4eac-9784-5151ddc450fe)

MRTK config data providers:
![image](https://github.com/user-attachments/assets/19cc27df-544f-4bee-953b-b40f6335cfd7)

Check branch **herman1412/visionos-build-test** for working button interaction
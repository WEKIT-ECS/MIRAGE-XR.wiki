The start scene will need to contain a manager with the **SpatialUIManager** script and the **PolySpatialInputActions** input actions reference assigned to it. You may also need the **XRTouchSpaceInteractor** script with the same input action reference.
![image](https://github.com/user-attachments/assets/e409b64e-6593-42cc-b686-04aad10297b0)

The **PolySpatialInputActions** input actions should look like this: 
![image](https://github.com/user-attachments/assets/75017483-1ca2-4a4f-ab19-a88f3cb54ff2)

Currently a button need the **SpatialUIButton** script found in the polyspatial samples in order to register clicks. The regular Button component will not work for triggering onClick events but can be left enabled as the hover effects still work. A box collider may also be needed. To trigger an event when the button is pressed you will need a script to subscribe to the `WasPressed` action from the `SpatialUIButton` script.
Example:
![image](https://github.com/user-attachments/assets/332bf63c-b571-4271-b8c2-8ded4d501dee)


The button should look like this:
![image](https://github.com/user-attachments/assets/ca6181dc-6cb6-46f3-800a-d56e7a5a43c4)

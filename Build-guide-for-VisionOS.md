# MirageXR – Build & Ship to TestFlight for VisionOS

## Contents

- [📋 Prerequisites](#-prerequisites)
- [🛠 Build process](#-build-process)
  - [Before building](#before-building)
  - [Addressable build](#addressable-build)
  - [Unity Build](#unity-build)
  - [Xcode build](#xcode-build)
  - [Upploading to TestFlight](#upploading-to-testflight)
  - [Managing TestFlight build](#managing-testflight-build)
- [🛠 Common Issues/Errors](#-common-issueserrors)

---

## 📋 Prerequisites

| Tool / SDK               | Version | Notes                                   |
|--------------------------|---------------|-----------------------------------------|
| Unity                    | 6000.0.40 LTS + VisionOS Support (PolySpatial 2.0.4) | Install via Unity Hub → Add Modules → **visionOS Support** |
| Xcode                    | 16.2 | Includes visionOS 2.0 SDK |
| Apple Developer Program  | *Individual / Org* | Must be a member of the WEKIT team |

---

## 🛠 Build process

This section will go through the build process step by step.

### Before building
1. Make sure you are on the right branch. There are three repositories that you need to check are up to date and on the right branch.
* MirageXR
* lib-lee
> From MirageXR root: `cd Packages/com.wekit-ecs.lib-lee`
* MirageXR-conciliator
> From MirageXR root: `cd Packages/com.wekit-ecs.MirageXR-conciliator `

2. Moving into Unity, in the top left find `File > Build Profiles` and check that you are on the correct **platform** and have the correct **target SDK** set. It should look something like this:

![image](https://github.com/user-attachments/assets/74ce160f-6cc5-48cf-9860-223b29c1cb3a)


---

### Addressable build

1. To build the addressables on VisionOS navigate to `Window > Asset Management > Addressables > Groups`.
   It should open a floating window that can be pinned to any collection of windows. 

2. In the **addressables groups** window click on `Play Mode Script` and ensure it is set to `Use Existing Build (VisionOS)`. Then click `Build > New Build > Default Build Script`

![Screenshot 2025-07-02 at 06 56 50](https://github.com/user-attachments/assets/d48bae0c-dd9b-4ec1-9dfa-960c6643c113)

![image](https://github.com/user-attachments/assets/ddfce8d9-8d84-4756-831f-af6cba7decd0)



3. If the build is successful you can find a message in the console saying the Addressable content build was a success and the **Addressables Report** window should show up with the time since last successful build started. (Should be around 10-12 minutes for an M2 Mac)

![image](https://github.com/user-attachments/assets/94a0443a-1acc-41e9-a748-ca070b0e57f8)


> ⚠️ **Note:**  
> The Addressables build is not required every time there are changes.
> However if there is no time pressure and as a sanity check it is good to preform.
> For more info on the asset bundles check `Assets Mapping Table` under the `Compiling MirageXR` page.
> If the Library folder is deleted the addressables will have to be rebuilt

---

### Unity Build

1. After the addressables are built navigate back to the build profiles (`File > Build Profiles`) and click **Build**. Select a directory to build the project to, preferably an empty directory or one that already has a previous build in it.

![Screenshot 2025-07-02 at 07 36 32](https://github.com/user-attachments/assets/bab9124a-fd9d-487f-a17b-1f5bf4ed4afc)

2. If the build was successful it should open the files in a Finder window. Double click the **.xcodeproj** file.

![image](https://github.com/user-attachments/assets/5e68095e-f360-4b96-b651-90c82e4e5c49)

---

### Xcode build

1. Navigate to the general tab by opening up the **Project Navigator** in the top left and selecting **Unity-VisionOS**:

![image](https://github.com/user-attachments/assets/017a2794-a486-452b-bd85-71a8fdceb8fb)

2. Under the **General** page check that the **version number** is correct and increment it if needed.

![image](https://github.com/user-attachments/assets/3f80fd19-a3a8-4f10-9677-9cec5fab8062)

3. Navigate to the **Signing and capabilities** tab and select **Automatically manage signing**.

![image](https://github.com/user-attachments/assets/c7df8e3b-4f5a-41f9-8547-b5c6aa347743)

4. For **Team** select **WEKIT EXPERIENCE CAPTURING SOLUTIONS LIMITED**

![image](https://github.com/user-attachments/assets/da830843-bb2d-4dab-b952-9443356c82d4)

5. To archive the build got to the top menu bar and select `Product > Archive`. The build should now start.

![image](https://github.com/user-attachments/assets/84b57695-eed7-4d1b-aaaa-2bcac1c435eb)

---

### Upploading to TestFlight

1. Once the build have completed the **Organizer** window should open showing all the saved archived builds. If it does not open you can find it under `Window > Organizer`.

![image](https://github.com/user-attachments/assets/ed2c2b9f-adb9-478f-9517-d5d4c69a5dd7)

2. In the **Organizer** window select the latest build and press **Distribute App**

![image](https://github.com/user-attachments/assets/3f354cbd-3f4d-45af-804f-eca9c7a71559)

3. A window should pop up, **App Store Connect** should already be selected and you can press distribute. 

![image](https://github.com/user-attachments/assets/da090fb5-b9cd-4b55-84ab-796088ee367a)

4. A progress bar will show up and show when the build has been uploaded successfully.

![image](https://github.com/user-attachments/assets/501e9fab-d3a7-4ca6-bf72-2650da1c4c62)

---

### Managing TestFlight build

1. Log into [App Store Connect](https://appstoreconnect.apple.com/) and select Apps. Then select **MirageXR XRDevelop**.

![image](https://github.com/user-attachments/assets/abc678ce-0fc0-4f9f-a3f3-7cbe09f2128b)

2. Select the **TestFlight** page.

![image](https://github.com/user-attachments/assets/bfbf064b-c899-49ec-b979-797e7361a304)

3. Once on the **TestFlight** page find the build by the version number. Initially the build will show up as depicted below.

![image](https://github.com/user-attachments/assets/d8fcba70-61cd-454f-b07f-f11420c01109)

4. After some time (this might be anywhere from 10 seconds to 10 minutes) it should show up like this.

![image](https://github.com/user-attachments/assets/985d40c5-3c86-4bf4-8f74-1292aa84fa55)

5. Click **Manage** and select **None of the algorithms mentioned above** then press **Save**.

![image](https://github.com/user-attachments/assets/7459e190-ad19-4a82-8493-6eb3844b3e61)

6. Click the build number to be able to write a description once done press **Save**.

![image](https://github.com/user-attachments/assets/be69e15e-59db-49b3-b725-cfb49f05210c)

![image](https://github.com/user-attachments/assets/6131798f-9773-416b-8deb-58dc733a97f8)


---

## 🛠 Common Issues/Errors
<table>
<tr>
<th>Errors</th>
<th>How to Fix</th>
</tr>
<tr>
<td>

**Missing provisioning profile error in Xcode**
</td>
<td>

Ensure your Apple Developer account is configured in Xcode. And the app is properly signed.

![image](https://github.com/user-attachments/assets/dde80cec-fc0f-4104-b00b-fcff8003dbde)
</td>
</tr>
<tr>
<td>

**Undefined symbols for architecture arm64**
</td>
<td>

Clean the build folder (`Cmd+Shift+K`) and rebuild. Rebuilding the Unity project may also help (You may need to modify a script to force Unity to re-initialize the scrips). Lastly deleting the library folder and reopening Unity and rebuilding the Unity project should fix it and most other things.
</td>
</tr>
<tr>
<td>

Vuforia errors in unity console when building addressables.
</td>
<td>

Find the Vuforia scripts folder in Packages and edit the assembly definitions folder to exclude "visionOS".
</td>
</tr>
<tr>
<td>

GLTF errors that do not disappear when clearing the console.
</td>
<td>

Remove the **Andreas Atteneder GLTF** package from **Package manager**. Re-install it, then update the dependency installed Unity GLTF package. Once it is updated to the latest **Remove** the package. The latest version should be removed and replaced with a unity GLTF 6.0.1.

To re-install the **Andreas Atteneder GLTF** package, navigate as shown and paste this: `https://github.com/HoloLabInc/glTFast.git#polyspatial-urp-transparent`

![image](https://github.com/user-attachments/assets/fb327d36-c015-4f38-a041-cb201f410222)

</td>
</tr>
<tr>
<td>

The VisisonOS build has no interaction (impossible to press any buttons or interact with anything).
</td>
<td>

Open **Project settings**, under **XR Plugin Management** make sure the VisionOS settings looks like this:

![image](https://github.com/user-attachments/assets/bdaa717b-c957-43f3-967e-5e3b64097eb6)

</td>
</tr>
<tr>
<td>

The VisionOS build does not open/crashes on start.
</td>
<td>

This is more often than not caused by errors in the code, however if there is a **splash image** set and Show Splash Screen is turned on make sure this is turned of in `Project Settings > Player > Splash Image`.

![image](https://github.com/user-attachments/assets/783c36fa-f0f9-465f-a103-6919e7f4ae83)

</td>
</tr>
</table>

> ⚠️ **Note:**  
> If the Unity or the Xcode build fails it can often be fixed by closing unity, deleting the **Library** folder and starting the build process from the top.
> The **Library** folder is in the MirageXR root and can be deleted from finder or in MirageXR root: `rm -rf Library/`
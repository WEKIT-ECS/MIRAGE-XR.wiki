# MirageXR – Build & Ship to TestFlight for VisionOS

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

2. Moving into Unity, in the top left find `File > Build Profiles` and check that you are on the correct platform and have the correct target SDK set. It should look something like this:

![image](https://github.com/user-attachments/assets/a02394ef-d783-4a56-ab61-807c1f132f38)

---

### Addressable build

1. To build the addressables on VisionOS navigate to `Window > Asset Management > Addressables > Groups`.
   It should open a floating window that can be pinned to any collection of windows. 

2. In the addressables groups window click on `Play Mode Script` and ensure it is set to `Use Existing Build (VisionOS)`. Then click `Build > New Build > Default Build Script`

![Screenshot 2025-07-02 at 06 56 50](https://github.com/user-attachments/assets/d48bae0c-dd9b-4ec1-9dfa-960c6643c113)

![image](https://github.com/user-attachments/assets/ddfce8d9-8d84-4756-831f-af6cba7decd0)



3. If the build is successful you can find a message in the console saying the Addressable content build was a success and the addressables report window should show up with the time since last successful build started. (Should be around 10-12 minutes for an M2 Mac)

![image](https://github.com/user-attachments/assets/94a0443a-1acc-41e9-a748-ca070b0e57f8)


> ⚠️ **Note:**  
> The Addressables build is not required every time there are changes.
> However if there is no time pressure and as a sanity check it is good to preform.
> For more info on the asset bundles check `Assets Mapping Table` under the `Compiling MirageXR` page.

---

### Unity Build




### Xcode build


### Upplaoding to TestFlight


### Managing TestFlight build



## 🛠 Common Issues/Errors

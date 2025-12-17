Photon Voice and Photon Fusion are set up as part of the private repository [MirageXR-Conciliator](https://github.com/WEKIT-ECS/MirageXR-conciliator). Any updates to these two unity packages have to be done there, which typically overwrites the configuration assets, requiring re-configuration. 

The best way to update Fusion is:

* delete the old library, clearing out the `Packages/com.wekit-ecs.MirageXR-Conciliator/Fusion` folder
* import the package (this will likely overwrite some additional libraries in the conciliator in the PhotonLibs folder - Websocket and NetStandard2.0)
* move all files under Photon/Fusion down to Packages/com.wekit-ecs.MirageXR-Conciliator/Fusion

The assets to configure are two, network project config (build / runtime config) and photon app settings (API keys).
Additionally, it might require to update the API keys in [PhotonServerSettings.asset](https://github.com/WEKIT-ECS/MirageXR-conciliator/blob/develop/Photon/PhotonUnityNetworking/Resources/PhotonServerSettings.asset)

# Network Project Configuration

[NetworkProjectConfig.fusion](https://github.com/WEKIT-ECS/MirageXR-conciliator/blob/develop/Photon/Fusion/Resources/NetworkProjectConfig.fusion)

Under Assemblies To Weave, re-add MirageXR as last item.

Check if the settings are still the same:
<img width="388" height="1099" alt="image" src="https://github.com/user-attachments/assets/bc03f5f4-f284-469d-a653-9cab3f3c3cea" />

# Photon App Settings

[PhotonAppSettings.asset](https://github.com/WEKIT-ECS/MirageXR-conciliator/blob/develop/Photon/Fusion/Resources/PhotonAppSettings.asset)

Set AppIdFusion and AppIdVoice to the API keys from the dashboard (use the live keys, not the develop keys for builds)

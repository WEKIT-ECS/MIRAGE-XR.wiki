Photon Voice and Photon Fusion are set up as part of the private repository [MirageXR-Conciliator](https://github.com/WEKIT-ECS/MirageXR-conciliator). Any updates to these two unity packages have to be done there, which typically overwrites the configuration assets, requiring re-configuration.

The assets to configure are:

# Network Project Configuration

[NetworkProjectConfig.fusion](https://github.com/WEKIT-ECS/MirageXR-conciliator/blob/develop/Photon/Fusion/Resources/NetworkProjectConfig.fusion)

Under Assemblies To Weave, re-add MirageXR as last item.

Check if the settings are still the same:
<img width="388" height="1099" alt="image" src="https://github.com/user-attachments/assets/bc03f5f4-f284-469d-a653-9cab3f3c3cea" />

# Photon App Settings

[PhotonAppSettings.asset](https://github.com/WEKIT-ECS/MirageXR-conciliator/blob/develop/Photon/Fusion/Resources/PhotonAppSettings.asset)

Set AppIdFusion and AppIdVoice to the API keys from the dashboard (use the live keys, not the develop keys for builds)

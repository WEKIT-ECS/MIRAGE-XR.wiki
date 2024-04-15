# Lighting

There are two lights in the scene:
* `Directional Light`: This is the above the scene hovering light facing downwards
* `UserTorchLight`: This is a directional light attached to the camera, so it always points where the user looks

# Shadows

The `FakeFloor` prefab has now a new material for the mesh, `PlaneWithShadows`, which uses the shader `Shader Graphs/ARURPShadowReceiver` from the directory `Assets/MirageXR/Managers/Shadows/`.

Shadows are configured in both the directional light GameObject settings, settings shadows to `hard`.

Additionally, the `Universal Render Pipeline Asset` prefab has been configured to set the `Max Distance` to 10, the smallest value that had a reasonable amount of shadows for the given lighting conditions.
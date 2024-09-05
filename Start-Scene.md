The main scene of MirageXR is [Start](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/develop/Assets/MirageXR/Scenes/Start.unity). It features all key GameObjects, including a `Root` and a `LearningExperienceEngine` object, to which the main logic of the app is attached in various manager scripts.

# Managers (RootObject)

The Root GameObject has a `RootObject.cs` script attached to it. It instantiates the following managers:

* [Platform Manager](Platform-Manager)
* MirageXRServiceBootstrapper
* ImageTargetManagerWrapper
* CalibrationManager
* FloorManagerWrapper 
* PlaneManagerWrapper 
* PointCloudManager
* GridManager
* CameraCalibrationChecker
* EditorSceneService
* WorkplaceController
* ContentAugmentationController 
* AIManager
* OpenAIManager
* VirtualInstructorManager (about to be renamed VirtualInstructorOrchestrator)

# Managers (LearningExperienceEngine)

The LearningExperienceEngine GameObject has a `LearningExperience.cs` script attached to it. It is instantiated and initialized in the above Root object, first thing. This script comes from [lib-lee](https://github.com/WEKIT-ECS/lib-lee) and sources are available as embedded package in `/Packages/com.wekit-ecs.lib-lee/`.


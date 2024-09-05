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

It starts up the following managers:

* BrandManager: Handles Configuration
* ActivityManager: Handles storage, retrieval, and instantiation of activities
* AugmentationManager: Handles storage, retrieval, and instantiation of content game objects on augmentation level
* MoodleManager: Deals with Moodle communication
* WorkplaceManager: Handles storage, retrieval, and instantiation of content game objects into the scene on learning environment level
* ExceptionManager: Hooks into the global exception handling routines to report Debug log info to Sentry automatically
* AuthManager: OpenID connect login management for the [lxr](https://github.com/WEKIT-ECS/lxr) repository service 
* UserSettings (static): Handles storage and retrieval of user settings (such as grid width or persisting login data)
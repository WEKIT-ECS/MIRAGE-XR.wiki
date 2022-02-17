Currently, the following augmentations are supported by MirageXR:
* Image
* Video
* Audio
* Ghost
* Label
* Action
* VFX
* Model
* Character
* Pick and place
* Image marker
* Plugin

# Creating a new augmentation type

## 1) Register the new augmentation with the data model

First, you need to add a new content type to the [ContentType](https://platform.xr4all.eu/wekit-ecs/mirage-xr/-/blob/master/Assets/MirageXR/Common/Scripts/DataModel/ContentType.cs) class: 

```C#
public enum ContentType
{
    UNKNOWN,
    IMAGE,
    VIDEO,
    AUDIO,
    GHOST,
    LABEL,
    ACT,
    VFX,
    MODEL,
    CHARACTER,
    PICKANDPLACE,
    IMAGEMARKER,
    PLUGIN,
    DRAWING
}
```

Also add a name of type string here:

```C#
    private const string UNKNOWN = "Unknown";
    private const string IMAGE = "Image";
    private const string VIDEO = "Video";
    private const string AUDIO = "Audio";
    private const string GHOST = "Ghost";
    private const string LABEL = "Label";
    private const string ACT = "Action";
    private const string VFX = "Vfx";
    private const string MODEL = "Model";
    private const string CHARACTER = "Character";
    private const string PICKANDPLACE = "Pick and place";
    private const string IMAGEMARKER = "Image marker";
    private const string PLUGIN = "Plugin";
    private const string DRAWING = "Drawing";
```    

And add the according type description here:
```C#
    private const string UNKNOWN_HINT = "Unknown";
    private const string IMAGE_HINT = "Take a photo and add it as an augmentation to this action step.";
    private const string VIDEO_HINT = "Record a video and add it as an augmentation to this action step.";
    private const string AUDIO_HINT = "Record an audio and add it to this action step.";
    private const string GHOST_HINT = "Ghost track lets you record your movement in the real world and adds it to the this action as a virtual avatar.";
    private const string LABEL_HINT = "Label augmentation lets you add a text.";
    private const string ACT_HINT = "Pre-define models which represents verbs.";
    private const string VFX_HINT = "Visual Effects lets you add effects like fire, explosion, etc.";
    private const string MODEL_HINT = "You can import 3d models from Sketchfab.com to this action step. Sketchfab is a library with more than 3 million 3d models which half milions of them are free.";
    private const string CHARACTER_HINT = "Add an AI character to this action. You can choose between different characters that each of them can do different tasks. ";
    private const string PICKANDPLACE_HINT = "Add flags on an objects.";
    private const string IMAGEMARKER_HINT = "Image marker allows to take a photo of an object (or select a pretrained image target) and thus allow to move task stations with the marker around.";
    private const string PLUGIN_HINT = "Augmentations that are created for specific activities";
    private const string DRAWING_HINT = "Draw in 3d space";
```

Add the path to the mobile (screen space UI) icon:

```C#
    private const string IMAGE_IMAGE_PATH = "Materials/Textures/imageeditor";
    private const string VIDEO_IMAGE_PATH = "Materials/Textures/videoeditor";
    private const string AUDIO_IMAGE_PATH = "Materials/Textures/audioeditor";
    private const string GHOST_IMAGE_PATH = "Materials/Textures/ghosteditor";
    private const string LABEL_IMAGE_PATH = "Materials/Textures/labeleditor";
    private const string ACT_IMAGE_PATH = "Materials/Textures/glypheditor";
    private const string VFX_IMAGE_PATH = "Materials/Textures/vfxeditor";
    private const string MODEL_IMAGE_PATH = "Materials/Textures/modeleditor";
    private const string CHARACTER_IMAGE_PATH = "Materials/Textures/charactereditor";
    private const string PICKANDPLACE_IMAGE_PATH = "Materials/Textures/pickandplaceeditor";
    private const string IMAGEMARKER_IMAGE_PATH = "Materials/Textures/imagemarkereditor";
    private const string PLUGIN_IMAGE_PATH = "Materials/Textures/plugineditor";
    private const string DRAWING_IMAGE_PATH = "Materials/Textures/drawingeditor";
```

and the IEEE P1589-2020 predicate identifier for the data model:

```C#
    private const string PREDICATE_UNKNOWN = "unknown";
    private const string PREDICATE_LABEL = "label";
    private const string PREDICATE_IMAGE = "image";
    private const string PREDICATE_AUDIO = "audio";
    private const string PREDICATE_AUDIO_V2 = "sound"; //TODO: we should leave only one option, but we have several different references in the code. ideally, we should use the index enum
    private const string PREDICATE_VIDEO = "video";
    private const string PREDICATE_GHOST = "ghosttracks"; 
    private const string PREDICATE_GHOST_V2 = "ghost"; //TODO:^^^
    private const string PREDICATE_ACT = "act";
    private const string PREDICATE_VFX = "vfx";
    private const string PREDICATE_MODEL = "model";
    private const string PREDICATE_MODEL_V2 = "3d"; //TODO: ^^^
    private const string PREDICATE_CHARACTER = "char";
    private const string PREDICATE_PICKANDPLACE = "pickandplace";
    private const string PREDICATE_PICKANDPLACE_V2 = "pick&place"; //TODO: ^^^
    private const string PREDICATE_IMAGEMARKER = "imagemarker";
    private const string PREDICATE_PLUGIN = "plugin";
    private const string PREDICATE_DRAWING = "drawing";

```

### 2) Register new augmentation type with the editor

We also need to declare the new augmentation primitive also to the editor in the [ActionEditor.cs](https://platform.xr4all.eu/wekit-ecs/mirage-xr/-/blob/master/Assets/MirageXR/Common/Scripts/CombinedEditor/ActionEditor.cs) class. 

First, we create a new ```SerializeField``` to which we assign the according editor prefab in the inspector:

```C#
[SerializeField] private GameObject characterAugmentationPrefab;
```

Then add the new augmentation in ```listOfPois```.

```C#
#if UNITY_ANDROID || UNITY_IOS

    private readonly string[] listOfPois = { "image", "video", "audio", "ghost", "label", "act", "vfx",  "model", "character", "pick&place", "image marker", "plugins" };

#else

    private readonly string[] listOfPois = { "image", "video", "audio", "ghost", "label", "act", "vfx", "model", "character", "pick&place", "image marker", "plugins", "drawing" };

#endif
```

Then we add according code segments for instantiating the augmentation, editing the augmentation, and disabling all editors:

```C#

public void OnAnnotationAddItemSelected(ContentType type)
    {
    ...
    case ContentType.LABEL:
                labelEditor = LoadEditorPanel<LabelEditor>(TextEditorPrefab);
                labelEditor.SetAnnotationStartingPoint(DefaultAugmentationStartingPoint);
                labelEditor.Open(detailView.DisplayedAction, null);
                break;
    ...
    }
```

```C#
public void EditAnnotation(ToggleObject annotation)
    {
    ...
    case "label":    
                labelEditor = LoadEditorPanel<LabelEditor>(TextEditorPrefab);
                labelEditor.Open(detailView.DisplayedAction, annotation);
                break;
    ...
    }
```

```C#
public void DisableAllPoiEditors()
    {
    ...
    if (labelEditor)
              labelEditor.Close();
    ...
    }
```

### 3) Register the augmentation type with the Player

The instantiation of the augmentations happens in the object factory [ObjectFactory.cs](https://platform.xr4all.eu/wekit-ecs/mirage-xr/-/blob/master/Assets/MirageXR/Player/Scripts/Managers/ObjectFactory.cs), where the info from the activity data model is processed, and the according augmentation game objects are instantiated and destroyed.

WARNING: since the IEEE P1589-2020 data model allows several ways of instantiating augmentations (directly, or attached to a 'tangible'), the way your new augmentation is expressed in the data model may vary - and, consequently, its instantiation.

You need to register the new augmentation to the ```Toggle``` method. Here is an example (REMEMBER: can vary, depending on use of IEEE P1589-2020):

```C#
private static void Toggle(ToggleObject obj, bool isActivating)
    {
        ...
        case "label":
           if (isActivating)
              ActivatePrefab("LabelPrefab", obj);
           else
              DestroyPrefab(obj);
           break;
        ...
    }
```

And with ```DestroyPrefab```. Here is an example (REMEMBER: can vary, depending on use of IEEE P1589-2020):

```C#
private static void DestroyPrefab(ToggleObject obj)
   {
   ...
   case "label":
      temp = GameObject.Find(path + "label_" + obj.text.Split(' ')[0]);
   break;
   ...
   }
```

### Register for saving / deleting data events

If your augmentation need to save some extra data as a for example JSON file you can create a method and hook it into the ```SaveData()``` method in the [ActivityManager](https://platform.xr4all.eu/wekit-ecs/mirage-xr/-/blob/master/Assets/MirageXR/Player/Scripts/Managers/ActivityManager.cs). Soon to be replaced with a new event based system.

Consequently, deleting extra data needs to be implemented for when a user deletes the augmentation. At the moment, you need to add your data deletion in ```DeleteAnnotation()```. Soon to be replaced with callbacks and new event based system.

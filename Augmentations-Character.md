# Character Augmentation

Character augmentation allows the user to create an intelligent avatar 
which can do different behaviors including following a path or the player, 
talk and play different types of animations. All behaviors are configurable
in all action steps. 

![character_settings](uploads/2759d3e1d72332bbe186a4b70f1e5027/character_settings.jpg)

## Save and load

All settings for all steps will be saved in a separate JSON data file in the "characterinfo" folder of the activity. Each character will create a separate JSON data file in this folder with the character augmentation (poi) id as file name. 

At the start of each step, a method "ParseCharacters" is called, loading the character and its settings for that step.

## Edit/Play mode

The settings panel is only available in EditMode. 

Some character behaviours come into action only in PlayMode. For example, only in PlayMode, the character will loop for 'follow path' mode. Similarly, the option to set a trigger to automatically move to a (next) target action step once animations and audio have been played in full comes only into effect in PlayMode. This is to avoid interference with editing.

## Classes

1. CharacterAugmentation: Create the character and the first node. Common methods with other augmentations are implemented here.

2. CharacterController: Responsible for all behaviours and also loading and saving the data. This is the main class of the characters.

3. Destination: Control the path nodes. Each node has a destination component attached.

4. CharacterSettings: Holds the character settings

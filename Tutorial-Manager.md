# Tutorial Manager [v2.0]
The Tutorial Manager (TM for short) is responsible for the following major functionalities:
1.  Facilitating multi-step tutorials for all supported platforms.
2.  Providing context-relevant help for users.
3.  Showing shorter guides for specific actions. [WIP]
4.  Prompting the user with sporadic tutorial-like hints. [WIP]

# Tutorial Data Model
Tutorials are stored in the MirageXR/Resources folder as JSON objects. They are loaded on demand by the Tutorial Manager. A tutorial mainly consists of its steps, as shown on the UML Class Diagram below:

![Tutorial CD-Page-1 drawio](https://github.com/user-attachments/assets/f027baa5-243c-4bcb-b59d-4ad55e0fb6dd)

Aside from its steps, it also has a **Name** and a defined **IntendedPlatform** (mobile, hololens,...) for which it is meant. These two are there mostly for readability as these files are directly referenced in code anyway.

The main data for tutorials is in its steps. TutorialStepModel is an abstract class which defines the necessary items for each tutorial step:

+ **StepType** - This field holds the information on the step type through an enum. It is necessary for JSON readability as well as converting to the correct type by the NewtonsoftJSON library.
+ **DelayInMilliseconds** - Defines a delay **before** the step is set up. Mostly used when waiting for certain UI or world-space items to appear.
+ **IsValid()** - Each step type defines which fields and/or other requirements are necessary for a step to be valid.

## World-space Steps
These steps are intended for use in World-space environments, i.e. mostly in conjuction with augmentations and AR UI. They have the following relevant fields:

+ **FocusObject** - This is the ID of the object in focus, so that we can find the (Game)object through GameObject.Find(). This will then be the target of the step's intended interaction.
+ **ActualTarget** - If defined, it should be a child object of the FocusObject. This is used in cases where a sub-element of an object fits better as the primary target. Also, can be used to better navigate the object tree, as sometimes objects are named the same.
+ **Message** - The instruction text to show the user.
+ **ArrowType** - The term "Arrow" is slightly there for legacy reasons, but serves as a good name for the World-space UI element used to highlight the target. The "Type" defines which kind of Arrow should be used. Currently there is only the default arrow; the field is mostly there for future-proofing.
+ **ArrowPositionOffset** and **ArrowRotationOffset** - Offsets for the position and rotation of the arrow relative to the target. Useful, as the arrow doesn't always show up as you'd expect it; improves readability.
+ **FinishEvent** - Defines the event which finishes the step. Interacts with the TutorialManager's event system.
+ **CloseEvents** - Defines events that, when they occur, should close the tutorial. Interacts with the TutorialManager's event system.

## UI Steps
These steps work in the context of the MirageXR's mobile user interface. They have the following relevant fields:

+ **Id** - Defined ID of the UI element, defined by the TutorialMessageView component.
+ **Message** - The instruction text to show the user.
+ **Position** - Currently there are three possible positions, based on verticality in the UI: Top, Middle, or Bottom.
+ **BtnText** - Defines what text is shown on the popup dialog's button. Default is "Cancel".

## Event-only Steps
These steps are "non-interactable", i.e. there is no UI element that shows these steps to the users, they only wait for an action to be completed through **FinishEvent**. This step type is used mostly in conjuction with other step types, but when the finish event for the instruction cannot be detected immediately. For example, when calibrating the user goes through multiple pages and interacts with different elements, some of which have their own instructions already present. We want to detect only when calibration is finished and not these intermediate steps.

# Tutorial Handlers
Handlers are the main tools the TutorialManager uses to delegate tutorial processing. Here is a UML Class Diagram showing the relevant structure:

![Tutorial CD-Page-2 drawio](https://github.com/user-attachments/assets/a315cbb9-15db-4dc8-ba50-df01c08623ac)

As you can see, only UI and WS steps have handlers; event-only steps are handled directly by the Tutorial Manager.

Processing of tutorials happens in the following manner:

1. **StartTutorial**(TutorialType) is called. Based on the tutorial type, a tutorial model is loaded from the relevant JSON file. NextStep() is called.
2. We go into the first **NextStep()**, which checks if there are any more steps and starts the HandleStepWithDelay(TutorialStepModel) coroutine.
3. In the **HandleStepWithDelay**(TutorialStepModel) method, first a delay occurs, if the step defines so. Afterwards, the Tutorial Manager hands over control of the step to the relevant handler and sets the *_expectedEvent* and *_currentClosingEvents*. In the case of event-only steps, only the latter happens.

## Handling Worlds-space Steps
As the Tutorial Manager handles events and step advancement, handlers' main job is to highlight interaction targets. In the case of world-space steps, these targets are mostly augmentations and world-space UI elements, which we highlight using Arrows.

Arrows are created by the **TutorialArrowFactory**, a sigleton class which is tasked with generating arrows according to the given type. The factory pattern is used so that the **TutorialHandlerWS** can be agnostic of which type of arrow it is dealing with.

When the **Show**(TutorialStepModelWS) method is called in the WS handler, the handler simply unpacks all of the data and either uses an existing Arrow or uses the arrow factory to create a new arrow. Finally, **PointTo**(...) is called on the arrow to show it in world-space.

Currently, there is only one, default, implementation of the **TutorialArrow** abstract class and that is the **Tutorial3DArrow**. Aside from the mandatory methods it also uses Unity's **Update()** to follow the target if it moves, while maintaining given offsets.
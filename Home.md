# MirageXR

MirageXR is an experience engine written in C# in Unity, which is built for creating and executing AR learning experience models. The main interaction pattern follows the order of `create` > `serialize` > `transmit` > `deserialise` > `play`. When creating a learning experience, this means one user authors an activity consisting of action steps, their augmentations, and a description of the execution logic, defining how action steps and their augmentations unveil in the real world over time. Any such experience is expressed with an internal hierarchical data model, which then is serialised as JSON into IEEE P1589-2020, ARLEM, when transmitted to a server back-end, Moodle. To execute this model, the same or another user transmits the experience from the server, deserialises it, and then plays it -- with MirageXR executing the action steps following the defined logic to superimpose augmentations over the real world, and to react to digital as well as analogue triggers.
```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart LR
    edit-->serialize;
    serialize-->transmit;
    transmit-->deserialize;
    deserialize-->play;
```

# Development Workflow

Software is only as good as the team that makes it, so we have adopted an agile development process to help an open community in developing MirageXR, its systems, and components. In this section, we describe what you need to do to contribute, compile, integrate, and release code in our repository. Compiling requires several config files to be set up (or shared from the core development team) with API keys, credentials, etc. to allow all services to run successfully. MirageXR will still run in editor (and probably compile), though it will gracefully degrade and switch off some of its core services.

* [Agile Workflow in MirageXR](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/develop/CONTRIBUTING.md) (= CONTRIBUTING.md)
* [Mandatory Unity project setup](Setting-up-MirageXR)
* [Compiling MirageXR](Compiling-MirageXR)
* [Build Guide MirageXR (Mac OsX)](Build-guide-for-VisionOS)
* [Files & Folders](Files-and-Folders-Structure)
* Unfinished: [Local Build Pipelines (Unity)](Local-Build-Pipelines)
* [Configuring Corporate Design settings (Brand Manager)](Configuring-Corporate-Design-settings)
* [CI Pipelines explained](CI-pipelines)
* [Generate Changelog](Making-a-new-Changelog.md)
* [Tools for Code Sanitizing and Maintenance](cmd-gardening)

# Events

* [Events](Events)

# Adapting MirageXR to specific platforms

* [Start Scene](start-scene)
* [Platform Manager](Platform-Manager)

# Content Management

* [Implementing Augmentations](Augmentations)
* [Activities](Activity-Manager)
* [Workplaces](Workplaces)
* [xAPI Manager: Logging user behaviour](Experience-Manager)
* [Deep Links](Deep-Links)

# Components

**Functional logic**
* [Start Scene](Start-Scene)
* [Events](Events)
* [New Activity Manager](Activity-Manager)
* [Augmentations](Augmentations)
* [Triggers](Triggers)
* [Experience Manager](Experience-Manager)
* [Tutorial Manager](Tutorial-Manager)
* [Tutorial Manager UI](TutorialManager-dialogue-system)
* [Exception Manager](ExceptionManager)
* Plan: [Interaction](Interaction)
* Legacy: [Repository Manager](Repository-Manager)
* [Image Target Manager](ImageTargetManager)

# UI/Ux

* [Mobile UI ToolKit 2.0](UI2)
* [Spatial UI Toolkit](Spatial-UI-ToolKit)
* [Lighting and Shadows](Lighting-and-Shadows)
* [Room Twin](Room-Twin-Shader)

# Unfiltered thoughts

* [oldies but goldies: closed issue tickets that still have some relevance](Unfiltered-ideas)

# Complementary server

For those with differing privacy and security needs, the community server may not be the right solution, as it is shared with others. In this case, we recommend setting-up a dedicated infrastructure.

* [Server Wiki](Server-Wiki)
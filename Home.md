# MirageXR

MirageXR is an experience engine written in C# in Unity, which is built for creating and executing AR learning experience models. The main interaction pattern follows the order of `create` > `serialize` > `transmit` > `deserialise` > `play`. When creating a learning experience, this means one user authors an activity consisting of action steps, their augmentations, and a description of the execution logic, defining how action steps and their augmentations unveil in the real world over time. Any such experience is expressed with an internal hierarchical data model, which then is serialised as JSON into IEEE P1589-2020, ARLEM, when transmitted to a server back-end, Moodle. To execute this model, the same or another user transmits the experience from the server, deserialises it, and then plays it -- with MirageXR executing the action steps following the defined logic to superimpose augmentations over the real world, and to react to digital as well as analogue triggers.
```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart LR
    create-->serialize;
    serialize-->transmit;
    transmit-->deserialize;
    deserialize-->play;
```

## Development workflow

* [Agile Workflow in MirageXR](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/develop/CONTRIBUTING.md) (CONTRIBUTING.md)
* [Compiling MirageXR](Compiling-MirageXR)
* [CI Pipelines explained](CI-pipelines)
* [Generate Changelog](Making-a-new-Changelog.md)

## Components

* [Activity Manager](Activity-Manager)
* [Experience Manager](Experience-Manager)
* [Lighting and Shadows](https://github.com/WEKIT-ECS/MIRAGE-XR/wiki/Lighting-and-Shadows)
* [Workplaces](Workplaces)
* [Augmentations](Augmentations)
* [Tutorial Manager](Tutorial-Manager)
* [Tutorial Manager UI](TutorialManager-dialogue-system)
* [Image Target Manager](ImageTargetManager)
* [Sharing with Orkestra](Sharing-with-Orkestra)
* [Mobile UI ToolKit 2.0](UI2)
* [Spatial UI Toolkit](Spatial-UI-ToolKit)

## Code sanitizing and maintenance

* [Tools for Code Sanitizing and Maintenance](cmd-gardening)

## Unfiltered thoughts

* [oldies but goldies: closed issue tickets that still have some relevance](Unfiltered-ideas)

## Complementary back-end server

For those, who have different privacy and security needs, the community server may not be the right solution, as it is shared with others. In this case, we recommend to set up your own infrastructure.

* [Installation Guide](V-Server-Installation-Guide)
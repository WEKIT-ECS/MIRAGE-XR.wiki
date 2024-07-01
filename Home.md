# MirageXR

MirageXR is an experience engine built for creating and executing AR learning experience models. The overarching working principle is that of author > serialize > transmit > deserialise > play. One user authors an AR learning experience, an activity consisting of action steps, their augmentations, and the logic how these unveil in the real world. This experience is serialised into IEEE P1589-2020, ARLEM, and transmitted to a server back-end, Moodle. Another user (or the same user) can download and deserialise this experience from the server and then play it, with MirageXR executing the action steps following the defined logic to superimpose augmentations over the real world, and to react to digital as well as analog triggers.

## Development workflow

* [Agile Workflow in MirageXR](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/develop/CONTRIBUTING.md)
* [Compiling MirageXR](Compiling-MirageXR)
* [Pipelines](CI-pipelines)

## Key components

* [Activity Manager](Activity-Manager)
* [Experience Manager](Experience-Manager)
* [Lighting and Shadows](https://github.com/WEKIT-ECS/MIRAGE-XR/wiki/Lighting-and-Shadows)
* [Workplaces](Workplaces)
* [Augmentations](Augmentations)
* [Tutorial Manager](Tutorial-Manager)
* [Tutorial Manager UI](TutorialManager-dialogue-system)
* [Image Target Manager](ImageTargetManager)
* [Sharing with Orkestra](Sharing-with-Orkestra)
* [New UI 2.0](UI2)

## Code sanitizing and maintenance

* [Tools for Code Sanitizing and Maintenance](cmd-gardening)

## Unfiltered thoughts

* [oldies but goldies: closed issue tickets that still have some relevance](Unfiltered-ideas)

## Complementary back-end server

For those, who have different privacy and security needs, the community server may not be the right solution, as it is shared with others. In this case, we recommend to set up your own infrastructure.

* [Installation Guide](V-Server-Installation-Guide)
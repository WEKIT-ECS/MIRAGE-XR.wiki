After MirageXR has been configured (see [Setup](Setting-up-MirageXR), different builds can be generated. This includes the possibility to run the build process multiple times with different [Brand configurations](Configuring-Corporate-Design-settings), generating different apps with different name, look, and selection of content types to be made available in the editor.

- [Set Build Target](#set-build-target)
- [Assets Mapping Table](#assets-mapping-table)
- [Build](#build)
- [Outlook: Local Build Pipelines](#future-outlook-local-build-pipelines)

> [!Caution]
> Don't forget to set the desired build target (at the moment preferably Android!)

> [!Note]
> If you want to build a localised version of MirageXR, don't forget to setup your own [Brand Configuration](Configuring-Corporate-Design-settings)!


# Assets Mapping Table

Moreover, there are asset mapping tables to be set up which allow reducing resource load in the application. To set up this required mapping table for prefab assets (using the addressable methods), Unity will automatically prompt developers to configure ("build") a mapping table for where to load asset prefabs from.

# Build

Once all is configured, you switch the build target to either iOS, Android, or Universal Windows (target: Hololens) and build.

> [!Caution]
> Don't forget to set the desired build target (at the moment preferably Android!)

# Future Outlook: Local Build Pipelines

We are working on local build pipelines, available via the menu `MirageXR/Build/`. This is experimental and not sufficiently configured, but it will, in the future, allow overriding build settings programmatically by code using the UnityEditor window class [`LocalBuildPipeline.cs`](https://github.com/WEKIT-ECS/MIRAGE-XR/blob/develop/Assets/MirageXR/Automation/Editor/LocalBuildPipeline.cs).
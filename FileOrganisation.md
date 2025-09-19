# Top-level structure

We have been careful about the placement of the asmdef files, as they determine into which DLL the script is compiled. All scripts in the same folder as the asmdef file or in child folders are grouped together for the compilation.

We paid close attention to renaming folders, as some need to have special names for Unity to pick up on. We removed the top-evel 'Editor' as it is ambiguous and Unity uses this as a special name for UI elements inside the Unity editor. Objects in a 'Resources' folder are loadable by script with a special method, but these assets are also always compiled into the build, no matter whether we use them or not. So, we checked carefully whether assets actually need to be in such Resources folder, and we have put all needed ones into sub-folders in their according place (e.g. Config).

| File | Description |
|----|----|
| Common |  |
| Config |  |
| ContentTypes |  |
| Controllers |  |
| DataModel |  |
| Design |  |
| GeneralMedia |  |
| Logo |  |
| Managers |  |
| Player |  |
| Prefabs |  |
| Resources |  |
| Scenes |  |
| Scripts |  |
| Search |  |
| Services |  |
| Tests |  |
| Tiltbrush |  |
| Tutorial |  |

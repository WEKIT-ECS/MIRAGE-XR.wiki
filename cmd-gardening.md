# Tools for Code Sanitizing and Maintenance

## Dependencies Hunter: dead code and assets

We have added [Dependencies Hunter](https://github.com/AlexeyPerov/Unity-Dependencies-Hunter/), a nifty little editor tool that helps chase down dead code and assets. Anyone running it, might want to edit the file `DependenciesHunter.cs` and uncomment the first line:

```
// #define HUNT_ADDRESSABLES
```

The big report is available via `Tools > Dependencies Hunter`.

## Find soon to be deprecated legacy code (and other)

Find all occurrences of:
```git grep -n GameObject.Find```

## Some Stats

Count lines of code:
```
cloc *
cloc Assets/MirageXR/*
```
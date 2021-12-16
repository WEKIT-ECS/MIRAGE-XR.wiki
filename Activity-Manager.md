
### UML

```mermaid
graph TD;
  ActivityManager --> ActivityLoader;
  ActivityManager --> ActivitySceneSetup;
  ActivitySceneSetup --> ActivityView;
  ActivityLoader --> ActivityParser;
  ActivityParser --> ActivityModel;
  ActivityManager --> ActivityViewerController;
  ActivityViewerController --> ActivityView;
  ActivityViewerController --> ActivityModel;
  ActivityManager --> ActivityEditorController;
  ActivityEditorController --> ActivityView;
  ActivityEditorController --> ActivityModel;
  ActivityModel --> WorkplaceModel;
```

### Events


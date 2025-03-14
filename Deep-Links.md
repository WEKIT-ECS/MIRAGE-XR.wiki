For configuring ReadyPlayerMe avatars, there are two deeplinks available. The first one configures the user avatar:
```
wekit://avatar?id=abcd
```

whereas the second one configures additional avatars for the Virtual Instructor augmentation.

```
wekit://rpm?id=abcd
```

In both cases, `id` should be the ReadyPlayerMe id expressed in the permalink. For example,
```
https://models.readyplayer.me/67d348b2b0c9c30fd1442a12.glb
```
gets translated to:
```
wekit://avatar?id=67d348b2b0c9c30fd1442a12
wekit://rpm?id=67d348b2b0c9c30fd1442a12
```